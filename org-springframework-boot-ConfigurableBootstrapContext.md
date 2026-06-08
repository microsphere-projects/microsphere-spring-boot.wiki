# ConfigurableBootstrapContext

**Type:** `Interface` | **Module:** `microsphere-spring-boot-compatible` | **Package:** `org.springframework.boot` | **Since:** `2.4.0`

> **Source:** [`microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/ConfigurableBootstrapContext.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/ConfigurableBootstrapContext.java)

## Overview

A `BootstrapContext` that also provides configuration methods through the
`BootstrapRegistry` interface.

### Declaration

```java
public interface ConfigurableBootstrapContext extends BootstrapRegistry, BootstrapContext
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
import org.springframework.boot.ConfigurableBootstrapContext;
```

## See Also

- `BootstrapRegistry`
- `BootstrapContext`
- `DefaultBootstrapContext`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
