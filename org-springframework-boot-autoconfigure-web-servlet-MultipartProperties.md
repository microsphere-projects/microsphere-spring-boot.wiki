# MultipartProperties

**Type:** `Class` | **Module:** `microsphere-spring-boot-compatible` | **Package:** `org.springframework.boot.autoconfigure.web.servlet` | **Since:** `2.0.0`

> **Source:** [`microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/autoconfigure/web/servlet/MultipartProperties.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/autoconfigure/web/servlet/MultipartProperties.java)

## Overview

Properties to be used in configuring a `MultipartConfigElement`.

- `#getLocation() location` specifies the directory where uploaded files will
be stored. When not specified, a temporary directory will be used.
- `#getMaxFileSize() max-file-size` specifies the maximum size permitted for
uploaded files. The default is 1MB
- `#getMaxRequestSize() max-request-size` specifies the maximum size allowed
for {@literal multipart/form-data} requests. The default is 10MB.
- `#getFileSizeThreshold() file-size-threshold` specifies the size threshold
after which files will be written to disk. The default is 0.




These properties are ultimately passed to `MultipartConfigFactory` which means
you may specify numeric values using {@literal long} values or using more readable
`DataSize` variants.

### Declaration

```java
public class MultipartProperties
```

**Author:** Josh Long

## Version Information

- **Introduced in:** `2.0.0`
- **Current Project Version:** `0.2.13-SNAPSHOT`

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
import org.springframework.boot.autoconfigure.web.servlet.MultipartProperties;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isEnabled` |  |
| `setEnabled` |  |
| `getLocation` |  |
| `setLocation` |  |
| `getMaxFileSize` |  |
| `setMaxFileSize` |  |
| `getMaxRequestSize` |  |
| `setMaxRequestSize` |  |
| `getFileSizeThreshold` |  |
| `setFileSizeThreshold` |  |
| `isResolveLazily` |  |
| `setResolveLazily` |  |
| `isStrictServletCompliance` |  |
| `setStrictServletCompliance` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
