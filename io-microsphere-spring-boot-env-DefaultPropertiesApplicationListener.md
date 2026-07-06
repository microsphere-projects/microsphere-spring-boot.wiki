# DefaultPropertiesApplicationListener

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.env` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/DefaultPropertiesApplicationListener.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/DefaultPropertiesApplicationListener.java)

## Overview

`ApplicationListener` implementation that handles `ApplicationEnvironmentPreparedEvent`
to process and merge default properties from various sources into Spring Boot application environment.



This listener works at `ApplicationEnvironmentPreparedEvent` phase, which occurs after the
`org.springframework.core.env.Environment` is prepared but before the application context
is created. It collects default properties from multiple sources including:


  - `DefaultPropertiesPostProcessor` implementations loaded via Spring Factories mechanism
  - Resources specified through `io.microsphere.spring.boot.util.SpringApplicationUtils#getDefaultPropertiesResources()`


### Example Usage


Example usage in a custom `DefaultPropertiesPostProcessor`:

<pre>{@code
public class CustomDefaultPropertiesPostProcessor implements DefaultPropertiesPostProcessor {

### Declaration

```java
public class DefaultPropertiesApplicationListener implements ApplicationListener<ApplicationEnvironmentPreparedEvent>, Ordered
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.29-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Example 1

```java
public class CustomDefaultPropertiesPostProcessor implements DefaultPropertiesPostProcessor {

    @Override
    public void initializeResources(Set<String> defaultPropertiesResources) {
        defaultPropertiesResources.add("classpath*:META-INF/custom-default.properties");
    }

    @Override
    public void postProcess(Map<String> defaultProperties) {
        // Add or modify default properties
        defaultProperties.put("custom.property", "defaultValue");
    }
}
```

### Example 2

```java
io.microsphere.spring.boot.env.DefaultPropertiesPostProcessor=\
com.example.CustomDefaultPropertiesPostProcessor
```

### Method Examples

#### `onApplicationEvent`

```java
DefaultPropertiesApplicationListener listener = new DefaultPropertiesApplicationListener();
  listener.onApplicationEvent(event);
```

```java
DefaultPropertiesApplicationListener listener = new DefaultPropertiesApplicationListener();
  // Typically invoked automatically by the Spring event system:
  listener.onApplicationEvent(applicationEnvironmentPreparedEvent);
```

#### `getOrder`

```java
DefaultPropertiesApplicationListener listener = new DefaultPropertiesApplicationListener();
  int order = listener.getOrder();
  System.out.println("Listener order: " + order);
```

#### `setOrder`

```java
DefaultPropertiesApplicationListener listener = new DefaultPropertiesApplicationListener();
  listener.setOrder(Ordered.HIGHEST_PRECEDENCE);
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
import io.microsphere.spring.boot.env.DefaultPropertiesApplicationListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onApplicationEvent` | Constructs a new `DefaultPropertiesApplicationListener` with the |
| `getOrder` | Returns the order value of this listener. Lower values have higher priority. |
| `setOrder` | Sets the order value of this listener. Lower values have higher priority. |

### Method Details

#### `onApplicationEvent`

```java
public void onApplicationEvent(ApplicationEnvironmentPreparedEvent event)
```

Constructs a new `DefaultPropertiesApplicationListener` with the
`#DEFAULT_ORDER default order`.

### Example Usage
<pre>`DefaultPropertiesApplicationListener listener = new DefaultPropertiesApplicationListener();
  listener.onApplicationEvent(event);
`</pre>
/
public DefaultPropertiesApplicationListener() {
this.setOrder(DEFAULT_ORDER);
}

/**
Handles the `ApplicationEnvironmentPreparedEvent` by processing and merging
default properties from various sources into the Spring Boot application environment.

### Example Usage
<pre>`DefaultPropertiesApplicationListener listener = new DefaultPropertiesApplicationListener();
  // Typically invoked automatically by the Spring event system:
  listener.onApplicationEvent(applicationEnvironmentPreparedEvent);
`</pre>

#### `getOrder`

```java
public int getOrder()
```

Returns the order value of this listener. Lower values have higher priority.

### Example Usage
<pre>`DefaultPropertiesApplicationListener listener = new DefaultPropertiesApplicationListener();
  int order = listener.getOrder();
  System.out.println("Listener order: " + order);
`</pre>

#### `setOrder`

```java
public void setOrder(int order)
```

Sets the order value of this listener. Lower values have higher priority.

### Example Usage
<pre>`DefaultPropertiesApplicationListener listener = new DefaultPropertiesApplicationListener();
  listener.setOrder(Ordered.HIGHEST_PRECEDENCE);
`</pre>

## See Also

- `SpringApplication#setDefaultProperties`
- `DefaultPropertiesPostProcessor`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
