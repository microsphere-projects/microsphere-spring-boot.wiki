# ArtifactsCollisionException

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.diagnostics` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/diagnostics/ArtifactsCollisionException.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/diagnostics/ArtifactsCollisionException.java)

## Overview

Artifacts Collision `RuntimeException`

### Declaration

```java
public class ArtifactsCollisionException extends RuntimeException
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.26-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getArtifacts`

```java
Set<String> artifacts = Set.of("com.example:lib-a", "com.example:lib-b");
  throw new ArtifactsCollisionException("Duplicate artifacts found", artifacts);
```

```java
try {
      // application startup
  } catch (ArtifactsCollisionException e) {
      Set<String> collisions = e.getArtifacts();
      collisions.forEach(System.err::println);
  }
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
import io.microsphere.spring.boot.diagnostics.ArtifactsCollisionException;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getArtifacts` | Construct a new `ArtifactsCollisionException` with the given message and set of colliding artifacts. |

### Method Details

#### `getArtifacts`

```java
public Set<String> getArtifacts()
```

Construct a new `ArtifactsCollisionException` with the given message and set of colliding artifacts.

### Example Usage
<pre>`Set artifacts = Set.of("com.example:lib-a", "com.example:lib-b");
  throw new ArtifactsCollisionException("Duplicate artifacts found", artifacts);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
