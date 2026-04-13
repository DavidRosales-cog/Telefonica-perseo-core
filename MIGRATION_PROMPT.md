# Java 11 → Java 21 Migration Prompt for Perseo-core

> **What is this?** This document is a self-contained, actionable migration prompt for taking the [Telefonica Perseo-core](https://github.com/telefonicaid/perseo-core) Java project from **Java 11** to **Java 21** (latest LTS). A developer or AI agent can follow these phased steps — with explicit file paths, current values, and target values — without needing any prior context.

---

You are migrating the Telefonica Perseo-core Java project from Java 11 to Java 21 (latest LTS). Below are the exact files to modify and the changes required, organized in phases.

### PHASE 1: Preparation (non-breaking changes)

1. **Fix dead Bintray repository** in `perseo-utils/pom.xml` (lines 33-38):
   - Remove or replace the `<repository>` block pointing to `https://dl.bintray.com/caarmen/maven/` (Bintray is defunct).
   - Find `lib-sunrise-sunset` on Maven Central or vendor the JAR locally.

2. **Upgrade Maven plugins** in `pom.xml`:
   - `maven-compiler-plugin`: 3.11.0 → 3.13+ (lines 72-83)
   - `maven-war-plugin`: 3.3.2 → 3.4+ (lines 84-91)
   - `maven-site-plugin`: 3.8.2 → 4.0+ (lines 117-123)
   - `maven-surefire-report-plugin`: 3.0.0 → 3.5+ (lines 138-143)

3. **Replace Cobertura with JaCoCo** in `pom.xml` (lines 129-135):
   - Remove `cobertura-maven-plugin` version 2.7 (incompatible with Java 17+).
   - Add `jacoco-maven-plugin` version 0.8.12+.

4. **Upgrade Log4j** in `perseo-main/pom.xml` (lines 36-50):
   - `log4j-slf4j-impl`: 2.17.2 → 2.24+
   - `log4j-core`: 2.17.2 → 2.24+
   - `log4j-api`: 2.17.2 → 2.24+

5. **Update CI actions** in `.github/workflows/ci.yml` (lines 16-42):
   - `actions/checkout@v2` → `actions/checkout@v4`
   - `actions/setup-java@v1` → `actions/setup-java@v4` (with `distribution: 'temurin'`)

### PHASE 2: Java 17 intermediate target

1. **Update compiler settings** in `pom.xml` (lines 76-78):
   - Replace `<source>11</source>` and `<target>11</target>` with `<release>17</release>`.

2. **Remove obsolete endorsed API** in `pom.xml`:
   - Remove `<compilerArguments><endorseddirs>${endorsed.dir}</endorseddirs></compilerArguments>` (lines 79-81).
   - Remove the `javaee-endorsed-api:6.0` artifactItem block (lines 105-111).

3. **Upgrade Esper** in `perseo-main/pom.xml` (lines 70-88):
   - `esper-runtime`, `esper-common`, `esper-compiler`, `esper-common-avro`: 8.4.0 → 8.9+.

4. **Update Dockerfile** (line 37):
   - Change `openjdk-11-jdk` to `openjdk-17-jdk`.

5. **Update CI matrix** in `.github/workflows/ci.yml` (lines 28-36):
   - Replace the java-version list `[11,12,13,14,15,16,17]` with `[17, 21]`.

### PHASE 3: javax → Jakarta EE migration

1. **Replace javax dependency** in `perseo-main/pom.xml` (lines 63-68):
   - Remove `javax:javaee-web-api:8.0`.
   - Add `jakarta.servlet:jakarta.servlet-api:6.0.0` (scope: provided).

2. **Find-and-replace all `javax.servlet.*` imports** with `jakarta.servlet.*` in all Java files under:
   - `perseo-main/src/main/java/com/telefonica/iot/perseo/` (EventsServlet.java, RulesServlet.java, LogLevelServlet.java, Utils.java, RulesManager.java, and any others)
   - `perseo-main/src/test/java/com/telefonica/iot/perseo/test/` (ServletContextMock.java, UtilsTest.java, and any others)

3. **Upgrade Jetty** (test scope) in `perseo-main/pom.xml` (lines 57-62):
   - `jetty-servlet`: 9.4.46.v20220331 → Jetty 12.x (use `org.eclipse.jetty.ee10:jetty-ee10-servlet`).

4. **Upgrade Dockerfile base image** (line 19):
   - Change `FROM tomcat:9` to `FROM tomcat:10.1-jdk21`.

### PHASE 4: Java 21 final target

1. **Set final compiler version** in `pom.xml`:
   - Change `<release>17</release>` to `<release>21</release>`.

2. **Update Dockerfile** (line 37):
   - Change `openjdk-17-jdk` to `openjdk-21-jdk` (or rely on the base image JDK if using `tomcat:10.1-jdk21`).

3. **Optionally migrate JUnit** in `perseo-main/pom.xml` (lines 52-56):
   - Replace `junit:junit:4.13.1` with `org.junit.jupiter:junit-jupiter:5.11+`.
   - Update test classes to use JUnit 5 annotations (`@Test` from `org.junit.jupiter.api`).

### PHASE 5: Validation & cleanup

1. Run `mvn clean verify` and ensure all tests pass.
2. Build Docker image and verify health check at `/perseo-core/version` (Dockerfile line 67).
3. Search for any remaining `javax.*` references and remove them.
4. Update `README.md` to reflect Java 21 requirements.
