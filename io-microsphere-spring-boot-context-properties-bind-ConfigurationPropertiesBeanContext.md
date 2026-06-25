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

#### `getBeanClass`

```java
ConfigurationPropertiesBeanContext ctx = ...;
  Class<?> beanClass = ctx.getBeanClass(); // e.g. MyProps.class
```

#### `getAnnotation`

```java
ConfigurationPropertiesBeanContext ctx = ...;
  ConfigurationProperties annotation = ctx.getAnnotation();
```

#### `getPrefix`

```java
ConfigurationPropertiesBeanContext ctx = ...;
  String prefix = ctx.getPrefix(); // e.g. "app.datasource"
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
| `getBeanClass` | The `Class#getName() class name` of `org.springframework.boot.context.properties.bind.JavaBeanBinder.BeanProperty` |
| `getAnnotation` | Returns the `ConfigurationProperties @ConfigurationProperties` annotation. |
| `getPrefix` | Returns the property name prefix for the `ConfigurationProperties @ConfigurationProperties` bean. |
| `getInitializedBean` | Returns the initialized bean instance that mirrors the original bean's property values. |

### Method Details

#### `getBeanClass`

```java
public Class<?> getBeanClass()
```

The `Class#getName() class name` of `org.springframework.boot.context.properties.bind.JavaBeanBinder.BeanProperty`
/
private static final String BEAN_PROPERTY_CLASS_NAME = "org.springframework.boot.context.properties.bind.JavaBeanBinder$BeanProperty";

private static final ClassLoader classLoader = ConfigurationProperties.class.getClassLoader();

/**
The `Class` of `org.springframework.boot.context.properties.bind.JavaBeanBinder.BeanProperty`
/
private static final Class BEAN_PROPERTY_CLASS = loadClass(classLoader, BEAN_PROPERTY_CLASS_NAME);

private final ResolvableType beanType;

private final ConfigurationProperties annotation;

private final String prefix;

private final ConfigurableApplicationContext context;

/**
The `ConfigurationPropertiesBeanProperty` map which key is the `ConfigurationPropertyName` and
value is the `ConfigurationPropertiesBeanProperty`.
/
private final Map beanProperties;

private volatile Object initializedBean;

/**
Constructor

#### `getAnnotation`

```java
public ConfigurationProperties getAnnotation()
```

Returns the `ConfigurationProperties @ConfigurationProperties` annotation.

### Example Usage
<pre>`ConfigurationPropertiesBeanContext ctx = ...;
  ConfigurationProperties annotation = ctx.getAnnotation();
`</pre>

#### `getPrefix`

```java
public String getPrefix()
```

Returns the property name prefix for the `ConfigurationProperties @ConfigurationProperties` bean.

### Example Usage
<pre>`ConfigurationPropertiesBeanContext ctx = ...;
  String prefix = ctx.getPrefix(); // e.g. "app.datasource"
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
