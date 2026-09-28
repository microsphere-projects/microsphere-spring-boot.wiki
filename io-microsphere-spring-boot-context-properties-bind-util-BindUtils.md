# BindUtils

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.bind.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/util/BindUtils.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/util/BindUtils.java)

## Overview

The utilities class for binding

### Declaration

```java
public abstract class BindUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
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

#### `isConfigurationPropertiesBean`

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {}
boolean result = isConfigurationPropertiesBean(
    Bindable.of(AppProperties.class).withAnnotation(ConfigurationProperties.class),
    mockBindContextWithDepth(0)
);
```

```java
boolean result2 = isConfigurationPropertiesBean(
    Bindable.of(String.class),
    mockBindContextWithDepth(0)
);
```

```java
boolean result3 = isConfigurationPropertiesBean(
    Bindable.of(AppProperties.class).withAnnotation(ConfigurationProperties.class),
    mockBindContextWithDepth(1)
);
```

#### `isConfigurationPropertiesBean`

```java
boolean result = isConfigurationPropertiesBean(mockBindContextWithDepth(0));
```

```java
boolean result = isConfigurationPropertiesBean(mockBindContextWithDepth(1));
```

```java
boolean result = isConfigurationPropertiesBean(null);
```

#### `isBoundProperty`

```java
boolean result = isBoundProperty(mockBindContextWithDepth(1));
```

```java
boolean result = isBoundProperty(mockBindContextWithDepth(0));
```

```java
boolean result = isBoundProperty(null);
```

#### `bind`

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private String name;
    // getters and setters
}

AppProperties properties = BindUtils.bind(environment, "app", AppProperties.class);
```

```java
AppProperties properties = BindUtils.bind(environment, "app", AppProperties.class,
    (bindable, context, value) -> {
        // Handle bind event
    });
```

#### `bind`

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private String name;
    // getters and setters
}

Map<String, Object> properties = new HashMap<>();
properties.put("app.name", "MyApp");
AppProperties appProps = BindUtils.bind(properties, "app", AppProperties.class);
```

```java
Map<String, Object> properties = new HashMap<>();
properties.put("app.name", "MyApp");
AppProperties appProps = BindUtils.bind(properties, "app", AppProperties.class,
    (bindable, context, value) -> {
        // Handle bind event
    });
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
import io.microsphere.spring.boot.context.properties.bind.util.BindUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isConfigurationPropertiesBean` | Checks if the given `Bindable` target and `BindContext` represent a bean |
| `isConfigurationPropertiesBean` | Checks if the given `BindContext` represents a bean annotated with `ConfigurationProperties` |
| `isBoundProperty` | Checks if the given `BindContext` represents a bound property at a nested level. |
| `bind` | Bind configuration properties to a target type using the provided environment and property name prefix. |
| `bind` | Bind configuration properties to a target type using the provided properties map and property name prefix. |
| `getBindConstructor` | Return the bind constructor to use for the given bean type, or `null` if |
| `getBindConstructor` |  |
| `getBindConstructor` | Return the bind constructor to use for the given bindable, or `null` if |

### Method Details

#### `isConfigurationPropertiesBean`

```java
public static boolean isConfigurationPropertiesBean(Bindable<?> target, BindContext context)
```

Checks if the given `Bindable` target and `BindContext` represent a bean
annotated with `ConfigurationProperties` at the root binding level.

### Example Usage
#### Example 1: Should return true
<pre>{@code

#### `isConfigurationPropertiesBean`

```java
public static boolean isConfigurationPropertiesBean(BindContext context)
```

Checks if the given `BindContext` represents a bean annotated with `ConfigurationProperties`
at the root binding level (depth = 0).

### Example Usage
#### Example 1: Should return true
<pre>`boolean result = isConfigurationPropertiesBean(mockBindContextWithDepth(0));
`</pre>

#### Example 2: Should return false (not at root level)
<pre>`boolean result = isConfigurationPropertiesBean(mockBindContextWithDepth(1));
`</pre>

#### Example 3: Should return false (null context)
<pre>`boolean result = isConfigurationPropertiesBean(null);
`</pre>

#### `isBoundProperty`

```java
public static boolean isBoundProperty(BindContext context)
```

Checks if the given `BindContext` represents a bound property at a nested level.

### Example Usage
#### Example 1: Should return true
<pre>`boolean result = isBoundProperty(mockBindContextWithDepth(1));
`</pre>

#### Example 2: Should return false (at root level)
<pre>`boolean result = isBoundProperty(mockBindContextWithDepth(0));
`</pre>

#### Example 3: Should return false (null context)
<pre>`boolean result = isBoundProperty(null);
`</pre>

#### `bind`

```java
public static <T> T bind(Environment environment, String propertyNamePrefix, Class<T> targetType, BindListener... bindListeners)
```

Bind configuration properties to a target type using the provided environment and property name prefix.

### Example Usage
#### Example 1: Basic usage with Environment
<pre>{@code

#### `bind`

```java
public static <T> T bind(Map<?, ?> properties, String propertyNamePrefix, Class<T> targetType, BindListener... bindListeners)
```

Bind configuration properties to a target type using the provided properties map and property name prefix.

### Example Usage
#### Example 1: Basic usage with Map
<pre>{@code

#### `getBindConstructor`

```java
public static Constructor<?> getBindConstructor(ResolvableType beanType)
```

Return the bind constructor to use for the given bean type, or `null` if
constructor binding is not supported.

#### `getBindConstructor`

```java
public static Constructor<?> getBindConstructor(Bindable<?> bindable, boolean isNestedConstructorBinding)
```

Return the bind constructor to use for the given bindable, or `null` if
constructor binding is not supported.

## See Also

- `Binder`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
