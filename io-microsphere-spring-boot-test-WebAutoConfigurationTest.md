# WebAutoConfigurationTest

**Type:** `Class` | **Module:** `microsphere-spring-boot-test` | **Package:** `io.microsphere.spring.boot.test` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-test/src/main/java/io/microsphere/spring/boot/test/WebAutoConfigurationTest.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-test/src/main/java/io/microsphere/spring/boot/test/WebAutoConfigurationTest.java)

## Overview

Abstract class for auto-configuration class tests

### Declaration

```java
public abstract class WebAutoConfigurationTest<A> extends AbstractAutoConfigurationTest<A>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.30-SNAPSHOT`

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
    <artifactId>microsphere-spring-boot-test</artifactId>
    <version>${microsphere-spring-boot.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-boot-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring-boot#getting-started) guide.

### Import

```java
import io.microsphere.spring.boot.test.WebAutoConfigurationTest;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `assertAutoConfiguredClass` |  |
| `assertDisabledProperty` |  |
| `assertFilteredClass` |  |

## See Also

- `ApplicationContextRunner`
- `SpringBootTest`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
