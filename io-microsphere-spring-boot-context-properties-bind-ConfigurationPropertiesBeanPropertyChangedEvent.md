# ConfigurationPropertiesBeanPropertyChangedEvent

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.bind` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/ConfigurationPropertiesBeanPropertyChangedEvent.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/ConfigurationPropertiesBeanPropertyChangedEvent.java)

## Overview

Event raised when the property of bean annotated `ConfigurationProperties @ConfigurationProperties` was changed.

### Declaration

```java
public class ConfigurationPropertiesBeanPropertyChangedEvent<T> extends BeanPropertyChangedEvent
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.11-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getConfigurationProperty`

```java
ConfigurationProperty configProp = ...; // from BindContext
  ConfigurationPropertiesBeanPropertyChangedEvent<MyProps> event =
      new ConfigurationPropertiesBeanPropertyChangedEvent<>(
          myPropsBean, "name", "oldName", "newName", configProp);
```

```java
ConfigurationPropertiesBeanPropertyChangedEvent<?> event = ...;
  ConfigurationProperty property = event.getConfigurationProperty();
  System.out.println("Changed property source: " + property.getOrigin());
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
import io.microsphere.spring.boot.context.properties.bind.ConfigurationPropertiesBeanPropertyChangedEvent;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getConfigurationProperty` | Constructs a new event indicating that a configuration property bound to a |

### Method Details

#### `getConfigurationProperty`

```java
public ConfigurationProperty getConfigurationProperty()
```

Constructs a new event indicating that a configuration property bound to a
`ConfigurationProperties @ConfigurationProperties` bean has changed.

### Example Usage
<pre>`ConfigurationProperty configProp = ...; // from BindContext
  ConfigurationPropertiesBeanPropertyChangedEvent event =
      new ConfigurationPropertiesBeanPropertyChangedEvent<>(
          myPropsBean, "name", "oldName", "newName", configProp);
`</pre>

## See Also

- `ConfigurationProperties`
- `BeanPropertyChangedEvent`
- `EventPublishingConfigurationPropertiesBeanPropertyChangedListener`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
