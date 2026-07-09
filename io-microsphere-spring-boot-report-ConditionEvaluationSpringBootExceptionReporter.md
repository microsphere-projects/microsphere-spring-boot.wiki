# ConditionEvaluationSpringBootExceptionReporter

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.report` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/report/ConditionEvaluationSpringBootExceptionReporter.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/report/ConditionEvaluationSpringBootExceptionReporter.java)

## Overview

Spring Boot Conditions `SpringBootExceptionReporter`

### Declaration

```java
public class ConditionEvaluationSpringBootExceptionReporter implements SpringBootExceptionReporter
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.31-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `reportException`

```java
ConfigurableApplicationContext context = SpringApplication.run(MyApp.class, args);
  ConditionEvaluationSpringBootExceptionReporter reporter =
      new ConditionEvaluationSpringBootExceptionReporter(context);
```

```java
SpringBootExceptionReporter reporter =
      new ConditionEvaluationSpringBootExceptionReporter(context);
  boolean handled = reporter.reportException(new RuntimeException("Startup failed"));
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-boot-core</artifactId>
    <version>${microsphere-spring-boot.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-boot-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring-boot#getting-started) guide.

### Import

```java
import io.microsphere.spring.boot.report.ConditionEvaluationSpringBootExceptionReporter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `reportException` | Constructs a new `ConditionEvaluationSpringBootExceptionReporter` with the given application context. |

### Method Details

#### `reportException`

```java
public boolean reportException(Throwable failure)
```

Constructs a new `ConditionEvaluationSpringBootExceptionReporter` with the given application context.

### Example Usage
<pre>`ConfigurableApplicationContext context = SpringApplication.run(MyApp.class, args);
  ConditionEvaluationSpringBootExceptionReporter reporter =
      new ConditionEvaluationSpringBootExceptionReporter(context);
`</pre>

## See Also

- `ConditionEvaluationReport`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
