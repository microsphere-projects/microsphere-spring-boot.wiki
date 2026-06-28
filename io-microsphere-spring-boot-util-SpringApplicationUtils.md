# SpringApplicationUtils

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/util/SpringApplicationUtils.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/util/SpringApplicationUtils.java)

## Overview

`SpringApplication` Utilities class

### Declaration

```java
public abstract class SpringApplicationUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.26-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getResourceLoader`

```java
SpringApplication app = new SpringApplication(MyApplication.class);
  ResourceLoader resourceLoader = SpringApplicationUtils.getResourceLoader(app);
  Resource resource = resourceLoader.getResource("classpath:application.properties");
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
import io.microsphere.spring.boot.util.SpringApplicationUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `addDefaultPropertiesResource` | Add "defaultProperties" resource path |
| `addDefaultPropertiesResources` | Add one or more "defaultProperties" resource paths |
| `getDefaultPropertiesResources` |  |
| `getResourceLoader` | Get the `ResourceLoader` from the given `SpringApplication`. |
| `getLoggingLevel` | Get logging level with upper case from the Spring `PropertySources` |
| `getLoggingLevel` | Get logging level(Upper case) from the Spring `PropertySources` |
| `log` | Log `SpringApplication` |
| `log` | Log `SpringApplication` |

### Method Details

#### `getResourceLoader`

```java
public static ResourceLoader getResourceLoader(SpringApplication springApplication)
```

Get the `ResourceLoader` from the given `SpringApplication`.
If the `SpringApplication` does not have a `ResourceLoader`, a `DefaultResourceLoader`
will be created using the application's `ClassLoader`.

### Example Usage
<pre>`SpringApplication app = new SpringApplication(MyApplication.class);
  ResourceLoader resourceLoader = SpringApplicationUtils.getResourceLoader(app);
  Resource resource = resourceLoader.getResource("classpath:application.properties");
`</pre>

#### `getLoggingLevel`

```java
public static String getLoggingLevel(@Nullable ConfigurableApplicationContext context)
```

Get logging level with upper case from the Spring `PropertySources`

#### `getLoggingLevel`

```java
public static String getLoggingLevel(@Nullable PropertyResolver propertyResolver)
```

Get logging level(Upper case) from the Spring `PropertySources`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
