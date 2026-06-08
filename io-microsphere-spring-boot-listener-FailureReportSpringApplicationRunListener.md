# FailureReportSpringApplicationRunListener

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.listener` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/listener/FailureReportSpringApplicationRunListener.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/listener/FailureReportSpringApplicationRunListener.java)

## Overview

`SpringApplicationRunListener` Failure Report

### Declaration

```java
public class FailureReportSpringApplicationRunListener extends SpringApplicationRunListenerAdapter
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.20-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `failed`

```java
// Typically instantiated by Spring Boot via spring.factories
  // io.microsphere.spring.boot.listener.FailureReportSpringApplicationRunListener
  SpringApplication app = new SpringApplication(MyApplication.class);
  app.run(args);
```

```java
// This method is called automatically by Spring Boot when the application fails to start.
  // The failure report will be printed to System.err:
  // "The Spring Boot application fails to start. The causes are as follows:"
  // followed by the stack trace.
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
import io.microsphere.spring.boot.listener.FailureReportSpringApplicationRunListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `failed` | Construct a new `FailureReportSpringApplicationRunListener`. |

### Method Details

#### `failed`

```java
public void failed(ConfigurableApplicationContext context, Throwable exception)
```

Construct a new `FailureReportSpringApplicationRunListener`.

### Example Usage
<pre>`// Typically instantiated by Spring Boot via spring.factories
  // io.microsphere.spring.boot.listener.FailureReportSpringApplicationRunListener
  SpringApplication app = new SpringApplication(MyApplication.class);
  app.run(args);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
