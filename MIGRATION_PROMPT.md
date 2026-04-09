# Java 11 to Java 21 Migration Prompt for Perseo-Core

## Purpose

This document is a comprehensive, actionable prompt/instruction set for migrating the `perseo-core` project from Java 11 to Java 21. It can be used directly by a developer or fed to an AI coding assistant to execute the migration step by step.

---

## 1. Context

- **Project:** `perseo-core` -- a Java servlet-based Complex Event Processing (CEP) engine for the FIWARE ecosystem, built on the Esper CEP engine.
- **Current stack:** Java 11, Tomcat 9, `javax.servlet.*` (Java EE) APIs, Maven multi-module build.
- **Modules:** `perseo-main` (core WAR application), `perseo-utils` (shared utility library for astronomical/temporal calculations).
- **Key files you will modify:**
  - `pom.xml` (parent POM -- compiler settings, plugins, endorsed dirs)
  - `perseo-main/pom.xml` (application dependencies: Esper, Servlet API, Jetty, Log4j, etc.)
  - `perseo-utils/pom.xml` (utility dependencies, Bintray repository)
  - `Dockerfile` (multi-stage build with Tomcat base image)
  - `.github/workflows/ci.yml` (CI pipeline with Java matrix)
  - `perseo_core-entrypoint.sh` (container entrypoint script)
- **Java source files with `javax.servlet` imports (must be migrated to `jakarta.servlet`):**
  - `perseo-main/src/main/java/com/telefonica/iot/perseo/EventsServlet.java` (lines 26, 29-33)
  - `perseo-main/src/main/java/com/telefonica/iot/perseo/RulesServlet.java` (lines 27-32)
  - `perseo-main/src/main/java/com/telefonica/iot/perseo/LogLevelServlet.java` (lines 26-30)
  - `perseo-main/src/main/java/com/telefonica/iot/perseo/RulesManager.java` (line 41)
  - `perseo-main/src/main/java/com/telefonica/iot/perseo/Utils.java` (lines 45-46)
  - `perseo-main/src/test/java/com/telefonica/iot/perseo/UtilsTest.java` (line 54)
  - `perseo-main/src/test/java/com/telefonica/iot/perseo/test/ServletContextMock.java` (lines 30-39)

---

## 2. Phase 1 -- Preparation (Stay on Java 11)

Goal: Fix broken/deprecated dependencies and modernize CI while remaining on Java 11, so you have a stable baseline before changing Java versions.

### 2.1 Replace defunct Bintray repository

In `perseo-utils/pom.xml`, the `<repositories>` block references `https://dl.bintray.com/caarmen/maven/` (Bintray was shut down in 2021). Fix this by one of:

- **Option A (preferred):** Check if `ca.rmen:lib-sunrise-sunset:1.1.1` is available on Maven Central. If so, remove the entire `<repositories>` block (lines 33-38).
- **Option B:** If not on Maven Central, vendor the JAR locally:
  1. Download the JAR and place it in a `libs/` directory.
  2. Install it to the local Maven repo using `mvn install:install-file`.
  3. Remove the Bintray `<repositories>` block.

### 2.2 Replace Cobertura with JaCoCo

In `pom.xml`, replace the `cobertura-maven-plugin:2.7` (lines 128-135 in the `<reporting>` section) with `jacoco-maven-plugin`. Cobertura does not support Java 17+.

**Remove:**
```xml
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>cobertura-maven-plugin</artifactId>
    <version>2.7</version>
    <configuration>
        <aggregate>true</aggregate>
    </configuration>
</plugin>
```

**Replace with (add to `<build><plugins>`):**
```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.12</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

### 2.3 Update CI workflow actions

In `.github/workflows/ci.yml`:

- `actions/checkout@v2` --> `actions/checkout@v4` (lines 16 and 38).
- `actions/setup-java@v1` --> `actions/setup-java@v4` (line 40). Add `distribution: 'temurin'` to the `with:` block.

### 2.4 Update Log4j dependencies

In `perseo-main/pom.xml`, update all three Log4j artifacts from `2.17.2` to the latest `2.24.x`:

- `log4j-slf4j-impl` (line 39)
- `log4j-core` (line 44)
- `log4j-api` (line 49)

Also update the same versions in `perseo-utils/pom.xml` (lines 50, 55, 60).

### 2.5 Update other dependencies

In `perseo-main/pom.xml`:

- `org.json:json` from `20231013` --> latest (e.g., `20240303`) (line 102).
- `org.owasp.encoder:encoder` from `1.2.2` --> `1.3.1` (line 107).

### 2.6 Validate Phase 1

```bash
mvn clean test -B
```

All existing unit tests must pass on Java 11 before proceeding.

---

## 3. Phase 2 -- Java 17 Intermediate Step

Goal: Move to Java 17 as an intermediate target, updating Esper and the build to be compatible.

### 3.1 Update compiler source/target to 17

In `pom.xml`, change the `maven-compiler-plugin` configuration (lines 77-78):

```xml
<source>17</source>
<target>17</target>
```

### 3.2 Update Dockerfile JDK to 17

In `Dockerfile`, change `openjdk-11-jdk` to `openjdk-17-jdk` (line 37). Also update the `apt-get remove` line (line 45) from `openjdk-11-jdk` to `openjdk-17-jdk`.

Keep `FROM tomcat:9` (line 19) for now -- Tomcat 9 supports Java 17.

### 3.3 Update Esper dependencies

In `perseo-main/pom.xml`, update all four Esper artifacts from `8.4.0` to the latest `8.9.x`:

- `esper-runtime` (line 72)
- `esper-common` (line 77)
- `esper-compiler` (line 82)
- `esper-common-avro` (line 87)

### 3.4 Add JVM flags if needed

If reflection warnings or `InaccessibleObjectException` errors appear at runtime, add `--add-opens` flags in `perseo_core-entrypoint.sh` before the `catalina.sh` call (line 39). Common flags:

```bash
export JAVA_OPTS="$JAVA_OPTS --add-opens java.base/java.lang=ALL-UNNAMED"
export JAVA_OPTS="$JAVA_OPTS --add-opens java.base/java.util=ALL-UNNAMED"
```

Alternatively, set them via `CATALINA_OPTS` or in Tomcat's `setenv.sh`.

### 3.5 Update CI matrix

In `.github/workflows/ci.yml`, update the `java-version` matrix (lines 29-35) to:

```yaml
java-version:
  - 17
  - 21
```

### 3.6 Validate Phase 2

```bash
mvn clean test -B
```

All tests must pass on Java 17.

---

## 4. Phase 3 -- javax to Jakarta EE Migration

Goal: Migrate from `javax.servlet.*` (Java EE) to `jakarta.servlet.*` (Jakarta EE), which is required for Tomcat 10+ and modern servlet containers.

### 4.1 Replace Java EE Web API with Jakarta Servlet API

In `perseo-main/pom.xml`, replace the `javax:javaee-web-api:8.0` dependency (lines 63-68):

**Remove:**
```xml
<dependency>
    <groupId>javax</groupId>
    <artifactId>javaee-web-api</artifactId>
    <version>8.0</version>
    <scope>provided</scope>
</dependency>
```

**Replace with:**
```xml
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <version>6.0.0</version>
    <scope>provided</scope>
</dependency>
```

### 4.2 Remove endorsed directory configuration

In `pom.xml`:

1. Remove the entire `maven-dependency-plugin` execution that copies `javaee-endorsed-api:6.0` (lines 92-116).
2. Remove the `<endorseddirs>` compiler argument from `maven-compiler-plugin` (lines 79-81):
   ```xml
   <compilerArguments>
       <endorseddirs>${endorsed.dir}</endorseddirs>
   </compilerArguments>
   ```
3. Optionally remove the `<endorsed.dir>` property (line 36) if no longer referenced.

### 4.3 Rename javax.servlet imports in ALL source files

In every Java source file under `perseo-main/src/main/java/com/telefonica/iot/perseo/`, rename all `javax.servlet` imports to `jakarta.servlet`. Affected files:

| File | Imports to rename |
|------|-------------------|
| `EventsServlet.java` | `javax.servlet.ServletContext`, `javax.servlet.ServletException`, `javax.servlet.annotation.WebServlet`, `javax.servlet.http.HttpServlet`, `javax.servlet.http.HttpServletRequest`, `javax.servlet.http.HttpServletResponse` |
| `RulesServlet.java` | `javax.servlet.ServletContext`, `javax.servlet.ServletException`, `javax.servlet.annotation.WebServlet`, `javax.servlet.http.HttpServlet`, `javax.servlet.http.HttpServletRequest`, `javax.servlet.http.HttpServletResponse` |
| `LogLevelServlet.java` | `javax.servlet.ServletException`, `javax.servlet.annotation.WebServlet`, `javax.servlet.http.HttpServlet`, `javax.servlet.http.HttpServletRequest`, `javax.servlet.http.HttpServletResponse` |
| `RulesManager.java` | `javax.servlet.http.HttpServletResponse` |
| `Utils.java` | `javax.servlet.ServletContext`, `javax.servlet.http.HttpServletRequest` |

### 4.4 Rename javax.servlet imports in ALL test files

| File | Imports to rename |
|------|-------------------|
| `UtilsTest.java` | `javax.servlet.ServletContext` |
| `ServletContextMock.java` | `javax.servlet.Filter`, `javax.servlet.FilterRegistration`, `javax.servlet.RequestDispatcher`, `javax.servlet.Servlet`, `javax.servlet.ServletContext`, `javax.servlet.ServletException`, `javax.servlet.ServletRegistration`, `javax.servlet.SessionCookieConfig`, `javax.servlet.SessionTrackingMode`, `javax.servlet.descriptor.JspConfigDescriptor` |

**Command to verify no javax.servlet references remain:**
```bash
grep -r "javax\.servlet" perseo-main/src/
```
This should return no results.

### 4.5 Upgrade Jetty test dependency

In `perseo-main/pom.xml`, replace the Jetty test dependency (lines 58-62):

**Remove:**
```xml
<dependency>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-servlet</artifactId>
    <version>9.4.46.v20220331</version>
    <scope>test</scope>
</dependency>
```

**Replace with Jetty 12.x (Jakarta EE 10 compatible):**
```xml
<dependency>
    <groupId>org.eclipse.jetty.ee10</groupId>
    <artifactId>jetty-ee10-servlet</artifactId>
    <version>12.0.14</version>
    <scope>test</scope>
</dependency>
```

> **Note:** Review test code that creates embedded Jetty servers. Jetty 12 has significant API changes for server setup (e.g., `ServletContextHandler` package changes). Update test setup code accordingly.

### 4.6 Upgrade Tomcat in Dockerfile

In `Dockerfile`, change the base image (line 19):

```dockerfile
FROM tomcat:10.1
```

Tomcat 10.1 implements Jakarta Servlet 6.0 and is required for `jakarta.servlet.*` APIs.

### 4.7 Validate Phase 3

```bash
mvn clean test -B
```

All tests must pass with the Jakarta namespace.

---

## 5. Phase 4 -- Java 21 Final Target

Goal: Complete the migration to Java 21 and modernize all remaining tooling.

### 5.1 Update compiler source/target to 21

In `pom.xml`, change:

```xml
<source>21</source>
<target>21</target>
```

### 5.2 Update Dockerfile to Java 21

In `Dockerfile`, change `openjdk-17-jdk` to `openjdk-21-jdk` (line 37). Also update the `apt-get remove` line accordingly.

**Alternatively**, consider using a Tomcat image with JDK 21 built in:

```dockerfile
FROM tomcat:10.1-jdk21-temurin
```

This eliminates the need to install a separate JDK via `apt-get` and simplifies the Dockerfile.

### 5.3 Update Maven plugins

In `pom.xml`:

- `maven-compiler-plugin`: `3.11.0` --> `3.13.0` (line 75)
- `maven-war-plugin`: `3.3.2` --> `3.4.0` (line 87)
- `maven-dependency-plugin`: `3.5.0` --> `3.7.1` (line 95, if still present after Phase 3 cleanup)
- `maven-site-plugin`: `3.8.2` --> `3.12.1` (line 120)
- `maven-surefire-report-plugin`: `3.0.0` --> `3.5.2` (line 139)
- `maven-checkstyle-plugin`: `3.2.1` --> `3.6.0` (line 147)
- `maven-javadoc-plugin`: `3.5.0` --> `3.11.2` (line 157)

### 5.4 Optional: Migrate JUnit 4 to JUnit 5

In both `perseo-main/pom.xml` and `perseo-utils/pom.xml`, replace:

**Remove:**
```xml
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.13.1</version>
    <scope>test</scope>
</dependency>
```

**Replace with:**
```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.11.3</version>
    <scope>test</scope>
</dependency>
```

Then update all test classes:
- Replace `import org.junit.Test` with `import org.junit.jupiter.api.Test`
- Replace `import org.junit.Assert.*` with `import org.junit.jupiter.api.Assertions.*`
- Replace `@Before`/`@After` with `@BeforeEach`/`@AfterEach`
- Update assertion method signatures (e.g., message parameter moves to last position in JUnit 5)

> **Note:** This step is optional but recommended. If skipped, JUnit 4 will continue to work on Java 21.

### 5.5 Finalize CI matrix

In `.github/workflows/ci.yml`, set the final Java matrix:

```yaml
java-version:
  - 21
```

Or, if you want to maintain backward compatibility:

```yaml
java-version:
  - 17
  - 21
```

### 5.6 Validate Phase 4

```bash
mvn clean test -B
```

All tests must pass on Java 21.

---

## 6. Validation Checklist

After completing all phases, verify the following:

- [ ] **Unit tests pass:** `mvn clean test -B` succeeds on the target Java version (21).
- [ ] **Docker image builds:** `docker build -t perseo-core:test .` completes without errors.
- [ ] **Application starts:** The container starts on Tomcat and logs show successful deployment.
- [ ] **Healthcheck passes:** `curl http://localhost:8080/perseo-core/version` returns a valid response.
- [ ] **Esper CEP works:** Rules can be compiled and executed. Test by posting a rule and an event via the API.
- [ ] **No javax.servlet references:** `grep -r "javax\.servlet" perseo-main/src/` returns no results.
- [ ] **No Bintray references:** `grep -r "bintray" perseo-utils/pom.xml` returns no results.
- [ ] **No Cobertura references:** `grep -r "cobertura" pom.xml` returns no results.
- [ ] **CI pipeline passes:** All GitHub Actions jobs (lint + unit tests) pass on the target Java versions.
- [ ] **Log4j updated:** No `2.17.2` versions remain for Log4j dependencies.

---

## 7. Rollback Plan

If any phase introduces a regression:

1. Revert the commits for that phase using `git revert`.
2. Re-run `mvn clean test -B` to confirm the rollback is clean.
3. Investigate the root cause before retrying the phase.

Each phase is designed to be independently committable and testable. Commit after each phase with a clear message (e.g., `Phase 1: Modernize dependencies for Java 11 baseline`).

---

## 8. Reference: Current Dependency Versions

| Dependency | Current Version | Target Version | File |
|------------|----------------|----------------|------|
| Java (source/target) | 11 | 21 | `pom.xml` |
| Tomcat (Docker base) | 9 | 10.1 | `Dockerfile` |
| JDK (Docker apt-get) | openjdk-11-jdk | openjdk-21-jdk (or use Tomcat JDK image) | `Dockerfile` |
| Esper (runtime, common, compiler, avro) | 8.4.0 | 8.9.x | `perseo-main/pom.xml` |
| Log4j (api, core, slf4j-impl) | 2.17.2 | 2.24.x | `perseo-main/pom.xml`, `perseo-utils/pom.xml` |
| Servlet API | javax:javaee-web-api:8.0 | jakarta.servlet:jakarta.servlet-api:6.0.0 | `perseo-main/pom.xml` |
| Jetty (test) | 9.4.46.v20220331 | 12.0.x (ee10) | `perseo-main/pom.xml` |
| JUnit | 4.13.1 | 5.11.x (optional) | `perseo-main/pom.xml`, `perseo-utils/pom.xml` |
| org.json:json | 20231013 | latest | `perseo-main/pom.xml` |
| owasp-encoder | 1.2.2 | 1.3.x | `perseo-main/pom.xml` |
| cobertura-maven-plugin | 2.7 | Replaced by jacoco-maven-plugin | `pom.xml` |
| maven-compiler-plugin | 3.11.0 | 3.13.0 | `pom.xml` |
| maven-war-plugin | 3.3.2 | 3.4.0 | `pom.xml` |
| actions/checkout | v2 | v4 | `.github/workflows/ci.yml` |
| actions/setup-java | v1 | v4 | `.github/workflows/ci.yml` |
