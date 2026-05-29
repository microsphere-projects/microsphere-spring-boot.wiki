# BootstrapContextClosedEvent

**Type:** `Class` | **Module:** `microsphere-spring-boot-compatible` | **Package:** `org.springframework.boot` | **Since:** `2.4.0`

> **Source:** [`microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/BootstrapContextClosedEvent.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-compatible/src/main/java/org/springframework/boot/BootstrapContextClosedEvent.java)

## Overview

`ApplicationEvent` published by a `BootstrapContext` when it's closed.

### Declaration

```java
public class BootstrapContextClosedEvent extends ApplicationEvent
```

**Author:** Phillip Webb

## Version Information

- **Introduced in:** `2.4.0`
- **Current Project Version:** `0.2.15-SNAPSHOT`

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
import org.springframework.boot.BootstrapContextClosedEvent;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getBootstrapContext` | Return the `BootstrapContext` that was closed. |
| `getApplicationContext` | Return the prepared application context. |

### Method Details

#### `getBootstrapContext`

```java
public BootstrapContext getBootstrapContext()
```

Return the `BootstrapContext` that was closed.

## See Also

- `BootstrapRegistry#addCloseListener(org.springframework.context.ApplicationListener)`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
