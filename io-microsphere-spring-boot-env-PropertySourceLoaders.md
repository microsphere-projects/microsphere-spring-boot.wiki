# PropertySourceLoaders

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.env` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/PropertySourceLoaders.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/PropertySourceLoaders.java)

## Overview

The composite class of `PropertySourceLoader` with utilities features



This class loads property sources from various file formats by delegating to individual
`PropertySourceLoader` implementations. It supports all file extensions that are
supported by the loaded factories.

### Example Usage
<pre>`// Create a new PropertySourceLoaders instance
PropertySourceLoaders loaders = new PropertySourceLoaders();

// Get supported file extensions
String[] extensions = loaders.getFileExtensions();

// Load property sources from a resource
Resource resource = new ClassPathResource("application.properties");
List> propertySources = loaders.load("myProperties", resource);

// Reload a property source with origin tracking
PropertySource trackedSource = loaders.reloadAsOriginTracked(propertySources.get(0));
`</pre>

### Declaration

```java
public class PropertySourceLoaders implements PropertySourceLoader
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.12-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Create a new PropertySourceLoaders instance
PropertySourceLoaders loaders = new PropertySourceLoaders();

// Get supported file extensions
String[] extensions = loaders.getFileExtensions();

// Load property sources from a resource
Resource resource = new ClassPathResource("application.properties");
List<PropertySource<?>> propertySources = loaders.load("myProperties", resource);

// Reload a property source with origin tracking
PropertySource<?> trackedSource = loaders.reloadAsOriginTracked(propertySources.get(0));
```

### Method Examples

#### `getFileExtensions`

```java
PropertySourceLoaders loaders = new PropertySourceLoaders();
  String[] extensions = loaders.getFileExtensions();
```

```java
ClassLoader classLoader = Thread.currentThread().getContextClassLoader();
  PropertySourceLoaders loaders = new PropertySourceLoaders(classLoader);
```

```java
ResourceLoader resourceLoader = new DefaultResourceLoader();
  PropertySourceLoaders loaders = new PropertySourceLoaders(resourceLoader);
```

```java
PropertySourceLoaders loaders = new PropertySourceLoaders();
  String[] extensions = loaders.getFileExtensions();
  // e.g. ["properties", "xml", "yml", "yaml"]
```

#### `load`

```java
PropertySourceLoaders loaders = new PropertySourceLoaders();
  Resource resource = new ClassPathResource("application.properties");
  List<PropertySource<?>> sources = loaders.load("app", resource);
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
import io.microsphere.spring.boot.env.PropertySourceLoaders;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getFileExtensions` | Constructs a new `PropertySourceLoaders` using the default class loader. |
| `load` | Loads property sources from the given resource by delegating to each registered |
| `reloadAsOriginTracked` | Reload the `PropertySource` as an instance of `PropertySource` with `OriginLookup` |
| `loadAsOriginTracked` | Load the `PropertySource` as an instance of `PropertySource` with `OriginLookup` |

### Method Details

#### `getFileExtensions`

```java
public String[] getFileExtensions()
```

Constructs a new `PropertySourceLoaders` using the default class loader.

### Example Usage
<pre>`PropertySourceLoaders loaders = new PropertySourceLoaders();
  String[] extensions = loaders.getFileExtensions();
`</pre>
/
public PropertySourceLoaders() {
this(getDefaultClassLoader());
}

/**
Constructs a new `PropertySourceLoaders` using the given class loader.

### Example Usage
<pre>`ClassLoader classLoader = Thread.currentThread().getContextClassLoader();
  PropertySourceLoaders loaders = new PropertySourceLoaders(classLoader);
`</pre>

#### `load`

```java
public List<PropertySource<?>> load(String name, Resource resource)
```

Loads property sources from the given resource by delegating to each registered
`PropertySourceLoader` that supports the resource's file extension.
This override aggregates results from all matching loaders.

### Example Usage
<pre>`PropertySourceLoaders loaders = new PropertySourceLoaders();
  Resource resource = new ClassPathResource("application.properties");
  List> sources = loaders.load("app", resource);
`</pre>

#### `reloadAsOriginTracked`

```java
public PropertySource<?> reloadAsOriginTracked(PropertySource<?> propertySource)
```

Reload the `PropertySource` as an instance of `PropertySource` with `OriginLookup`

#### `loadAsOriginTracked`

```java
public PropertySource<?> loadAsOriginTracked(String name, String location)
```

Load the `PropertySource` as an instance of `PropertySource` with `OriginLookup`

## See Also

- `PropertySourceLoader`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
