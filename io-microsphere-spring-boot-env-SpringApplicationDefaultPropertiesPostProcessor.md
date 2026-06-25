# SpringApplicationDefaultPropertiesPostProcessor

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.env` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/SpringApplicationDefaultPropertiesPostProcessor.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/SpringApplicationDefaultPropertiesPostProcessor.java)

## Overview

`SpringApplication Spring Application` `DefaultPropertiesPostProcessor` to load the properties resources
being located in the `#DEFAULT_PROPERTIES_RESOURCES_PATTERN "classpath*:/META-INF/config/default/*.*"`

### Declaration

```java
public class SpringApplicationDefaultPropertiesPostProcessor implements DefaultPropertiesPostProcessor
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

#### `initializeResources`

```java
SpringApplicationDefaultPropertiesPostProcessor processor =
      new SpringApplicationDefaultPropertiesPostProcessor();
  Set<String> resources = new LinkedHashSet<>();
  processor.initializeResources(resources);
  // resources now contains "classpath*:/META-INF/config/default/*.*"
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
import io.microsphere.spring.boot.env.SpringApplicationDefaultPropertiesPostProcessor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `initializeResources` | The resource pattern to load the properties resources. |

### Method Details

#### `initializeResources`

```java
public void initializeResources(Set<String> defaultPropertiesResources)
```

The resource pattern to load the properties resources.
/
public static final String DEFAULT_PROPERTIES_RESOURCES_PATTERN = CLASSPATH_ALL_URL_PREFIX + "/META-INF/config/default/*.*";

/**
Initializes the default properties resources by adding the
`#DEFAULT_PROPERTIES_RESOURCES_PATTERN` wildcard pattern for loading all
property source resources from `/META-INF/config/default/`.

### Example Usage
<pre>`SpringApplicationDefaultPropertiesPostProcessor processor =
      new SpringApplicationDefaultPropertiesPostProcessor();
  Set resources = new LinkedHashSet<>();
  processor.initializeResources(resources);
  // resources now contains "classpath*:/META-INF/config/default/*.*"
`</pre>

## See Also

- `SpringApplication#setDefaultProperties(Properties)`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
