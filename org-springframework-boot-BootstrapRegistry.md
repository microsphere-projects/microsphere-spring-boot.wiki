# BootstrapRegistry

**Type:** `Interface` | **Module:** `microsphere-spring-boot-compatible` | **Package:** `org.springframework.boot` | **Since:** `2.4.0`

> **Source:** [`microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/BootstrapRegistry.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/BootstrapRegistry.java)

## Overview

A simple object registry that is available during startup and `Environment`
post-processing up to the point that the `ApplicationContext` is prepared.



Can be used to register instances that may be expensive to create, or need to be shared
before the `ApplicationContext` is available.



The registry uses `Class` as a key, meaning that only a single instance of a
given type can be stored.



The `#addCloseListener(ApplicationListener)` method can be used to add a listener
that can perform actions when `BootstrapContext` has been closed and the
`ApplicationContext` is fully prepared. For example, an instance may choose to
register itself as a regular Spring bean so that it is available for the application to
use.

### Declaration

```java
public interface BootstrapRegistry
```

**Author:** Phillip Webb

## Version Information

- **Introduced in:** `2.4.0`
- **Current Project Version:** `0.2.16-SNAPSHOT`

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
import org.springframework.boot.BootstrapRegistry;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `get` |  |
| `getScope` |  |

## See Also

- `BootstrapContext`
- `ConfigurableBootstrapContext`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
