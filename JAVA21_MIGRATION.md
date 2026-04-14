# Java 11 → Java 21 Migration Plan for perseo-core

> **Goal:** Migrate perseo-core from Java 11 to Java 21 in three incremental phases, validating at each step.
> Each phase is designed to be independently shippable — the project must build, pass tests, and deploy successfully before moving to the next phase.

---

## Table of Contents

- [Phase 1 — Preparation (still on Java 11)](#phase-1--preparation-still-on-java-11)
- [Phase 2 — Java 17 (intermediate LTS)](#phase-2--java-17-intermediate-lts)
- [Phase 3 — Java 21 (final target)](#phase-3--java-21-final-target)
- [Appendix A — Full javax.servlet Import Inventory](#appendix-a--full-javaxservlet-import-inventory)
- [Appendix B — Raw Generic Types Inventory](#appendix-b--raw-generic-types-inventory)
- [Appendix C — Dependency Version Summary](#appendix-c--dependency-version-summary)

---

## Phase 1 — Preparation (still on Java 11)

All changes in this phase MUST continue to build and pass tests on Java 11. The goal is to remove dead/obsolete dependencies and upgrade libraries to versions that will be compatible with Java 17+.

### 1.1 Remove the Dead Bintray Repository

**File:** `perseo-utils/pom.xml` (lines 33–38)

The Bintray service was shut down in May 2021. The repository declaration is dead:

```xml
<!-- REMOVE THIS BLOCK -->
<repositories>
    <repository>
        <id>caarmen-repo</id>
        <url>https://dl.bintray.com/caarmen/maven/</url>
    </repository>
</repositories>
```

**Action:** Delete the entire `<repositories>` block (lines 33–38).

**Resolve `ca.rmen:lib-sunrise-sunset:1.1.1`:** This artifact (used at `perseo-utils/pom.xml` lines 41–46) must be sourced from elsewhere:
1. **Check Maven Central** — search for `ca.rmen:lib-sunrise-sunset` on [search.maven.org](https://search.maven.org/). If available, no further changes are needed; Maven Central is the default repository.
2. **If NOT on Maven Central** — vendor the JAR locally:
   - Download the JAR from a known archive or build from source ([GitHub: caarmen/SunriseSunset](https://github.com/caarmen/SunriseSunset)).
   - Install it into a local repository or use `<systemPath>` as a last resort.
   - Document the vendoring decision.

### 1.2 Replace Cobertura with JaCoCo

**File:** `pom.xml` (lines 128–135)

Cobertura 2.7 does not support Java 17+. Replace it with JaCoCo.

```xml
<!-- REMOVE (lines 128–135): -->
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>cobertura-maven-plugin</artifactId>
    <version>2.7</version>
    <configuration>
        <aggregate>true</aggregate>
    </configuration>
</plugin>
```

**Replace with JaCoCo in the `<build><plugins>` section** (not `<reporting>`):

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

Also add the JaCoCo report plugin to the `<reporting>` section if site reports are desired:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.12</version>
    <reportSets>
        <reportSet>
            <reports>
                <report>report</report>
            </reports>
        </reportSet>
    </reportSets>
</plugin>
```

### 1.3 Remove Endorsed Standards Override Mechanism

The endorsed standards override mechanism (`-Djava.endorsed.dirs`) was removed in Java 9+. Two changes are required:

#### 1.3a Remove the `<endorseddirs>` Compiler Argument

**File:** `pom.xml` (lines 79–81)

```xml
<!-- REMOVE these 3 lines from maven-compiler-plugin <configuration>: -->
<compilerArguments>
    <endorseddirs>${endorsed.dir}</endorseddirs>
</compilerArguments>
```

Also remove the associated property at line 36:

```xml
<!-- REMOVE: -->
<endorsed.dir>${project.build.directory}/endorsed</endorsed.dir>
```

#### 1.3b Remove the maven-dependency-plugin Endorsed API Copy

**File:** `pom.xml` (lines 92–116)

Remove the entire `maven-dependency-plugin` plugin block that copies `javax:javaee-endorsed-api:6.0`:

```xml
<!-- REMOVE this entire plugin block (lines 92–116): -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-dependency-plugin</artifactId>
    <version>3.5.0</version>
    <executions>
        <execution>
            <phase>validate</phase>
            <goals>
                <goal>copy</goal>
            </goals>
            <configuration>
                <outputDirectory>${endorsed.dir}</outputDirectory>
                <silent>true</silent>
                <artifactItems>
                    <artifactItem>
                        <groupId>javax</groupId>
                        <artifactId>javaee-endorsed-api</artifactId>
                        <version>6.0</version>
                        <type>jar</type>
                    </artifactItem>
                </artifactItems>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### 1.4 Upgrade Esper Dependencies

**File:** `perseo-main/pom.xml` (lines 70–88)

Upgrade all four Esper artifacts from `8.4.0` to the latest 8.x release (check [mvnrepository.com/artifact/com.espertech](https://mvnrepository.com/artifact/com.espertech/esper-common) for latest):

| Artifact | Current | Target |
|---|---|---|
| `esper-runtime` | 8.4.0 | Latest 8.x (e.g., 8.9.0) |
| `esper-common` | 8.4.0 | Latest 8.x |
| `esper-compiler` | 8.4.0 | Latest 8.x |
| `esper-common-avro` | 8.4.0 | Latest 8.x |

> **Important:** All four artifacts MUST use the same version. Check the Esper release notes for breaking changes.

### 1.5 Upgrade Log4j

**Files:**
- `perseo-main/pom.xml` (lines 37–50) — `log4j-slf4j-impl`, `log4j-core`, `log4j-api` at 2.17.2
- `perseo-utils/pom.xml` (lines 48–61) — `log4j-api`, `log4j-core`, `log4j-slf4j-impl` at 2.17.2

Upgrade all six Log4j dependency declarations from `2.17.2` to `2.24+` (check [logging.apache.org](https://logging.apache.org/log4j/2.x/) for latest).

> **Tip:** Consider centralizing the Log4j version in the parent `pom.xml` `<properties>` section using a `<log4j2.version>` property to avoid version drift.

### 1.6 Verify Tests Pass on Java 11

```bash
mvn clean verify -f pom.xml
```

All tests MUST pass before proceeding to Phase 2. Fix any issues introduced by the dependency upgrades.

---

## Phase 2 — Java 17 (intermediate LTS)

This phase moves the project to Java 17, which requires migrating from `javax.*` to `jakarta.*` APIs and updating the servlet container.

### 2.1 Update Compiler Source/Target to 17

**File:** `pom.xml` (lines 77–78)

```xml
<!-- CHANGE from: -->
<source>11</source>
<target>11</target>

<!-- TO: -->
<source>17</source>
<target>17</target>
```

### 2.2 Replace `javax:javaee-web-api` with Jakarta Servlet API

**File:** `perseo-main/pom.xml` (lines 63–68)

```xml
<!-- REMOVE: -->
<dependency>
    <groupId>javax</groupId>
    <artifactId>javaee-web-api</artifactId>
    <version>8.0</version>
    <scope>provided</scope>
</dependency>

<!-- REPLACE WITH: -->
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <version>6.0.0</version>
    <scope>provided</scope>
</dependency>
```

### 2.3 Migrate `javax.servlet.*` → `jakarta.servlet.*` Imports

Perform a global find-and-replace across ALL Java source files. The complete inventory of files requiring changes:

#### `perseo-main/src/main/java/com/telefonica/iot/perseo/EventsServlet.java`

Lines 26–33 — replace:
```java
import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
```
with:
```java
import jakarta.servlet.ServletContext;
import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
```

#### `perseo-main/src/main/java/com/telefonica/iot/perseo/RulesServlet.java`

Lines 27–32 — replace:
```java
import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
```
with:
```java
import jakarta.servlet.ServletContext;
import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
```

#### `perseo-main/src/main/java/com/telefonica/iot/perseo/LogLevelServlet.java`

Lines 26–30 — replace:
```java
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
```
with:
```java
import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
```

#### `perseo-main/src/main/java/com/telefonica/iot/perseo/Utils.java`

Lines 45–46 — replace:
```java
import javax.servlet.ServletContext;
import javax.servlet.http.HttpServletRequest;
```
with:
```java
import jakarta.servlet.ServletContext;
import jakarta.servlet.http.HttpServletRequest;
```

#### `perseo-main/src/main/java/com/telefonica/iot/perseo/RulesManager.java`

Line 41 — replace:
```java
import javax.servlet.http.HttpServletResponse;
```
with:
```java
import jakarta.servlet.http.HttpServletResponse;
```

#### `perseo-main/src/test/java/com/telefonica/iot/perseo/test/ServletContextMock.java`

Lines 30–39 — replace all `javax.servlet.*` imports:
```java
import javax.servlet.Filter;
import javax.servlet.FilterRegistration;
import javax.servlet.RequestDispatcher;
import javax.servlet.Servlet;
import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.ServletRegistration;
import javax.servlet.SessionCookieConfig;
import javax.servlet.SessionTrackingMode;
import javax.servlet.descriptor.JspConfigDescriptor;
```
with:
```java
import jakarta.servlet.Filter;
import jakarta.servlet.FilterRegistration;
import jakarta.servlet.RequestDispatcher;
import jakarta.servlet.Servlet;
import jakarta.servlet.ServletContext;
import jakarta.servlet.ServletException;
import jakarta.servlet.ServletRegistration;
import jakarta.servlet.SessionCookieConfig;
import jakarta.servlet.SessionTrackingMode;
import jakarta.servlet.descriptor.JspConfigDescriptor;
```

> **Quick check command:** `grep -rn "javax\.servlet" perseo-main/src/` — the result should be empty after migration.

### 2.4 Upgrade Jetty Test Dependency

**File:** `perseo-main/pom.xml` (lines 57–62)

Jetty 9.x uses `javax.servlet.*`. You must upgrade to Jetty 12.x which supports `jakarta.servlet.*`:

```xml
<!-- REMOVE: -->
<dependency>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-servlet</artifactId>
    <version>9.4.46.v20220331</version>
    <scope>test</scope>
</dependency>

<!-- REPLACE WITH (Jetty 12 EE10 for Servlet 6.0): -->
<dependency>
    <groupId>org.eclipse.jetty.ee10</groupId>
    <artifactId>jetty-ee10-servlet</artifactId>
    <version>12.0.14</version>
    <scope>test</scope>
</dependency>
```

> **Note:** Jetty 12 restructured its module names. The `ee10` modules provide Jakarta EE 10 (Servlet 6.0) support. Check [eclipse.dev/jetty](https://eclipse.dev/jetty/) for the latest 12.x release. You may also need to update test code that initializes Jetty `Server` or `ServletContextHandler` instances — review the Jetty 12 migration guide.

### 2.5 Update Dockerfile for Tomcat 10.1 + JDK 17

**File:** `Dockerfile`

#### Line 19 — Base image:
```dockerfile
# CHANGE from:
FROM tomcat:9

# TO:
FROM tomcat:10.1-jdk17
```

> Tomcat 10.1 implements Jakarta EE 10 (Servlet 6.0), which matches the `jakarta.servlet-api:6.0.0` dependency.

#### Line 37 — Build-time JDK:
```dockerfile
# CHANGE from:
apt-get install --no-install-recommends -y maven openjdk-11-jdk && \

# TO:
apt-get install --no-install-recommends -y maven openjdk-17-jdk && \
```

#### Line 45 — Cleanup:
```dockerfile
# CHANGE from:
apt-get remove -y openjdk-11-jdk && \

# TO:
apt-get remove -y openjdk-17-jdk && \
```

### 2.6 Validate Phase 2

```bash
# Build and run all tests
mvn clean verify -f pom.xml

# Build Docker image
docker build -t perseo-core:java17-test .

# Smoke-test the container
docker run -d --name perseo-test -p 8080:8080 perseo-core:java17-test
curl http://localhost:8080/perseo-core/version
docker stop perseo-test && docker rm perseo-test
```

All tests MUST pass. The WAR must deploy successfully on Tomcat 10.1. Verify the `/perseo-core/version` endpoint responds correctly.

---

## Phase 3 — Java 21 (final target)

### 3.1 Update Compiler Source/Target to 21

**File:** `pom.xml` (lines 77–78, after Phase 2 changes)

```xml
<!-- CHANGE from: -->
<source>17</source>
<target>17</target>

<!-- TO: -->
<source>21</source>
<target>21</target>
```

### 3.2 Update Dockerfile for JDK 21

**File:** `Dockerfile`

#### Base image:
```dockerfile
# CHANGE from:
FROM tomcat:10.1-jdk17

# TO:
FROM tomcat:10.1-jdk21
```

#### Build-time JDK:
```dockerfile
# CHANGE from:
apt-get install --no-install-recommends -y maven openjdk-17-jdk && \

# TO:
apt-get install --no-install-recommends -y maven openjdk-21-jdk && \
```

#### Cleanup:
```dockerfile
# CHANGE from:
apt-get remove -y openjdk-17-jdk && \

# TO:
apt-get remove -y openjdk-21-jdk && \
```

### 3.3 Review and Fix Deprecated API Usage

Search for usage of APIs deprecated-for-removal in Java 17–21:

```bash
# Compile with deprecation warnings enabled
mvn clean compile -Xlint:deprecation
```

Key areas to check:
- **`SecurityManager`** — removed for removal in Java 17. Search: `grep -rn "SecurityManager" perseo-main/src/`
- **`finalize()`** — deprecated for removal. Search: `grep -rn "finalize()" perseo-main/src/`
- **`java.net.URL` constructor** — deprecated in Java 20. Found in `Utils.java` line 253: `new URL(urlStr)`. Replace with `URI.create(urlStr).toURL()`.
- **`Thread.stop()`, `Thread.suspend()`, `Thread.resume()`** — removed. Search for usage.

### 3.4 (Optional) Migrate JUnit 4 → JUnit 5

**Files:**
- `perseo-main/pom.xml` (lines 51–56) — JUnit 4.13.1
- `perseo-utils/pom.xml` (lines 63–67) — JUnit 4.13.1

```xml
<!-- REMOVE: -->
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.13.1</version>
    <scope>test</scope>
</dependency>

<!-- REPLACE WITH: -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.11.3</version>
    <scope>test</scope>
</dependency>
```

Then update all test files:
- Replace `import org.junit.Test` → `import org.junit.jupiter.api.Test`
- Replace `import org.junit.Assert.*` → `import org.junit.jupiter.api.Assertions.*`
- Replace `@Before` → `@BeforeEach`, `@After` → `@AfterEach`
- Replace `@BeforeClass` → `@BeforeAll`, `@AfterClass` → `@AfterAll`
- Update assertion method names: `assertEquals(message, expected, actual)` → `assertEquals(expected, actual, message)` (message moves to last parameter)

> **Alternative:** If a full migration is too disruptive, use the JUnit Vintage engine to run JUnit 4 tests on the JUnit 5 platform:
> ```xml
> <dependency>
>     <groupId>org.junit.vintage</groupId>
>     <artifactId>junit-vintage-engine</artifactId>
>     <version>5.11.3</version>
>     <scope>test</scope>
> </dependency>
> ```

### 3.5 (Optional) Adopt Java 21 Language Features

These are optional modernization improvements. Apply incrementally and review for readability:

#### Text Blocks
Replace multi-line string concatenation with text blocks (`"""`):
```java
// Before:
String json = "{\"error\":\"" + msg + "\"}";

// After (where appropriate):
String json = """
    {"error":"%s"}
    """.formatted(msg);
```

#### Pattern Matching for `instanceof`
```java
// Before:
if (o instanceof JSONObject) {
    map.put(key, JSONObject2Map((JSONObject) o));
}

// After:
if (o instanceof JSONObject jo) {
    map.put(key, JSONObject2Map(jo));
}
```

Found in `Utils.java` lines 184–188.

#### Records
Consider converting simple data-holder classes (like `Result.java`) to records if they are essentially immutable value types.

#### Virtual Threads (Preview → Final in 21)
For HTTP callback handling in `Utils.DoHTTPPost()` (line 251), consider using virtual threads for improved concurrency:
```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> DoHTTPPost(url, content));
}
```

### 3.6 Clean Up Raw Generic Types

Fix raw generic type warnings throughout the codebase. Key locations:

| File | Line | Current | Fix |
|---|---|---|---|
| `TimeRulesStore.java` | 40 | `private HashMap<String, JSONObject> rulesInfo = new HashMap<String, JSONObject>();` | Use diamond operator: `new HashMap<>()` |
| `TimeRulesStore.java` | 160 | `rulesInfo = new HashMap<String, JSONObject>();` | Use diamond operator: `new HashMap<>()` |
| `Utils.java` | 87 | `Map<String, Object> def = new HashMap<String, Object>();` | `new HashMap<>()` |
| `Utils.java` | 160 | `ArrayList<Object> list = new ArrayList<Object>();` | `new ArrayList<>()` |
| `Utils.java` | 178 | `Map<String, Object> map = new HashMap<String, Object>();` | `new HashMap<>()` |
| `Utils.java` | 180 | `Iterator it = jo.keys();` | `Iterator<String> it = jo.keys();` |
| `Utils.java` | 422 | `Map<String, Object> def = new HashMap<String, Object>();` | `new HashMap<>()` |
| `LogLevelServlet.java` | 48 | `new HashMap<String, Level>()` | `new HashMap<>()` |
| `ServletContextMock.java` | 47 | `private Map map = new HashMap();` | `private Map<String, Object> map = new HashMap<>();` |

> **Quick find command:** `mvn clean compile -Xlint:rawtypes` to get a full list.

### 3.7 Final Validation

```bash
# Full build with all warnings
mvn clean verify -f pom.xml

# Docker build and smoke test
docker build -t perseo-core:java21 .
docker run -d --name perseo-test -p 8080:8080 perseo-core:java21
curl http://localhost:8080/perseo-core/version

# Run integration tests if available
# Verify all endpoints: /events, /rules, /admin/log, /version

docker stop perseo-test && docker rm perseo-test
```

---

## Appendix A — Full `javax.servlet` Import Inventory

Complete list of files containing `javax.servlet` imports (verified via `grep -rn "javax\.servlet" perseo-main/src/`):

| File | Lines | Imports |
|---|---|---|
| `EventsServlet.java` | 26, 29–33 | `ServletContext`, `ServletException`, `WebServlet`, `HttpServlet`, `HttpServletRequest`, `HttpServletResponse` |
| `RulesServlet.java` | 27–32 | `ServletContext`, `ServletException`, `WebServlet`, `HttpServlet`, `HttpServletRequest`, `HttpServletResponse` |
| `LogLevelServlet.java` | 26–30 | `ServletException`, `WebServlet`, `HttpServlet`, `HttpServletRequest`, `HttpServletResponse` |
| `Utils.java` | 45–46 | `ServletContext`, `HttpServletRequest` |
| `RulesManager.java` | 41 | `HttpServletResponse` |
| `ServletContextMock.java` | 30–39 | `Filter`, `FilterRegistration`, `RequestDispatcher`, `Servlet`, `ServletContext`, `ServletException`, `ServletRegistration`, `SessionCookieConfig`, `SessionTrackingMode`, `JspConfigDescriptor` |

## Appendix B — Raw Generic Types Inventory

Run `mvn clean compile -Xlint:rawtypes` for the full list. Key known occurrences:

| File | Line | Code |
|---|---|---|
| `TimeRulesStore.java` | 40 | `new HashMap<String, JSONObject>()` → use `new HashMap<>()` |
| `TimeRulesStore.java` | 92 | `new ArrayList(Arrays.asList(...))` → use `new ArrayList<>(...)` |
| `TimeRulesStore.java` | 93 | `new ArrayList(Arrays.asList(...))` → use `new ArrayList<>(...)` |
| `TimeRulesStore.java` | 160 | `new HashMap<String, JSONObject>()` → use `new HashMap<>()` |
| `Utils.java` | 180 | `Iterator it = jo.keys()` → `Iterator<String> it = jo.keys()` |
| `ServletContextMock.java` | 47 | `private Map map = new HashMap()` → `private Map<String, Object> map = new HashMap<>()` |

## Appendix C — Dependency Version Summary

| Dependency | Current Version | Phase 1 Target | Phase 2 Target | Phase 3 Target |
|---|---|---|---|---|
| Java (source/target) | 11 | 11 | 17 | 21 |
| `ca.rmen:lib-sunrise-sunset` | 1.1.1 | 1.1.1 (fix repo) | — | — |
| Cobertura → JaCoCo | 2.7 | JaCoCo 0.8.12 | — | — |
| Esper (all modules) | 8.4.0 | Latest 8.x | — | — |
| Log4j (all modules) | 2.17.2 | 2.24+ | — | — |
| `javax:javaee-web-api` | 8.0 | — | `jakarta.servlet-api:6.0.0` | — |
| Jetty (test) | 9.4.46 | — | 12.x (ee10) | — |
| JUnit | 4.13.1 | — | — | 5.11+ (optional) |
| Tomcat (Docker) | 9 | — | 10.1-jdk17 | 10.1-jdk21 |
| Build JDK (Docker) | openjdk-11-jdk | — | openjdk-17-jdk | openjdk-21-jdk |
| `javax:javaee-endorsed-api` | 6.0 | REMOVED | — | — |

---

**Execution Notes:**

- Each phase should be a separate branch/PR for easier review.
- Run `mvn clean verify` after every individual step — do not batch changes without validating.
- Keep the CI pipeline green at every commit.
- If any Esper API changes break compilation after upgrade, consult the [Esper 8.x migration notes](https://www.espertech.com/esper/).
- The `perseo_core-entrypoint.sh` script does not reference Java version directly and should not need changes.
