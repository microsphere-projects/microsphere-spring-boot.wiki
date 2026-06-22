# MultipartConfigFactory

**Type:** `Class` | **Module:** `microsphere-spring-boot-compatible` | **Package:** `org.springframework.boot.web.servlet` | **Since:** `1.4.0`

> **Source:** [`microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/web/servlet/MultipartConfigFactory.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/web/servlet/MultipartConfigFactory.java)

## Overview

Factory that can be used to create a `MultipartConfigElement`.

### Declaration

```java
public class MultipartConfigFactory
```

**Author:** Phillip Webb

## Version Information

- **Introduced in:** `1.4.0`
- **Current Project Version:** `0.2.23-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-boot-compatible</artifactId>
    <version>${microsphere-spring-boot.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-boot-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring-boot#getting-started) guide.

### Import

```java
import org.springframework.boot.web.servlet.MultipartConfigFactory;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setLocation` | Sets the directory location where files will be stored. |
| `setMaxFileSize` | Sets the maximum `DataSize size` allowed for uploaded files. |
| `setMaxRequestSize` | Sets the maximum `DataSize` allowed for multipart/form-data requests. |
| `setFileSizeThreshold` | Sets the `DataSize size` threshold after which files will be written to disk. |
| `createMultipartConfig` | Create a new `MultipartConfigElement` instance. |

### Method Details

#### `setLocation`

```java
public void setLocation(String location)
```

Sets the directory location where files will be stored.

#### `setMaxFileSize`

```java
public void setMaxFileSize(DataSize maxFileSize)
```

Sets the maximum `DataSize size` allowed for uploaded files.

#### `setMaxRequestSize`

```java
public void setMaxRequestSize(DataSize maxRequestSize)
```

Sets the maximum `DataSize` allowed for multipart/form-data requests.

#### `setFileSizeThreshold`

```java
public void setFileSizeThreshold(DataSize fileSizeThreshold)
```

Sets the `DataSize size` threshold after which files will be written to disk.

#### `createMultipartConfig`

```java
public MultipartConfigElement createMultipartConfig()
```

Create a new `MultipartConfigElement` instance.

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
