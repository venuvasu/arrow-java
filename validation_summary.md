# Validation Summary

**Status: passing build**

`JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto.x86_64 mvn -B -fae verify` passes: BUILD SUCCESS in all 21 reactor modules.

- Baseline on JDK 11: 4655 executed testcases, 0 failures.
- After the upgrade on JDK 25: 4656 executed testcases, 0 failures.
- Every baseline testcase (report directory + class + test name) still runs and passes. No test was skipped or removed.
- One extra test runs now: `memory-core: org.apache.arrow.memory.TestOpens.testMemoryUtilFailsLoudly`. It is enabled only on newer JDKs.

## Java versions

| | Version | Corretto support ends | Oracle Premier support ends |
|---|---|---|---|
| Source | Java 11 | 2032-01 | 2023-09 (ended) |
| Target | Java 25 (latest LTS) | 2032-10 | 2030-09 |

- This is not an AWS Lambda project, so there are no Lambda runtime ids to change.
- Finding `01KVBBK3H89FEJGJ45TZKVDPGJ` ("Java upgrade: 11 → Java 21") is addressed by going to Java 25. That is higher than 21 and is the latest LTS, as the steering asked.

## Changes

- **Java version:** `maven.compiler.source`, `target`, `release` and `minimalJavaBuildVersion` changed from 11 to 25 in `pom.xml` and `bom/pom.xml`.
- **Build plugins:**
  - maven-compiler-plugin 3.14.0 → 3.15.0. Plexus-java 1.4.0 could not read Java 25 module descriptors.
  - maven-dependency-plugin 3.8.1 → 3.11.0. Its `analyze` step failed with "Unsupported class file major version 69".
  - maven-shade-plugin 3.6.0 → 3.6.2. Its ASM version could not handle Java 25 class files.
  - jacoco 0.8.13 → 0.8.14.
  - google-java-format (used by Spotless) 1.17.0 → 1.28.0. 1.17.0 fails with `NoSuchMethodError` on JDK 25 javac.
- **Formatting:** the new formatter re-indents some comments inside `switch` statements. Running `spotless:apply` changed only comment indentation in `vector/.../util/Text.java` and `adapter/avro/.../ArrowToAvroUtils.java`.
- **Libraries:** Mockito BOM 5.17.0 → 5.25.0 (5.18+ is required for Java 25), Netty BOM 4.1.119.Final → 4.1.142.Final, Jackson BOM 2.18.3 → 2.23.1 (latest 2.x release on Maven Central; CVE check clean).
- **CI and docs:**
  - `.env` now uses `JDK=25`.
  - The JDK matrices in `.github/workflows/test.yml` and `rc.yml` now use 25.
  - The default JDK in `Brewfile` and `ci/docker/conda-jni.dockerfile` is now 25.
  - The comments in `compose.yaml` and the JDK requirement in `docs/source/*.rst` now say 25.
- **CVE check:** no known CVEs for any added or changed dependency version.

## Breaking changes

- The published artifacts are now Java 25 bytecode (class file major version 69). Consumers must run on JDK 25 or later. Java 11, 17 and 21 users can no longer load these jars.
- There are no public API, signature or wire-format changes.

## Skipped updates and follow-ups

- **Arrow's own `sun.misc.Unsafe` use:** `org.apache.arrow.memory.util.MemoryUtil` uses `sun.misc.Unsafe` for off-heap memory access. Since JDK 24 this prints a "terminally deprecated" warning. Replacing it with the FFM API (`java.lang.foreign`) is a redesign of the memory core, beyond a version-compatibility change. It still works on JDK 25. The warning is not suppressed. Recorded as a follow-up.
- **Netty's `sun.misc.Unsafe` use:** Netty (`PlatformDependent0`) triggers the same warning. It is upgraded to the newest 4.1 patch, 4.1.142.Final. Moving to Netty 4.2 is a separate major-line change and is a follow-up.
- **Other Unsafe warnings:** the guava-27.1 warning comes from the host Maven 3.8.4 installation, not from the project.
- **`java.security.AccessController`:** `MemoryUtil` still uses it. It is deprecated for removal but still present in JDK 25, and the build does not reject it. Kept as is.
- **error_prone_core 2.37.0 and checker framework 3.49.3:** they run fine on JDK 25. The error-prone profile is now active, since it turns on for JDK 17+. Not changed.
- **spotless-maven-plugin:** kept at 2.44.4. Version 3.x is a major-line change and the current version works with the new formatter.
- **`ci/docker/vcpkg-jni.dockerfile`:** still `ARG java=11`. This manylinux image only provides JNI headers for the native C++ build and does not run Maven. A Java 25 package may not be available on that base image.
- **Jakarta EE, Spring Boot, Hibernate and database drivers:** not applicable. The project uses none of them, and `javax.*` usage is limited to JDK-owned packages.

## Resolved Jackson version per module

From `mvn dependency:tree -Dincludes=com.fasterxml.jackson.core:jackson-databind`:

- **2.23.1** in arrow-vector, arrow-compression, arrow-tools, arrow-jdbc, flight-core, flight-sql, flight-sql-jdbc-core, flight-sql-jdbc-driver (runtime), flight-integration-tests, arrow-avro, arrow-algorithm and arrow-performance.
- Not a dependency of the format and memory modules.

## Spring Boot 4 follow-up

Not applicable: the project does not use Spring. Jackson stays on the 2.x line.

## Environment prerequisites

- Amazon Corretto 25 (`/usr/lib/jvm/java-25-amazon-corretto.x86_64`) to build and test.
- Corretto 11 was used only for the baseline.
- Apache Maven 3.6.3 or later. Maven 3.8.4 was used here.
- The `testing` git submodule must be initialized: `git submodule update --init --recursive`.
- Native profiles (`arrow-c-data`, `arrow-jni`) need a C++ toolchain. They were not part of the default build and were not run here, either at baseline or after the upgrade.
