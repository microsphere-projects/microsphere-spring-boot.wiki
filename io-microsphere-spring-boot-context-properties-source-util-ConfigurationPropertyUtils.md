# ConfigurationPropertyUtils

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.source.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/source/util/ConfigurationPropertyUtils.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/source/util/ConfigurationPropertyUtils.java)

## Overview

The utilities class of `ConfigurationProperty`

### Declaration

```java
public abstract class ConfigurationPropertyUtils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.27-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getPrefix`

```java
ConfigurationPropertyName name = ConfigurationPropertyName.of("server.port");
BindContext context = ...; // assume depth = 0
String prefix = getPrefix(name, context); // returns "server.port"

ConfigurationPropertyName name2 = ConfigurationPropertyName.of("spring.datasource.url");
BindContext context2 = ...; // assume depth = 1
String prefix2 = getPrefix(name2, context2); // returns "spring.datasource"
```

#### `toDashedForm`

```java
String result1 = toDashedForm("userName");     // returns "user-name"
String result2 = toDashedForm("firstName");    // returns "first-name"
String result3 = toDashedForm("URL");          // returns "url"
String result4 = toDashedForm("myURL");        // returns "my-url"
String result5 = toDashedForm("user_name");    // returns "user-name"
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
import io.microsphere.spring.boot.context.properties.source.util.ConfigurationPropertyUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getPrefix` | The `Class#getName() class name` of `org.springframework.boot.context.properties.bind.JavaBeanBinder.BeanProperty` |
| `getSource` | Get the source of the specified `ConfigurationPropertyName` |
| `getParent` | Return the parent of this `ConfigurationPropertyName` or |
| `toDashedForm` | Return the specified Java Bean property name in dashed form. |
| `newConfigurationPropertiesBeanProperty` | Create a new `ConfigurationPropertiesBeanProperty` from the specified `Bindable` |

### Method Details

#### `getPrefix`

```java
public static String getPrefix(ConfigurationPropertyName name, BindContext context)
```

The `Class#getName() class name` of `org.springframework.boot.context.properties.bind.JavaBeanBinder.BeanProperty`
/
private static final String BEAN_PROPERTY_CLASS_NAME = "org.springframework.boot.context.properties.bind.JavaBeanBinder$BeanProperty";

private static final ClassLoader classLoader = ConfigurationProperties.class.getClassLoader();

/**
The `Class` of `org.springframework.boot.context.properties.bind.JavaBeanBinder.BeanProperty`
/
private static final Class BEAN_PROPERTY_CLASS = loadClass(classLoader, BEAN_PROPERTY_CLASS_NAME);

/**
Get the prefix of the specified `ConfigurationPropertyName`

### Example Usage
<pre>`ConfigurationPropertyName name = ConfigurationPropertyName.of("server.port");
BindContext context = ...; // assume depth = 0
String prefix = getPrefix(name, context); // returns "server.port"

ConfigurationPropertyName name2 = ConfigurationPropertyName.of("spring.datasource.url");
BindContext context2 = ...; // assume depth = 1
String prefix2 = getPrefix(name2, context2); // returns "spring.datasource"
`</pre>

#### `getSource`

```java
public static String getSource(ConfigurationPropertyName name)
```

Get the source of the specified `ConfigurationPropertyName`

#### `getParent`

```java
public static ConfigurationPropertyName getParent(ConfigurationPropertyName name)
```

Return the parent of this `ConfigurationPropertyName` or
`ConfigurationPropertyName#EMPTY` if there is no parent.

#### `toDashedForm`

```java
public static String toDashedForm(String name)
```

Return the specified Java Bean property name in dashed form.

### Example Usage
<pre>`String result1 = toDashedForm("userName");     // returns "user-name"
String result2 = toDashedForm("firstName");    // returns "first-name"
String result3 = toDashedForm("URL");          // returns "url"
String result4 = toDashedForm("myURL");        // returns "my-url"
String result5 = toDashedForm("user_name");    // returns "user-name"
`</pre>

#### `newConfigurationPropertiesBeanProperty`

```java
public static ConfigurationPropertiesBeanProperty newConfigurationPropertiesBeanProperty(Bindable<?> bindable)
```

Create a new `ConfigurationPropertiesBeanProperty` from the specified `Bindable`

## See Also

- `ConfigurationProperty`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
