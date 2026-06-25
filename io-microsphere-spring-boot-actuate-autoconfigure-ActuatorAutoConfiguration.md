# ActuatorAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-boot-actuator` | **Package:** `io.microsphere.spring.boot.actuate.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-actuator/src/main/java/io/microsphere/spring/boot/actuate/autoconfigure/ActuatorAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-actuator/src/main/java/io/microsphere/spring/boot/actuate/autoconfigure/ActuatorAutoConfiguration.java)

## Overview

Actuator Spring Boot Auto-Configuration

### Declaration

```java
public class ActuatorAutoConfiguration
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.25-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `actuatorTaskScheduler`

```java
// Declared as a Spring bean; injected via:
  @Autowired
  @Qualifier("actuatorTaskScheduler")
  ThreadPoolTaskScheduler scheduler;
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-boot-actuator</artifactId>
    <version>${microsphere-spring-boot.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-boot-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring-boot#getting-started) guide.

### Import

```java
import io.microsphere.spring.boot.actuate.autoconfigure.ActuatorAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `actuatorTaskScheduler` | The default value of `ThreadPoolTaskScheduler#setPoolSize(int)` for Actuator : "1" |

### Method Details

#### `actuatorTaskScheduler`

```java
public ThreadPoolTaskScheduler actuatorTaskScheduler(
            @Value(TASK_SCHEDULER_POOL_SIZE_VALUE_EXPRESSION)
```

The default value of `ThreadPoolTaskScheduler#setPoolSize(int)` for Actuator : "1"
/
static final String DEFAULT_TASK_SCHEDULER_POOL_SIZE = "1";

/**
The property name of `ThreadPoolTaskScheduler#setPoolSize(int)` for Actuator :
"microsphere.spring.boot.actuator.task-scheduler.pool-size"
/

## See Also

- `EnableAutoConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
