# ServerProperties

**Type:** `Class` | **Module:** `microsphere-spring-boot-compatible` | **Package:** `org.springframework.boot.autoconfigure.web` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/autoconfigure/web/ServerProperties.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/autoconfigure/web/ServerProperties.java)

## Overview

`ConfigurationProperties @ConfigurationProperties` for a web server (e.g. port
and path settings).

### Declaration

```java
public class ServerProperties
```

**Author:** Dave Syer

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.28-SNAPSHOT`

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
import org.springframework.boot.autoconfigure.web.ServerProperties;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getPort` |  |
| `setPort` |  |
| `getAddress` |  |
| `setAddress` |  |
| `getServerHeader` |  |
| `setServerHeader` |  |
| `getMaxHttpRequestHeaderSize` |  |
| `setMaxHttpRequestHeaderSize` |  |
| `getServlet` |  |
| `getReactive` |  |
| `getTomcat` |  |
| `getContextPath` |  |
| `setContextPath` |  |
| `getApplicationDisplayName` |  |
| `setApplicationDisplayName` |  |
| `isRegisterDefaultServlet` |  |
| `setRegisterDefaultServlet` |  |
| `getSession` |  |
| `getTimeout` |  |
| `setTimeout` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
