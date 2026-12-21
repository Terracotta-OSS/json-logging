# JSON Layout (`json-layout`)

Maven coordinates: `org.terracotta:json-layout` (the only module of this repository, parent `org.terracotta:json-logging`).

## Overview

A small [Logback](https://logback.qos.ch/) library that renders every log event as **one JSON object per line**, so that
log collectors (container stdout scrapers, LaaS pipelines) can ingest Terracotta logs without parsing text. Its only
user-facing class, `TerracottaJsonLayout`, is a Logback `Layout` meant to be wrapped in a `LayoutWrappingEncoder`. It
extends `JsonLayout` of `logback-json-classic` and adds Terracotta context fields: log file name, product, node, stripe,
cluster, account id, environment name and the audit marker.

It is a plain library: no `main`, no entity, no server plugin, **no `META-INF/services` registration** (the built jar
contains only the three classes below). It is activated purely by a consumer's `logback*.xml` naming the layout class,
and it is configured by two XML properties plus JVM system properties and environment variables.

## Key classes

All in `com.terracottatech.cloud.logging.json` (`src/main/java/com/terracottatech/cloud/logging/json/`).

| Class | Role |
| --- | --- |
| [`TerracottaJsonLayout`](src/main/java/com/terracottatech/cloud/logging/json/TerracottaJsonLayout.java#L26) (`public`) | Extends `ch.qos.logback.contrib.json.classic.JsonLayout`. Constructor ([L31](src/main/java/com/terracottatech/cloud/logging/json/TerracottaJsonLayout.java#L31)) turns on `appendLineSeparator` and installs `TerracottaJsonFormatter`. `start()` ([L38](src/main/java/com/terracottatech/cloud/logging/json/TerracottaJsonLayout.java#L38)) calls `validate()` ([L43](src/main/java/com/terracottatech/cloud/logging/json/TerracottaJsonLayout.java#L43)) then `super.start()`. `addCustomDataToJsonMap` ([L64](src/main/java/com/terracottatech/cloud/logging/json/TerracottaJsonLayout.java#L64)) adds the Terracotta fields to the map built by the base class. XML setters: `setFile` and `setProduct`. |
| [`TerracottaJsonFormatter`](src/main/java/com/terracottatech/cloud/logging/json/TerracottaJsonFormatter.java#L26) (package-private) | Implements `ch.qos.logback.contrib.json.JsonFormatter`. Hand-written JSON serializer that replaces the Jackson formatter, so Jackson is **not** a runtime dependency (removed by commit `6f1f526`). |
| [`Key`](src/main/java/com/terracottatech/cloud/logging/json/Key.java#L36) (package-private) | String constants for the Terracotta JSON keys (`accid`, `cluster`, `envname`, `file`, `id`, `marker`, `node`, `product`, `stripe`) and `SUPPORTED`, an unmodifiable collection that also contains the base `JsonLayout` key names. `SUPPORTED` is used only by the unit test. |

## How it works

```
 logger.info(marker, "msg", args)
        │
        ▼
 Logback appender ──► LayoutWrappingEncoder ──► TerracottaJsonLayout.doLayout(event)      (JsonLayoutBase, logback-json-core)
                                                        │ toJsonMap(event)                (JsonLayout, logback-json-classic)
                                                        │   timestamp, level, thread, logger, message, mdc, exception, context
                                                        │ addCustomDataToJsonMap(map, event)   <-- this module
                                                        │   marker, accid, envname, file, id{product,node,stripe,cluster}
                                                        ▼
                                          TerracottaJsonFormatter.toJsonString(map)       <-- this module
                                                        │   keys sorted, RFC 4627 escaping
                                                        ▼
                                          {"context":...,"file":...,...}\n
```

### Configuration

```xml
<layout class="com.terracottatech.cloud.logging.json.TerracottaJsonLayout">
  <file>server.log</file>           <!-- required, emitted as "file" -->
  <product>Terracotta DB</product>  <!-- required, emitted as "id.product" -->
</layout>
```

Inherited properties of `JsonLayout` / `JsonLayoutBase` (for example `timestampFormat`, `timestampFormatTimezoneId`,
`includeMessage`) can also be set; only `file` and `product` are defined here.

### At start (`start()` -> `validate()`)

| Step | Behaviour |
| --- | --- |
| Required properties | `Objects.requireNonNull` on `file` then `product`. A missing one throws a message-less `NullPointerException` (see Gotchas). |
| Timezone, only when `timestampFormatTimezoneId` is not set | `UTC` if system property `terracotta.cloud.logging.utc` is `true` (`Boolean.getBoolean`) **or** environment variable `JSON_LOGGING_UTC` equals `true`; otherwise `ZoneId.systemDefault()`. Read **once**, at start. |
| Timestamp format, only when `timestampFormat` is not set | `yyyy-MM-dd'T'HH:mm:ss.SSSXXX`, e.g. `2026-12-14T15:53:11.451+05:30`, or `...Z` in UTC. |
| Line separator | Always on (constructor), one JSON object per line. |

### Per event (`addCustomDataToJsonMap`)

Read **on every event**, never cached, so they may be set after logging has started.

| JSON key | Source | Present when |
| --- | --- | --- |
| `marker` | Name of the **first** marker of the event only (`getMarkerList().get(0)`); child markers are ignored. | The event has a marker. |
| `accid` | system property `terracotta.cloud.logging.accid` | Property set. |
| `envname` | system property `terracotta.cloud.logging.envname` | Property set. |
| `file` | `<file>` | Always. |
| `id.product` | `<product>` | Always. |
| `id.node` | system property `terracotta.cloud.logging.node` | Property set. |
| `id.stripe` | system property `terracotta.cloud.logging.stripe` | Property set. |
| `id.cluster` | system property `terracotta.cloud.logging.cluster` | Property set. |

`id` is a nested object; every other field is top-level.

Fields written by the base `JsonLayout` (defaults of `logback-json-classic` 0.1.5, checked in the jar): `timestamp`,
`level`, `thread`, `logger`, `message` (formatted message), `mdc` (omitted when the MDC is empty), `exception` (stack trace
as one string, only with a throwable) and `context` (Logback context name). `raw-message` is not emitted by default.

Observed output (Logback 1.5.18, 1.5.38 and 1.6.8, all properties set, UTC):

```json
{"accid":"A1","context":"default","envname":"E1","file":"server.log","id":{"cluster":"C1","node":"n1","product":"Terracotta DB","stripe":"s1"},"level":"INFO","logger":"my.Logger","marker":"THREAT","mdc":{"k":"v"},"message":"with marker","thread":"main","timestamp":"2026-12-14T10:23:11.609Z"}
```

### JSON serialization (`TerracottaJsonFormatter`)

[`toJsonString(Map)`](src/main/java/com/terracottatech/cloud/logging/json/TerracottaJsonFormatter.java#L46) writes `{...}` with entries **sorted by key** (so
the output order is alphabetical) and recurses into nested maps (`id`, `mdc`). Values:

- `null` -> `null`;
- `CharSequence` -> quoted and escaped;
- `Map` -> recursive;
- anything else -> `String.valueOf(...)` as a **quoted string** (numbers, booleans and collections are never emitted as
  native JSON types; the layout only produces strings and maps today).

Escaping ([`ESCAPES`](src/main/java/com/terracottatech/cloud/logging/json/TerracottaJsonFormatter.java#L28), RFC 4627): `U+0000`..`U+001F` become `\uXXXX`
(short forms `\b \t \n \f \r`), `"` and `\` are backslash-escaped. Everything else, including `/`, `U+007F` and all
non-ASCII characters, is written as is. With nothing to escape, no `StringBuilder` is allocated.

## SPI registrations

None. There is no `META-INF/services` entry, no `src/main/resources`.

## Dependencies

| Dependency | Scope | Used for |
| --- | --- | --- |
| `ch.qos.logback.contrib:logback-json-classic` `0.1.5` | compile | `JsonLayout` base class. Its own `logback-classic` / `logback-core` are excluded in the root POM. Brings `logback-json-core` (`JsonLayoutBase`, `JsonFormatter`). |
| `ch.qos.logback:logback-classic` | compile | `ILoggingEvent` (the event type passed to the layout). Range `[1.5.20,1.5.9999)` in the root POM. |
| `org.slf4j:slf4j-api` | compile | `Marker`. Range `[2.0.17,3)`. |
| `junit` 4.13.2, `jackson-databind` 2.13.4.2, `ch.qos.logback.contrib:logback-jackson` 0.1.5 | test | Reference serializers for the unit test. |

No other Terracotta module is a dependency. Build setup (from the root [`pom.xml`](../pom.xml) and the parent `terracotta-parent:6.0`):
`<release>11</release>` bytecode, JDK 17 toolchain (`java.build.version=1.17`), `-Xlint:all -Werror` with `failOnWarning`
(any compiler warning fails the build), SpotBugs skipped (`spotbugs.skip=true`), license header checked in `verify`.

## Used by

Found by reading local checkouts of the consumers; other consumers may exist.

### `terracotta-enterprise` (current line, `org.terracotta:json-layout:1.3.1`)

- Version catalog `gradle/terracotta.versions.toml` (`json-layout`, accessor `terracotta.json.layout`). The Gradle lockfiles resolve
  `logback-classic` / `logback-core` **1.6.8**, `slf4j-api` **2.0.20**, `logback-json-classic` / `logback-json-core` 0.1.5.
- Wiring per image (all with `<product>Terracotta DB</product>`):

| Image project (`cloud/images/...`) | `logback.json.xml` `<file>` values | Gets the jar through | Activated by (when `JSON_LOGGING=true`) |
| --- | --- | --- | --- |
| `server` | `server.log` (appender `TC_BASE`, the platform `BufferingAppender`), `terracotta-server-audit.log` (`JSON-AUDIT`), `terracotta-security.log` (`JSON-SECURITY`); a `tripwire.log` appender is present but commented out | Gradle configuration `jsonLayout` copied to `kit/server/lib`, also added to the `Class-Path` of the repackaged `tc-server` jar | `-Dlogback.configurationFile=.../server/conf/logback.json.xml` |
| `voter` | `voter.log` | `runtimeOnly` in `multi-stripe/enterprise-voter/cli` | `-Dlogback.configurationFile=.../voter/logback.json.xml` |
| `management-server` | `tms.log`, `tms-audit.log` | `runtimeOnly` in `management/tms` | `-Dlogging.config=file:.../tms/logback.json.xml` |
| `rest-gateway` | `trg.log`, `trg-audit.log` | `runtimeOnly` in `rest-gateway` | `-Dlogging.config=file:.../rest-gateway/logback.json.xml` |

- Only the **server** image fills in `node`, `stripe` and `cluster`: `cloud/images/server/.../JsonLoggingExtension` (a
  `DynamicConfigExtension`, registered in `META-INF/services`) sets `terracotta.cloud.logging.node`, `.stripe` and (when the
  cluster name is not null) `.cluster` from the runtime topology. The smoke test `JsonLoggingTest` expects `id` to contain
  only `product` for TMS, voter and REST gateway.
- `accid` and `envname` are never set by code; operators pass them in `JAVA_OPTS` (`-Dterracotta.cloud.logging.accid=...`).
  The per-image `src/docker/README.md` files (`server`, `voter`, `management-server`, `rest-gateway`) show this usage.
- Env defaults in the base image: `JSON_LOGGING=false`, `JSON_LOGGING_AUDIT=true`, `JSON_LOGGING_SECURITY=true`. No code in
  that repository sets `JSON_LOGGING_UTC` or `terracotta.cloud.logging.utc`.
- Built test kit (`kit/build/test-kit`): `json-layout`, `logback-json-classic` and `logback-json-core` are in `tools/lib`.
- Audit marker producer: `common/security/security-server` `BaseAuditLogger` logs at INFO with the `AuditLevel` marker
  (`INFO`, `CONCERN`, `THREAT`) on logger `SecurityAuditLogger`; that marker becomes the JSON `marker`.
- Test: `cloud/smoke-test` `JsonLoggingTest` starts server, TMS, voter and REST gateway images and asserts on the exact JSON
  prefix of their stdout (`file`, `context`, `accid`, `envname`, `id`).

### `terracotta-platform` (name-based contract only, no dependency on this artifact)

[`SecurityLoggerExtension`](https://github.com/Terracotta-OSS/terracotta-platform/blob/master/security/logger/server/services/src/main/java/org/terracotta/security/logger/SecurityLoggerExtension.java)
(see the [`security`](https://github.com/Terracotta-OSS/terracotta-platform/blob/master/security/README.md) module): when env
`JSON_LOGGING=true` and `JSON_LOGGING_SECURITY=true`, it takes logger `SecurityLogger` and **requires an appender named
`JSON-SECURITY`**, otherwise it throws `IllegalStateException`. Its code comment documents `TerracottaJsonLayout` with
`<file>terracotta-security.log</file>` as the intended layout (the comment shows a `BufferingAppender`; the enterprise
`logback.json.xml` uses a `ConsoleAppender`).

### `v4-enterprise` (old 4.x line, `org.terracotta:json-layout:1.2.9`, Maven)

Version `1.2.9` is declared in `cloud/images/server/pom.xml` and `cloud/images/management-server/pom.xml`. The server image
`Dockerfile` copies `json-layout`, `logback-json-classic` and `logback-json-core` into `server/lib`. The management-server
`Dockerfile` copies them into `management-console/lib/ext/` (Jetty, config `logback.jetty.json.xml`, `tmc-jetty.log`) **and**
into `WEB-INF/lib` of `tmc.war` (config `logback.tmc.json.xml` becomes `WEB-INF/classes/logback.xml`; files `tmc.log` and
`tmc-security.log`). The server's `tc.custom.logback.xml` uses `<file>server.log</file>` and `<product>BigMemory Max</product>`.
Its `entrypoint.sh` contains a check that exits with code 60 / 70 when `JSON_LOGGING=true` and
`-Dterracotta.cloud.logging.stripe` / `.node` are not found in `JAVA_OPTS` (the check was read, not executed).

## Gotchas

- **Missing `<file>` or `<product>` breaks all logging initialisation.** The `NullPointerException` thrown in `start()`
  (`TerracottaJsonLayout.validate`) surfaces as Logback's "Failed to instantiate LoggerContext ... Failed to initialize or to
  run Configurator" and the first `LoggerFactory.getLogger` call fails (reproduced).
- **`getMarkerList()` is `null`, not empty, for events without a marker** (checked on Logback 1.5.18, 1.5.38 and 1.6.8). Version
  `1.3.0` omitted the null check and crashed the server at startup while `BufferingAppender` replayed buffered events
  (stack trace in commit `f8e8174`); fixed in `1.3.1`. Do not remove the `!= null` check.
- **Runtime Logback is newer than the POM range.** The POM asks for `[1.5.20,1.5.9999)` but `terracotta-enterprise` runs
  `1.6.8` (forced by a Gradle `constraints` block in `cloud/images/server/build.gradle`). The layout was exercised on 1.6.8 here;
  upgrading Logback in that repository can still break it, because `ILoggingEvent` marker handling changed between 1.2 and
  1.4+ (`getMarkerList()` is absent in 1.2.13, present in 1.4.11 and 1.5.x).
- **Appender names are a contract.** `JSON-AUDIT` (enterprise `AuditLogConfiguration.initializeLogging` looks it up on logger
  `SecurityAuditLogger` when `JSON_LOGGING` and `JSON_LOGGING_AUDIT` are `true`, and the `BaseAuditLogger` constructor calls
  `requireNonNull` on the result) and `JSON-SECURITY` (platform `SecurityLoggerExtension`, see above) must exist in the
  consumer's logback file. They are not defined in this repository.
- **`JSON_LOGGING_UTC` / `terracotta.cloud.logging.utc` are read once** at `start()`; all other `terracotta.cloud.logging.*`
  properties are read per event.
- **Every non-string, non-map value is quoted.** Adding a numeric or boolean field would not produce a JSON number or boolean.
- **`Key.SUPPORTED` is test-only;** `TerracottaJsonLayout` does not use it.
- **Only the formatter is unit-tested.** Validation, defaults, system properties and marker handling of the layout have no test;
  the NPE above is the example of what that missed.

## Impact of changes (review checklist)

| If you change... | Look at |
| --- | --- |
| JSON key names, `id` structure, field set | Every consumer and the log pipelines that parse the output; `terracotta-enterprise` `cloud/smoke-test` `JsonLoggingTest` asserts the exact prefix. |
| `terracotta.cloud.logging.*` property names, `JSON_LOGGING_UTC` | `JsonLoggingExtension`, the Docker `entrypoint.sh` files and the image READMEs in `terracotta-enterprise`; `v4-enterprise` `entrypoint.sh`. |
| Class name, package or the `file` / `product` properties | All `logback.json.xml` files listed above (four images in `terracotta-enterprise`, plus `v4-enterprise`). |
| Logback / SLF4J ranges, `logback-json-classic` version | The versions locked in `terracotta-enterprise` lockfiles (`1.6.8` / `2.0.20` / `0.1.5`) and `v4-enterprise`. |
| `TerracottaJsonFormatter` | `TerracottaJsonFormatterTest` is the only guard against output drifting from Jackson-compatible JSON. |
| Release | Consumers pin an exact version (`1.3.1` in `gradle/terracotta.versions.toml`); a release only takes effect once that is bumped. |

## Tests

`./mvnw -pl json-layout test` (or `verify` from the root) runs
[`TerracottaJsonFormatterTest`](src/test/java/com/terracottatech/cloud/logging/json/TerracottaJsonFormatterTest.java#L38)
(JUnit 3 style `TestCase` run by JUnit 4.13.2, 2 tests, passing):

- `testToJsonStringMap` ([L50](src/test/java/com/terracottatech/cloud/logging/json/TerracottaJsonFormatterTest.java#L50)): a map with every `Key.SUPPORTED` entry, nested maps, a `null` value and a string containing quotes,
  backslash, control characters, Cyrillic, an emoji, a lone surrogate and `U+007F`..`U+20FF`; the output string must equal the one from Jackson
  (`ORDER_MAP_ENTRIES_BY_KEYS`) and from logback's `JacksonJsonFormatter`.
- `testToJsonStringStr` ([L68](src/test/java/com/terracottatech/cloud/logging/json/TerracottaJsonFormatterTest.java#L68)): single strings (empty, the long mixed string, `\u0000` at various positions, a Cyrillic letter, newlines) against both reference serializers.
