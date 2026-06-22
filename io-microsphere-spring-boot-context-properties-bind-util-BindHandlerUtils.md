# BindHandlerUtils

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.bind.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/util/BindHandlerUtils.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/util/BindHandlerUtils.java)

## Overview

The utilities class of `BindHandler`

### Declaration

```java
public abstract class BindHandlerUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.23-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `createBindHandler`

```java
// Create a handler that ignores both unknown and invalid fields
BindHandler handler = BindHandlerUtils.createBindHandler(true, true);

// Create a handler that does not ignore any fields
BindHandler handler = BindHandlerUtils.createBindHandler(false, false);

// Create a handler that ignores only invalid fields
BindHandler handler = BindHandlerUtils.createBindHandler(true, false);

// Create a handler that ignores only unknown fields
BindHandler handler = BindHandlerUtils.createBindHandler(false, true);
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
import io.microsphere.spring.boot.context.properties.bind.util.BindHandlerUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createBindHandler` | Create a `BindHandler` instance based on the given flags. |

### Method Details

#### `createBindHandler`

```java
public static BindHandler createBindHandler(boolean ignoreUnknownFields, boolean ignoreInvalidFields)
```

Create a `BindHandler` instance based on the given flags.
### Example Usage
<pre>`// Create a handler that ignores both unknown and invalid fields
BindHandler handler = BindHandlerUtils.createBindHandler(true, true);

// Create a handler that does not ignore any fields
BindHandler handler = BindHandlerUtils.createBindHandler(false, false);

// Create a handler that ignores only invalid fields
BindHandler handler = BindHandlerUtils.createBindHandler(true, false);

// Create a handler that ignores only unknown fields
BindHandler handler = BindHandlerUtils.createBindHandler(false, true);
`</pre>

## See Also

- `BindHandler`
- `IgnoreErrorsBindHandler`
- `NoUnboundElementsBindHandler`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
