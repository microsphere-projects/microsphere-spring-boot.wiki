# ConditionEvaluationReportListener

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.report` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/report/ConditionEvaluationReportListener.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/report/ConditionEvaluationReportListener.java)

## Overview

Spring Boot Conditions Evaluation report listener

### Declaration

```java
public class ConditionEvaluationReportListener implements ApplicationListener<ApplicationReadyEvent>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.35-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `onApplicationEvent`

```java
ConditionEvaluationReportListener listener = new ConditionEvaluationReportListener();
  // Typically invoked by the Spring event system:
  listener.onApplicationEvent(applicationReadyEvent);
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
import io.microsphere.spring.boot.report.ConditionEvaluationReportListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onApplicationEvent` | Handles the `ApplicationReadyEvent` by reporting the condition evaluation results |

### Method Details

#### `onApplicationEvent`

```java
public void onApplicationEvent(ApplicationReadyEvent event)
```

Handles the `ApplicationReadyEvent` by reporting the condition evaluation results
for the application context that triggered the event.

### Example Usage
<pre>`ConditionEvaluationReportListener listener = new ConditionEvaluationReportListener();
  // Typically invoked by the Spring event system:
  listener.onApplicationEvent(applicationReadyEvent);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
