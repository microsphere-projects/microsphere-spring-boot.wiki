# BootstrapContext

**Type:** `Interface` | **Module:** `microsphere-spring-boot-compatible` | **Package:** `org.springframework.boot` | **Since:** `2.4.0`

> **Source:** [`microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/BootstrapContext.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/BootstrapContext.java)

## Overview

A simple bootstrap context that is available during startup and `Environment`
post-processing up to the point that the `ApplicationContext` is prepared.



Provides lazy access to singletons that may be expensive to create, or need to be
shared before the `ApplicationContext` is available.

### Declaration

```java
public interface BootstrapContext
```

**Author:** Phillip Webb

## Version Information

- **Introduced in:** `2.4.0`
- **Current Project Version:** `0.2.20-SNAPSHOT`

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
import org.springframework.boot.BootstrapContext;
```

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
