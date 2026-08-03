# DefaultPropertiesPostProcessor

**Type:** `Interface` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.env` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/DefaultPropertiesPostProcessor.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/DefaultPropertiesPostProcessor.java)

## Overview

`SpringApplication#setDefaultProperties(Properties) "defaultProperties"` Post Processor.

### Example Usage


Example usage in a custom `DefaultPropertiesPostProcessor`:

<pre>{@code
public class CustomDefaultPropertiesPostProcessor implements DefaultPropertiesPostProcessor {

### Declaration

```java
public interface DefaultPropertiesPostProcessor extends Ordered
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.33-SNAPSHOT`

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
public class CustomDefaultPropertiesPostProcessor implements DefaultPropertiesPostProcessor {

    @Override
    public void initializeResources(Set<String> defaultPropertiesResources) {
        defaultPropertiesResources.add("classpath*:META-INF/custom-default.properties");
    }

    @Override
    public void postProcess(Map<String> defaultProperties) {
        // Add or modify default properties
        defaultProperties.put("custom.property", "defaultValue");
    }
}
```

### Example 2

```java
io.microsphere.spring.boot.env.DefaultPropertiesPostProcessor=\
com.example.CustomDefaultPropertiesPostProcessor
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
import io.microsphere.spring.boot.env.DefaultPropertiesPostProcessor;
```

## See Also

- `DefaultPropertiesApplicationListener`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
