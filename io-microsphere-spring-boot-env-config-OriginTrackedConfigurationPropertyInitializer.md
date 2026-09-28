# OriginTrackedConfigurationPropertyInitializer

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.env.config` | **Since:** `ApplicationContextInitializer`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/config/OriginTrackedConfigurationPropertyInitializer.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/config/OriginTrackedConfigurationPropertyInitializer.java)

## Overview

`ApplicationContextInitializer` class supports origin tracked configuration property.

### Declaration

```java
public class OriginTrackedConfigurationPropertyInitializer extends ConfigurableApplicationContextInitializer implements BeanFactoryListenerAdapter
```

**Author:** Mercy

## Version Information

- **Introduced in:** `ApplicationContextInitializer`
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

#### `onBeanFactoryConfigurationFrozen`

```java
OriginTrackedConfigurationPropertyInitializer initializer =
      new OriginTrackedConfigurationPropertyInitializer();
  initializer.initialize(applicationContext);
```

```java
// Typically invoked by the Spring framework lifecycle:
  OriginTrackedConfigurationPropertyInitializer initializer =
      new OriginTrackedConfigurationPropertyInitializer();
  initializer.onBeanFactoryConfigurationFrozen(beanFactory);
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
import io.microsphere.spring.boot.env.config.OriginTrackedConfigurationPropertyInitializer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onBeanFactoryConfigurationFrozen` | Initializes the application context by storing references and registering this instance |

### Method Details

#### `onBeanFactoryConfigurationFrozen`

```java
public void onBeanFactoryConfigurationFrozen(ConfigurableListableBeanFactory beanFactory)
```

Initializes the application context by storing references and registering this instance
as a bean in the bean factory. This override sets up the `PropertySourceLoaders`
and registers this initializer for later bean factory lifecycle callbacks.

### Example Usage
<pre>`OriginTrackedConfigurationPropertyInitializer initializer =
      new OriginTrackedConfigurationPropertyInitializer();
  initializer.initialize(applicationContext);
`</pre>

## See Also

- `ConfigurableEnvironment`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
