# ConfigurationMetadataReader

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/metadata/ConfigurationMetadataReader.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/metadata/ConfigurationMetadataReader.java)

## Overview

`ConfigurationMetadata` Reader
### Example Usage
<pre>`ConfigurationMetadataReader reader = new ConfigurationMetadataReader();
reader.setResourceLoader(resourceLoader); // Optional, will use default if not set
ConfigurationMetadata metadata = reader.read();
`</pre>

### Declaration

```java
public class ConfigurationMetadataReader implements ResourceLoaderAware
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.33-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
ConfigurationMetadataReader reader = new ConfigurationMetadataReader();
reader.setResourceLoader(resourceLoader); // Optional, will use default if not set
ConfigurationMetadata metadata = reader.read();
```

### Method Examples

#### `read`

```java
ConfigurationMetadataReader reader = new ConfigurationMetadataReader();
  ConfigurationMetadata metadata = reader.read();
  metadata.getItems().forEach(item ->
      System.out.println(item.getName() + " = " + item.getDefaultValue()));
```

#### `setResourceLoader`

```java
ConfigurationMetadataReader reader = new ConfigurationMetadataReader();
  reader.setResourceLoader(applicationContext);
```

#### `getResourcePatternResolver`

```java
ConfigurationMetadataReader reader = new ConfigurationMetadataReader();
  ResourcePatternResolver resolver = reader.getResourcePatternResolver();
  Resource[] resources = resolver.getResources("classpath*:/META-INF/*.json");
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
import io.microsphere.spring.boot.context.properties.metadata.ConfigurationMetadataReader;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `read` | Reads and merges all Spring Boot configuration metadata from classpath resources, |
| `setResourceLoader` | Sets the `ResourceLoader` used to resolve configuration metadata resources. |
| `getResourcePatternResolver` | Returns the `ResourcePatternResolver` used to locate configuration metadata resources. |

### Method Details

#### `read`

```java
public ConfigurationMetadata read()
```

Reads and merges all Spring Boot configuration metadata from classpath resources,
including both standard and additional metadata files.

### Example Usage
<pre>`ConfigurationMetadataReader reader = new ConfigurationMetadataReader();
  ConfigurationMetadata metadata = reader.read();
  metadata.getItems().forEach(item ->
      System.out.println(item.getName() + " = " + item.getDefaultValue()));
`</pre>

#### `setResourceLoader`

```java
public void setResourceLoader(ResourceLoader resourceLoader)
```

Sets the `ResourceLoader` used to resolve configuration metadata resources.
If the provided loader is a `ResourcePatternResolver`, it is used directly;
otherwise it is wrapped in a `PathMatchingResourcePatternResolver`.

### Example Usage
<pre>`ConfigurationMetadataReader reader = new ConfigurationMetadataReader();
  reader.setResourceLoader(applicationContext);
`</pre>

#### `getResourcePatternResolver`

```java
public ResourcePatternResolver getResourcePatternResolver()
```

Returns the `ResourcePatternResolver` used to locate configuration metadata resources.
If none has been set via `#setResourceLoader(ResourceLoader)`, a default
`PathMatchingResourcePatternResolver` is created and returned.

### Example Usage
<pre>`ConfigurationMetadataReader reader = new ConfigurationMetadataReader();
  ResourcePatternResolver resolver = reader.getResourcePatternResolver();
  Resource[] resources = resolver.getResources("classpath*:/META-INF/*.json");
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
