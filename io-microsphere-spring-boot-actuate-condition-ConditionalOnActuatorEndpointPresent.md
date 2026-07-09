# ConditionalOnActuatorEndpointPresent

**Type:** `Annotation` | **Module:** `microsphere-spring-boot-actuator` | **Package:** `io.microsphere.spring.boot.actuate.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-actuator/src/main/java/io/microsphere/spring/boot/actuate/condition/ConditionalOnActuatorEndpointPresent.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-actuator/src/main/java/io/microsphere/spring/boot/actuate/condition/ConditionalOnActuatorEndpointPresent.java)

## Overview

`Conditional @Conditional` that checks whether the Spring Boot Actuator
`org.springframework.boot.actuate.endpoint.annotation.Endpoint @Endpoint` API is present

### Declaration

```java
public @interface ConditionalOnActuatorEndpointPresent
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-boot-actuator</artifactId>
    <version>${microsphere-spring-boot.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-boot-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring-boot#getting-started) guide.

### Import

```java
import io.microsphere.spring.boot.actuate.condition.ConditionalOnActuatorEndpointPresent;
```

## See Also

- `Conditional`
- `org.springframework.boot.actuate.endpoint.annotation.Endpoint`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
