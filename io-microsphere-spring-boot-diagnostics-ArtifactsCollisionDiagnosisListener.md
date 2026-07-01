# ArtifactsCollisionDiagnosisListener

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.diagnostics` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/diagnostics/ArtifactsCollisionDiagnosisListener.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/diagnostics/ArtifactsCollisionDiagnosisListener.java)

## Overview

`ApplicationListener` to detect and diagnose artifacts collision in the application classpath.



This listener will be triggered when `ApplicationContextInitializedEvent` is published,
and it will scan all artifacts in the classpath to detect if there are any duplicate artifacts
(same group ID and artifact ID) existing.

### Example Usage



To enable this diagnosis, set the property:
<pre>
microsphere.spring.boot.artifacts-collision.enabled=true
</pre>



Example configuration in application.properties:
<pre>
microsphere.spring.boot.artifacts-collision.enabled=true
</pre>



Example configuration in application.yml:
<pre>
microsphere:
  spring:
    boot:
      artifacts-collision:
        enabled: true
</pre>

### Declaration

```java
public class ArtifactsCollisionDiagnosisListener implements ApplicationListener<ApplicationContextInitializedEvent>
```

**Author:** Mercy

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

## Examples

### Example 1

```java
microsphere.spring.boot.artifacts-collision.enabled=true
```

### Example 2

```java
microsphere.spring.boot.artifacts-collision.enabled=true
```

### Example 3

```java
microsphere:
  spring:
    boot:
      artifacts-collision:
        enabled: true
```

### Method Examples

#### `onApplicationEvent`

```java
// This method is called automatically by Spring Boot when the context is initialized.
  // Enable diagnosis in application.properties:
  // microsphere.spring.boot.artifacts-collision.enabled=true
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
import io.microsphere.spring.boot.diagnostics.ArtifactsCollisionDiagnosisListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onApplicationEvent` | Whether to enable the Artifacts Collision diagnosis : "microsphere.spring.boot.artifacts-collision.enabled" |

### Method Details

#### `onApplicationEvent`

```java
public void onApplicationEvent(ApplicationContextInitializedEvent event)
```

Whether to enable the Artifacts Collision diagnosis : "microsphere.spring.boot.artifacts-collision.enabled"
/

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
