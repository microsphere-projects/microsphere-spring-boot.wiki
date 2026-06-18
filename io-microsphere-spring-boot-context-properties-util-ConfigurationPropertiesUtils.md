# ConfigurationPropertiesUtils

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/util/ConfigurationPropertiesUtils.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/util/ConfigurationPropertiesUtils.java)

## Overview

The utilities class of `ConfigurationProperties`

### Declaration

```java
public abstract class ConfigurationPropertiesUtils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.21-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `findConfigurationProperties`

```java
@ConfigurationProperties(prefix = "app.config")
public class AppConfig {
    private String name;
    // getters and setters
}

Bindable<AppConfig> bindable = Bindable.of(AppConfig.class);
ConfigurationProperties props = ConfigurationPropertiesUtils.findConfigurationProperties(bindable);
// props will contain the annotation with prefix "app.config"
```

```java
public class ParentConfig {
    @ConfigurationProperties(prefix = "parent.child")
    private ChildConfig child;
    // getters and setters
}

Bindable<ChildConfig> bindable = Bindable.of(ChildConfig.class);
ConfigurationProperties props = ConfigurationPropertiesUtils.findConfigurationProperties(bindable);
// props will contain the annotation with prefix "parent.child"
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
import io.microsphere.spring.boot.context.properties.util.ConfigurationPropertiesUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `findConfigurationProperties` | The `Class` of `ConfigurationProperties` |

### Method Details

#### `findConfigurationProperties`

```java
public static ConfigurationProperties findConfigurationProperties(Bindable bindable)
```

The `Class` of `ConfigurationProperties`
/
public static final Class CONFIGURATION_PROPERTIES_CLASS = ConfigurationProperties.class;

/**
Find an annotation of `ConfigurationProperties` from the specified `Bindable`.

### Example Usage
<pre>{@code

*Since: 1.0.0*

## See Also

- `ConfigurationProperties`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
