# ConfigurationPropertiesBeanContext

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.bind` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/ConfigurationPropertiesBeanContext.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/ConfigurationPropertiesBeanContext.java)

## Overview

The context for the bean annotated `ConfigurationProperties @ConfigurationProperties`

### Declaration

```java
class ConfigurationPropertiesBeanContext
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.16-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `setProperty`

```java
ConfigurationPropertiesBeanContext ctx = new ConfigurationPropertiesBeanContext(
      MyProps.class, annotation, "app", applicationContext);
  MyProps bean = applicationContext.getBean(MyProps.class);
  ctx.initialize(bean);
```

```java
ConfigurationPropertiesBeanContext ctx = ...;
  ConfigurationProperty property = context.getConfigurationProperty();
  ctx.setProperty(property, "newValue");
```

#### `getPrefix`

```java
ConfigurationPropertiesBeanContext ctx = ...;
  String prefix = ctx.getPrefix(); // e.g. "app.datasource"
```

#### `getBeanClass`

```java
ConfigurationPropertiesBeanContext ctx = ...;
  Class<?> beanClass = ctx.getBeanClass(); // e.g. MyProps.class
```

#### `getPropertyValue`

```java
ConfigurationPropertiesBeanContext ctx = ...;
  Object value = ctx.getPropertyValue("name"); // e.g. "myApp"
```

#### `getInitializedBean`

```java
ConfigurationPropertiesBeanContext ctx = ...;
  Object initializedBean = ctx.getInitializedBean();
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
import io.microsphere.spring.boot.context.properties.bind.ConfigurationPropertiesBeanContext;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setProperty` | Constructor |
| `getPrefix` | Returns the property name prefix for the `ConfigurationProperties @ConfigurationProperties` bean. |
| `getBeanClass` | Returns the class of the `ConfigurationProperties @ConfigurationProperties` bean. |
| `getPropertyValue` | Returns the current value of the specified property from the initialized bean. |
| `getInitializedBean` | Returns the initialized bean instance that mirrors the original bean's property values. |

### Method Details

#### `getPrefix`

```java
public String getPrefix()
```

Returns the property name prefix for the `ConfigurationProperties @ConfigurationProperties` bean.

### Example Usage
<pre>`ConfigurationPropertiesBeanContext ctx = ...;
  String prefix = ctx.getPrefix(); // e.g. "app.datasource"
`</pre>

#### `getBeanClass`

```java
public Class<?> getBeanClass()
```

Returns the class of the `ConfigurationProperties @ConfigurationProperties` bean.

### Example Usage
<pre>`ConfigurationPropertiesBeanContext ctx = ...;
  Class beanClass = ctx.getBeanClass(); // e.g. MyProps.class
`</pre>

#### `getPropertyValue`

```java
public Object getPropertyValue(String name)
```

Returns the current value of the specified property from the initialized bean.

### Example Usage
<pre>`ConfigurationPropertiesBeanContext ctx = ...;
  Object value = ctx.getPropertyValue("name"); // e.g. "myApp"
`</pre>

#### `getInitializedBean`

```java
public Object getInitializedBean()
```

Returns the initialized bean instance that mirrors the original bean's property values.

### Example Usage
<pre>`ConfigurationPropertiesBeanContext ctx = ...;
  Object initializedBean = ctx.getInitializedBean();
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
