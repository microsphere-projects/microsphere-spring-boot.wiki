# ConditionEvaluationReportInitializer

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.report` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/report/ConditionEvaluationReportInitializer.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/report/ConditionEvaluationReportInitializer.java)

## Overview

`ConditionEvaluationReport` initializer

### Declaration

```java
public class ConditionEvaluationReportInitializer implements ApplicationContextInitializer<ConfigurableApplicationContext>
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

#### `initialize`

```java
ConditionEvaluationReportInitializer initializer = new ConditionEvaluationReportInitializer();
  initializer.initialize(applicationContext);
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
import io.microsphere.spring.boot.report.ConditionEvaluationReportInitializer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `initialize` | Initializes the `ConditionEvaluationReport` by registering a |

### Method Details

#### `initialize`

```java
public void initialize(ConfigurableApplicationContext applicationContext)
```

Initializes the `ConditionEvaluationReport` by registering a
`org.springframework.beans.factory.config.BeanFactoryPostProcessor` that builds
the report for the application context's bean factory.

### Example Usage
<pre>`ConditionEvaluationReportInitializer initializer = new ConditionEvaluationReportInitializer();
  initializer.initialize(applicationContext);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
