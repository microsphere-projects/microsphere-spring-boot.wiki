# ConfigurationPropertiesBeanInfo

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/ConfigurationPropertiesBeanInfo.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/ConfigurationPropertiesBeanInfo.java)

## Overview

The information class for introspecting the bean annotated `ConfigurationProperties @ConfigurationProperties`.

### Example Usage
<pre>`// Create instance with bean class only
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(MyConfiguration.class);

// Create instance with bean class and annotation
ConfigurationProperties annotation = MyConfiguration.class.getAnnotation(ConfigurationProperties.class);
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(MyConfiguration.class, annotation);

// Create instance with all parameters
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(
    MyConfiguration.class,
    annotation,
    "my.config.prefix"
);

// Access properties
Class beanClass = info.getBeanClass();
String prefix = info.getPrefix();
List descriptors = info.getPropertyDescriptors();
PropertyDescriptor descriptor = info.getPropertyDescriptor("propertyName");
`</pre>

### Declaration

```java
public class ConfigurationPropertiesBeanInfo
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.31-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Create instance with bean class only
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(MyConfiguration.class);

// Create instance with bean class and annotation
ConfigurationProperties annotation = MyConfiguration.class.getAnnotation(ConfigurationProperties.class);
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(MyConfiguration.class, annotation);

// Create instance with all parameters
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(
    MyConfiguration.class,
    annotation,
    "my.config.prefix"
);

// Access properties
Class<?> beanClass = info.getBeanClass();
String prefix = info.getPrefix();
List<PropertyDescriptor> descriptors = info.getPropertyDescriptors();
PropertyDescriptor descriptor = info.getPropertyDescriptor("propertyName");
```

### Method Examples

#### `getBeanClass`

```java
@ConfigurationProperties(prefix = "app")
  public class AppProperties { }

  ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(AppProperties.class);
```

```java
ConfigurationProperties annotation = AppProperties.class.getAnnotation(ConfigurationProperties.class);
  ConfigurationPropertiesBeanInfo info =
      new ConfigurationPropertiesBeanInfo(AppProperties.class, annotation);
```

```java
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(AppProperties.class);
  Class<?> beanClass = info.getBeanClass(); // AppProperties.class
```

#### `getAnnotation`

```java
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(AppProperties.class);
  ConfigurationProperties annotation = info.getAnnotation();
  String prefix = annotation.prefix();
```

#### `getPrefix`

```java
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(AppProperties.class);
  String prefix = info.getPrefix(); // e.g. "app"
```

#### `getPropertyDescriptors`

```java
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(AppProperties.class);
  List<PropertyDescriptor> descriptors = info.getPropertyDescriptors();
  descriptors.forEach(d -> System.out.println(d.getName()));
```

#### `getPropertyDescriptor`

```java
ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(AppProperties.class);
  PropertyDescriptor descriptor = info.getPropertyDescriptor("name");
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
import io.microsphere.spring.boot.context.properties.ConfigurationPropertiesBeanInfo;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getBeanClass` | Constructs a `ConfigurationPropertiesBeanInfo` by introspecting the given bean class |
| `getAnnotation` | Returns the `ConfigurationProperties` annotation of the bean. |
| `getPrefix` | Returns the property name prefix for this configuration properties bean. |
| `getPropertyDescriptors` | Returns all `PropertyDescriptor`s of the bean class. |
| `getPropertyDescriptor` | Returns the `PropertyDescriptor` for the specified property name. |

### Method Details

#### `getBeanClass`

```java
public Class<?> getBeanClass()
```

Constructs a `ConfigurationPropertiesBeanInfo` by introspecting the given bean class
for its `ConfigurationProperties @ConfigurationProperties` annotation.

### Example Usage
<pre>{@code

#### `getAnnotation`

```java
public ConfigurationProperties getAnnotation()
```

Returns the `ConfigurationProperties` annotation of the bean.

### Example Usage
<pre>`ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(AppProperties.class);
  ConfigurationProperties annotation = info.getAnnotation();
  String prefix = annotation.prefix();
`</pre>

#### `getPrefix`

```java
public String getPrefix()
```

Returns the property name prefix for this configuration properties bean.

### Example Usage
<pre>`ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(AppProperties.class);
  String prefix = info.getPrefix(); // e.g. "app"
`</pre>

#### `getPropertyDescriptors`

```java
public List<PropertyDescriptor> getPropertyDescriptors()
```

Returns all `PropertyDescriptor`s of the bean class.

### Example Usage
<pre>`ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(AppProperties.class);
  List descriptors = info.getPropertyDescriptors();
  descriptors.forEach(d -> System.out.println(d.getName()));
`</pre>

#### `getPropertyDescriptor`

```java
public PropertyDescriptor getPropertyDescriptor(String name)
```

Returns the `PropertyDescriptor` for the specified property name.

### Example Usage
<pre>`ConfigurationPropertiesBeanInfo info = new ConfigurationPropertiesBeanInfo(AppProperties.class);
  PropertyDescriptor descriptor = info.getPropertyDescriptor("name");
`</pre>

## See Also

- `ConfigurationProperties`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
