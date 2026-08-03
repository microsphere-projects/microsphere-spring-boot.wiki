# JacksonProperties

**Type:** `Class` | **Module:** `microsphere-spring-boot-compatible` | **Package:** `org.springframework.boot.autoconfigure.jackson` | **Since:** `1.2.0`

> **Source:** [`microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/autoconfigure/jackson/JacksonProperties.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/autoconfigure/jackson/JacksonProperties.java)

## Overview

Configuration properties to configure Jackson.

### Declaration

```java
public class JacksonProperties
```

**Author:** Andy Wilkinson

## Version Information

- **Introduced in:** `1.2.0`
- **Current Project Version:** `0.2.33-SNAPSHOT`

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
import org.springframework.boot.autoconfigure.jackson.JacksonProperties;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getDateFormat` |  |
| `setDateFormat` |  |
| `getPropertyNamingStrategy` |  |
| `setPropertyNamingStrategy` |  |
| `getDefaultLeniency` |  |
| `setDefaultLeniency` |  |
| `getConstructorDetector` |  |
| `setConstructorDetector` |  |
| `getTimeZone` |  |
| `setTimeZone` |  |
| `getLocale` |  |
| `setLocale` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
