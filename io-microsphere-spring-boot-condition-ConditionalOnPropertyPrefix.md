# ConditionalOnPropertyPrefix

**Type:** `Annotation` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/condition/ConditionalOnPropertyPrefix.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/condition/ConditionalOnPropertyPrefix.java)

## Overview

`Conditional` that checks if the prefix of properties are found in environment..

### Example Usage
#### Single prefix
<pre>{@code

### Declaration

```java
public @interface ConditionalOnPropertyPrefix
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.32-SNAPSHOT`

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
@ConditionalOnPropertyPrefix("myapp.config")
public class MyConfig {
    // This bean will only be loaded if any property with prefix "myapp.config." exists
}
```

### Example 2

```java
@ConditionalOnPropertyPrefix( {"feature.alpha", "feature.beta"} )
public class FeatureConfig {
    // Loaded if any property with prefix "feature.alpha." or "feature.beta." exists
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
import io.microsphere.spring.boot.condition.ConditionalOnPropertyPrefix;
```

## See Also

- `OnPropertyPrefixCondition`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
