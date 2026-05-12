# LoggingSpringApplicationRunListener

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.listener` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/listener/LoggingSpringApplicationRunListener.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/listener/LoggingSpringApplicationRunListener.java)

## Overview

`SpringApplicationRunListener` class for logging based on `SpringApplicationRunListenerAdapter`

### Declaration

```java
public class LoggingSpringApplicationRunListener extends SpringApplicationRunListenerAdapter
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.13-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `starting`

```java
// Typically instantiated by Spring Boot via spring.factories
  // io.microsphere.spring.boot.listener.LoggingSpringApplicationRunListener
  SpringApplication app = new SpringApplication(MyApplication.class);
  app.run(args);
```

```java
// This method is called automatically by Spring Boot during the starting phase.
  // It logs: "starting... : {bootstrapContext}"
```

#### `starting`

```java
// This method is called automatically by Spring Boot during the starting phase.
  // It logs: "starting..."
```

#### `environmentPrepared`

```java
// This method is called automatically by Spring Boot after environment preparation.
  // It logs: "environmentPrepared : {environment}"
```

#### `contextPrepared`

```java
// This method is called automatically by Spring Boot after context preparation.
  // It logs: "contextPrepared : {context}"
```

#### `contextLoaded`

```java
// This method is called automatically by Spring Boot after context loading.
  // It logs: "contextLoaded : {context}"
```

#### `started`

```java
// This method is called automatically by Spring Boot after the context is started.
  // It logs: "started : {context}"
```

#### `running`

```java
// This method is called automatically by Spring Boot when the application is running.
  // It logs: "running : {context}"
```

#### `failed`

```java
// This method is called automatically by Spring Boot when the application fails.
  // It logs: "failed : {exception}"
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
import io.microsphere.spring.boot.listener.LoggingSpringApplicationRunListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `starting` | Construct a new `LoggingSpringApplicationRunListener`. |
| `starting` | Logs the starting phase of the application (legacy callback without bootstrap context). |
| `environmentPrepared` | Logs that the `ConfigurableEnvironment` has been prepared. |
| `contextPrepared` | Logs that the `ConfigurableApplicationContext` has been prepared. |
| `contextLoaded` | Logs that the `ConfigurableApplicationContext` has been loaded with bean definitions. |
| `started` | Logs that the application context has been started. |
| `running` | Logs that the application is fully running. |
| `failed` | Logs that the application has failed to start with the given exception. |

### Method Details

#### `starting`

```java
public void starting(ConfigurableBootstrapContext bootstrapContext)
```

Construct a new `LoggingSpringApplicationRunListener`.

### Example Usage
<pre>`// Typically instantiated by Spring Boot via spring.factories
  // io.microsphere.spring.boot.listener.LoggingSpringApplicationRunListener
  SpringApplication app = new SpringApplication(MyApplication.class);
  app.run(args);
`</pre>

#### `starting`

```java
public void starting()
```

Logs the starting phase of the application (legacy callback without bootstrap context).

### Example Usage
<pre>`// This method is called automatically by Spring Boot during the starting phase.
  // It logs: "starting..."
`</pre>

#### `environmentPrepared`

```java
public void environmentPrepared(ConfigurableEnvironment environment)
```

Logs that the `ConfigurableEnvironment` has been prepared.

### Example Usage
<pre>`// This method is called automatically by Spring Boot after environment preparation.
  // It logs: "environmentPrepared : {environment`"
}</pre>

#### `contextPrepared`

```java
public void contextPrepared(ConfigurableApplicationContext context)
```

Logs that the `ConfigurableApplicationContext` has been prepared.

### Example Usage
<pre>`// This method is called automatically by Spring Boot after context preparation.
  // It logs: "contextPrepared : {context`"
}</pre>

#### `contextLoaded`

```java
public void contextLoaded(ConfigurableApplicationContext context)
```

Logs that the `ConfigurableApplicationContext` has been loaded with bean definitions.

### Example Usage
<pre>`// This method is called automatically by Spring Boot after context loading.
  // It logs: "contextLoaded : {context`"
}</pre>

#### `started`

```java
public void started(ConfigurableApplicationContext context)
```

Logs that the application context has been started.

### Example Usage
<pre>`// This method is called automatically by Spring Boot after the context is started.
  // It logs: "started : {context`"
}</pre>

#### `running`

```java
public void running(ConfigurableApplicationContext context)
```

Logs that the application is fully running.

### Example Usage
<pre>`// This method is called automatically by Spring Boot when the application is running.
  // It logs: "running : {context`"
}</pre>

#### `failed`

```java
public void failed(ConfigurableApplicationContext context, Throwable exception)
```

Logs that the application has failed to start with the given exception.

### Example Usage
<pre>`// This method is called automatically by Spring Boot when the application fails.
  // It logs: "failed : {exception`"
}</pre>

## See Also

- `SpringApplicationRunListenerAdapter`
- `SpringApplicationRunListener`
- `SpringApplicationUtils`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
