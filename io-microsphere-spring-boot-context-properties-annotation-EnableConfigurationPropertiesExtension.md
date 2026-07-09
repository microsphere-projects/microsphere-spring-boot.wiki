# EnableConfigurationPropertiesExtension

**Type:** `Annotation` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/annotation/EnableConfigurationPropertiesExtension.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/annotation/EnableConfigurationPropertiesExtension.java)

## Overview

An extension annotation of `EnableConfigurationProperties @EnableConfigurationProperties` that provides
advanced configuration properties binding features.



This annotation enables:

    - Automatic advising of `BindListener` implementations during `Binder#bind(String, Class) binding`
    - Event publishing for configuration properties bean property changes (e.g., `ConfigurationPropertiesBeanPropertyChangedEvent`)
    - Flexible bean source configuration for discovering extension components


### Example Usage
<pre>{@code

### Declaration

```java
public @interface EnableConfigurationPropertiesExtension
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.31-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
@Configuration
@EnableConfigurationPropertiesExtension(
    adviseBindListener = true,
    publishEvents = true,
    sources = {BeanSource.BEAN_FACTORY, BeanSource.SPRING_FACTORIES}
)
public class MyConfiguration {

    @Bean
    public BindListener myBindListener() {
        return event -> {
            // Handle bind events
        };
    }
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
import io.microsphere.spring.boot.context.properties.annotation.EnableConfigurationPropertiesExtension;
```

## See Also

- `EnableConfigurationProperties`
- `OverrideAnnotationAttributes`
- `ListenableConfigurationPropertiesBindHandlerAdvisor`
- `BindListener`
- `ConfigurationPropertiesBindHandlerAdvisor`
- `BindHandler`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
