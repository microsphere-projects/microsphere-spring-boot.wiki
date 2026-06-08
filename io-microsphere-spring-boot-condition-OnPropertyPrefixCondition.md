# OnPropertyPrefixCondition

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/condition/OnPropertyPrefixCondition.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/condition/OnPropertyPrefixCondition.java)

## Overview

`Condition` that checks if the prefix of properties are found in environment.

### Declaration

```java
class OnPropertyPrefixCondition extends SpringBootCondition
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.20-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getMatchOutcome`

```java
// This condition is used with @ConditionalOnPropertyPrefix:
  @Configuration
  @ConditionalOnPropertyPrefix("my.custom.prefix")
  public class MyAutoConfiguration {
      // beans defined here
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
import io.microsphere.spring.boot.condition.OnPropertyPrefixCondition;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getMatchOutcome` | Evaluates whether properties with the specified prefix exist in the `ConfigurableEnvironment`. |

### Method Details

#### `getMatchOutcome`

```java
public ConditionOutcome getMatchOutcome(ConditionContext context, AnnotatedTypeMetadata metadata)
```

Evaluates whether properties with the specified prefix exist in the `ConfigurableEnvironment`.
Returns a match if at least one property name starts with any of the configured prefix values.

### Example Usage
<pre>{@code
  // This condition is used with @ConditionalOnPropertyPrefix:

## See Also

- `SpringBootCondition`
- `ConditionalOnPropertyPrefix`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
