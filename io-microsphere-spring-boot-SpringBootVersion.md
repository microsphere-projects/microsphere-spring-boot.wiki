# SpringBootVersion

**Type:** `Enum` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/SpringBootVersion.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/SpringBootVersion.java)

## Overview

The enumeration for the released Spring Boot versions since 3.0

### Declaration

```java
public enum SpringBootVersion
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
import io.microsphere.spring.boot.SpringBootVersion;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getVersion` |  |
| `getMajor` |  |
| `getMinor` |  |
| `getPatch` |  |
| `gt` |  |
| `isGreaterThan` |  |
| `ge` |  |
| `isGreaterOrEqual` |  |
| `lt` |  |
| `isLessThan` |  |
| `le` |  |
| `isLessOrEqual` |  |
| `eq` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
