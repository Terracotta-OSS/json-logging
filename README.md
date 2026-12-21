# JSON Logging (`org.terracotta:json-logging`)

A small Java library that lets Terracotta products write their [Logback](https://logback.qos.ch/) logs as **one JSON object
per line**, enriched with Terracotta context: log file name, product, node, stripe, cluster, account id, environment name
and the audit marker. Container images use it to emit structured logs on stdout for log-aggregation pipelines.

The repository is a single-module Maven build that publishes **one artifact, `org.terracotta:json-layout`**. The root
project (`org.terracotta:json-logging`, version `1.3-SNAPSHOT` on `main`) has `packaging=pom` and contains no code: it only
holds dependency management, compiler flags and the license header template. Its only module is `json-layout`.

## Directory map

```
json-logging/
├── pom.xml                 # Parent POM (org.terracotta:json-logging): versions, compiler flags, license header
├── json-layout/            # The only module (org.terracotta:json-layout), see json-layout/README.md
│   ├── pom.xml
│   └── src/
│       ├── main/java/com/terracottatech/cloud/logging/json/
│       │   ├── TerracottaJsonLayout.java     # Public Logback layout: config, defaults, Terracotta fields
│       │   ├── TerracottaJsonFormatter.java  # Package-private JSON serializer, no Jackson
│       │   └── Key.java                      # Package-private JSON key constants
│       └── test/java/com/terracottatech/cloud/logging/json/
│           └── TerracottaJsonFormatterTest.java
├── Jenkinsfile             # Only calls `mavenBuildOSS()`, a pipeline step defined outside this repository
├── azure-pipelines.yml     # Linux and Windows x Java 11/17/21, `clean verify`, shared template defined outside this repo
├── mvnw, mvnw.cmd, .mvn/   # Maven wrapper (Maven 3.6.3)
└── LICENSE                 # Apache License 2.0
```

There is no `src/main/resources` and no `META-INF/services` entry: the jar holds only the three classes above.

## How the pieces relate

```
 JVM -D properties / env vars                      consumer's logback.json.xml
 (terracotta.cloud.logging.*, JSON_LOGGING_UTC)    <layout class="com.terracottatech.cloud.logging.json.TerracottaJsonLayout">
        ▲                                             <file/> <product/>
        │ set by the consumer (extension,           </layout>
        │ entrypoint.sh, operator JAVA_OPTS)                │ selected when JSON_LOGGING=true
        │                                                   ▼
 +------+----------------------------------------------------------------------+
 |  Consumer JVM (terracotta-enterprise: server, voter, TMS, REST gateway)      |
 |   Logback ──► appender ──► LayoutWrappingEncoder ──► TerracottaJsonLayout ──► stdout
 +------------------------------------------------------------------------------+
                                                                  │ extends
                                                                  ▼
                              logback-json-classic 0.1.5 (JsonLayout) ── logback-json-core (JsonLayoutBase, JsonFormatter)
```

This repository supplies only the `TerracottaJsonLayout` box. The appenders, the XML files, the properties and the
`JSON_LOGGING*` switches all live in the consuming repositories. Details of the output format are in
[`json-layout/README.md`](json-layout/README.md).

## Detailed module documentation

| Module | README | One-line summary |
| --- | --- | --- |
| `json-layout` | [`json-layout/README.md`](json-layout/README.md) | `TerracottaJsonLayout` Logback layout: JSON output format, configuration, system properties, consumers, gotchas, review checklist. |

## Related repositories

Found by reading local checkouts; other consumers may exist. None of them is referenced from this repository's code or POMs.

| Repository | Relationship | Detail |
| --- | --- | --- |
| `terracotta-enterprise` | Main consumer, pins `org.terracotta:json-layout:1.3.1` (`gradle/terracotta.versions.toml`) | `logback.json.xml` in the `server`, `voter`, `management-server` and `rest-gateway` images under `cloud/images/`. See [Used by](json-layout/README.md#used-by). |
| [`terracotta-platform`](https://github.com/Terracotta-OSS/terracotta-platform) | Name-based contract only, no dependency on this artifact | `SecurityLoggerExtension` (module [`security`](https://github.com/Terracotta-OSS/terracotta-platform/blob/master/security/README.md)) requires an appender named `JSON-SECURITY` when `JSON_LOGGING` and `JSON_LOGGING_SECURITY` are `true`. |
| `v4-enterprise` | Older 4.x line, `org.terracotta:json-layout:1.2.9` through Maven | Server and management-console images. |
| [`logback-contrib`](https://github.com/qos-ch/logback-contrib) | Upstream library providing `JsonLayout` (`logback-json-classic` 0.1.5) | Not part of Terracotta. |

The coupling to consumers is by **contract**, not by code: the JSON field names, the `terracotta.cloud.logging.*` system
properties, `JSON_LOGGING_UTC`, the `file` and `product` XML properties and the class name.

## Prerequisites and commands

- **JDK 17** to build (`java.build.version=1.17`; `maven-toolchains-plugin` logs "Required toolchain: jdk [ vendor='zulu'
  version='1.17' ]" and looks for a matching JDK in the Maven toolchains). Bytecode is produced with `<release>11</release>`. The CI
  matrix passes `-Djava.test.version=11|17|21`, a property defined by `terracotta-parent:6.0` that defaults to
  `java.build.version`; what it controls inside the parent's plugins was not verified.
- Maven is provided by the wrapper (3.6.3), downloaded from Maven Central. The parent POM `org.terracotta:terracotta-parent:6.0`
  is resolved from `https://repo.terracotta.org/maven2` (declared in the root `pom.xml`).

```bash
./mvnw -B clean verify          # compile, test, package, license header check (what CI runs)
./mvnw -pl json-layout test     # tests only
```

`-Xlint:all -Werror` plus `failOnWarning` make any compiler warning fail the build. SpotBugs is skipped
(`spotbugs.skip=true`). The license check runs in `verify`; `./mvnw -B clean verify` succeeded with both README files
present, so Markdown files do not trip it.

## CI, versioning and release

- [`Jenkinsfile`](Jenkinsfile): only `mavenBuildOSS()`. [`azure-pipelines.yml`](azure-pipelines.yml): six jobs
  (`Linux_Java_11/17/21`, `Windows_Java_11/17/21`), each `-B -Djava.test.version=<n>` with goals `clean verify`, JDK `1.17`,
  full git history (`fetchDepth: 0`, needed by the license plugin). Both use shared definitions that are **not** in this
  repository, so their exact steps cannot be read here.
- **Releases are tags, not commits on `main`.** `main` keeps `1.3-SNAPSHOT`. Tags `v1.2.7` to `v1.2.10` and `v1.3.0`,
  `v1.3.1` point to commits titled "Release X from main" that are not on `main`. `v1.3.0` and `v1.3.1` are annotated tags
  created by `jenkins-slave` (2025-12-15 and 2026-01-19).
- `1.3.0` has a startup `NullPointerException` (null marker list), fixed in `1.3.1`; see
  [Gotchas](json-layout/README.md#gotchas).
- Consumers pin an exact version, so a release only matters once the consumer bumps its dependency.

## Gotchas

- The root module is only a parent POM: changing it does not change the code but does change versions and compiler
  strictness for `json-layout`.
- Logback and SLF4J are declared as **ranges** (`[1.5.20,1.5.9999)`, `[2.0.17,3)`), so builds can resolve newer versions over
  time. Consumers may run a different Logback than the range (`terracotta-enterprise` locks `1.6.8`).
- Only the formatter has a unit test; the layout itself (validation, properties, markers) has none.

## Impact of changes

Before changing anything, read [`json-layout/README.md`](json-layout/README.md#impact-of-changes-review-checklist). In
short: output field names, system property names, XML properties, the class name and the Logback/SLF4J range are a
cross-repository contract with `terracotta-enterprise` and `v4-enterprise`, and with the log pipelines that parse their output.
