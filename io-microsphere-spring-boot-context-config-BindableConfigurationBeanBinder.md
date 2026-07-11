# BindableConfigurationBeanBinder

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.config` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/config/BindableConfigurationBeanBinder.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/config/BindableConfigurationBeanBinder.java)

## Overview

A `ConfigurationBeanBinder` implementation based on Spring Boot 2's `Binder`,
which binds configuration properties to a given bean using `Bindable`.

### Example Usage
<pre>`Map properties = new HashMap<>();
    properties.put("app.name", "demo");
    MyConfigBean bean = new MyConfigBean();
    BindableConfigurationBeanBinder binder = new BindableConfigurationBeanBinder();
    binder.bind(properties, true, true, bean);
    // bean.getAppName() == "demo"
`</pre>

### Declaration

```java
public class BindableConfigurationBeanBinder implements ConfigurationBeanBinder
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.32-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
Map<String, Object> properties = new HashMap<>();
    properties.put("app.name", "demo");
    MyConfigBean bean = new MyConfigBean();
    BindableConfigurationBeanBinder binder = new BindableConfigurationBeanBinder();
    binder.bind(properties, true, true, bean);
    // bean.getAppName() == "demo"
```

### Method Examples

#### `setConversionService`

```java
BindableConfigurationBeanBinder binder = new BindableConfigurationBeanBinder();
  binder.setConversionService(new DefaultConversionService());
```

#### `bind`

```java
Map<String, Object> properties = new HashMap<>();
  properties.put("name", "demo");
  MyBean bean = new MyBean();
  binder.bind(properties, true, true, bean);
  // bean.getName() returns "demo"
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
import io.microsphere.spring.boot.context.config.BindableConfigurationBeanBinder;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setConversionService` | Sets the `ConversionService` used during property binding to convert |
| `bind` | Binds the given configuration properties to the specified bean using Spring Boot's |

### Method Details

#### `setConversionService`

```java
public void setConversionService(ConversionService conversionService)
```

Sets the `ConversionService` used during property binding to convert
property values to the target types.

### Example Usage
<pre>`BindableConfigurationBeanBinder binder = new BindableConfigurationBeanBinder();
  binder.setConversionService(new DefaultConversionService());
`</pre>

#### `bind`

```java
public void bind(Map<String, Object> configurationProperties, boolean ignoreUnknownFields,
                     boolean ignoreInvalidFields, Object configurationBean)
```

Binds the given configuration properties to the specified bean using Spring Boot's
`Binder`. Unknown and invalid fields can be optionally ignored.

### Example Usage
<pre>`Map properties = new HashMap<>();
  properties.put("name", "demo");
  MyBean bean = new MyBean();
  binder.bind(properties, true, true, bean);
  // bean.getName() returns "demo"
`</pre>

## See Also

- `DefaultConfigurationBeanBinder`
- `ConfigurationBeanBinder`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
