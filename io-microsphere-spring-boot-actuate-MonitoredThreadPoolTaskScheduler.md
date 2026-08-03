# MonitoredThreadPoolTaskScheduler

**Type:** `Class` | **Module:** `microsphere-spring-boot-actuator` | **Package:** `io.microsphere.spring.boot.actuate` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-actuator/src/main/java/io/microsphere/spring/boot/actuate/MonitoredThreadPoolTaskScheduler.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-actuator/src/main/java/io/microsphere/spring/boot/actuate/MonitoredThreadPoolTaskScheduler.java)

## Overview

`ThreadPoolTaskScheduler` with `ExecutorServiceMetrics` features

### Declaration

```java
public class MonitoredThreadPoolTaskScheduler extends ThreadPoolTaskScheduler implements ApplicationContextAware, SmartInitializingSingleton
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.33-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getScheduledExecutor`

```java
MonitoredThreadPoolTaskScheduler scheduler = new MonitoredThreadPoolTaskScheduler();
  scheduler.setPoolSize(2);
  scheduler.initialize();
```

```java
// Invoked internally during initialize(); not called directly.
  // The created executor is wrapped with monitoring support.
```

```java
MonitoredThreadPoolTaskScheduler scheduler = new MonitoredThreadPoolTaskScheduler();
  scheduler.initialize();
  ScheduledExecutorService executor = scheduler.getScheduledExecutor();
```

#### `afterSingletonsInstantiated`

```java
// Called automatically by Spring after all singletons are instantiated.
  // Registers the scheduled executor with the MeterRegistry for metrics collection.
```

#### `setBeanName`

```java
// Called automatically by the Spring container during bean initialization.
  scheduler.setBeanName("actuatorTaskScheduler");
```

#### `setApplicationContext`

```java
// Called automatically by the Spring container.
  scheduler.setApplicationContext(applicationContext);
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
import io.microsphere.spring.boot.actuate.MonitoredThreadPoolTaskScheduler;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getScheduledExecutor` | Constructs a new `MonitoredThreadPoolTaskScheduler` instance, delegating to the |
| `afterSingletonsInstantiated` | Initializes the `ExecutorServiceMetrics` monitoring by obtaining the `MeterRegistry` |
| `setBeanName` | Stores the bean name for use as the metrics identifier and delegates to the parent implementation. |
| `setApplicationContext` | Stores the `ApplicationContext` reference for later retrieval of the `MeterRegistry`. |

### Method Details

#### `getScheduledExecutor`

```java
public ScheduledExecutorService getScheduledExecutor()
```

Constructs a new `MonitoredThreadPoolTaskScheduler` instance, delegating to the
parent `ThreadPoolTaskScheduler` constructor.

### Example Usage
<pre>`MonitoredThreadPoolTaskScheduler scheduler = new MonitoredThreadPoolTaskScheduler();
  scheduler.setPoolSize(2);
  scheduler.initialize();
`</pre>
/
public MonitoredThreadPoolTaskScheduler() {
super();
}

/**
Creates the underlying `ScheduledExecutorService` and wraps it in a
`DelegatingScheduledExecutorService` for later monitoring instrumentation.

### Example Usage
<pre>`// Invoked internally during initialize(); not called directly.
  // The created executor is wrapped with monitoring support.
`</pre>

#### `afterSingletonsInstantiated`

```java
public void afterSingletonsInstantiated()
```

Initializes the `ExecutorServiceMetrics` monitoring by obtaining the `MeterRegistry`
from the `ApplicationContext` and wrapping the underlying executor.

### Example Usage
<pre>`// Called automatically by Spring after all singletons are instantiated.
  // Registers the scheduled executor with the MeterRegistry for metrics collection.
`</pre>

#### `setBeanName`

```java
public void setBeanName(String name)
```

Stores the bean name for use as the metrics identifier and delegates to the parent implementation.

### Example Usage
<pre>`// Called automatically by the Spring container during bean initialization.
  scheduler.setBeanName("actuatorTaskScheduler");
`</pre>

#### `setApplicationContext`

```java
public void setApplicationContext(ApplicationContext applicationContext)
```

Stores the `ApplicationContext` reference for later retrieval of the `MeterRegistry`.

### Example Usage
<pre>`// Called automatically by the Spring container.
  scheduler.setApplicationContext(applicationContext);
`</pre>

## See Also

- `ThreadPoolTaskScheduler`
- `ExecutorServiceMetrics`
- `io.micrometer.core.instrument.internal.TimedScheduledExecutorService`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
