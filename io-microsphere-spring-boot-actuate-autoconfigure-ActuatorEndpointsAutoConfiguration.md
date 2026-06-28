# ActuatorEndpointsAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-boot-actuator` | **Package:** `io.microsphere.spring.boot.actuate.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-actuator/src/main/java/io/microsphere/spring/boot/actuate/autoconfigure/ActuatorEndpointsAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-actuator/src/main/java/io/microsphere/spring/boot/actuate/autoconfigure/ActuatorEndpointsAutoConfiguration.java)

## Overview

Actuator `Endpoint @Endpoint` Auto-Configuration class

### Declaration

```java
public class ActuatorEndpointsAutoConfiguration implements BeanClassLoaderAware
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

#### `artifactsEndpoint`

```java
// Auto-configured as a Spring bean; access via actuator endpoint "/actuator/artifacts".
```

#### `webEndpoints`

```java
// Auto-configured as a Spring bean; access via actuator endpoint "/actuator/webEndpoints".
```

#### `configurationMetadataReader`

```java
// Automatically imported by ActuatorEndpointsAutoConfiguration when
  // spring-boot-configuration-processor is on the classpath.
```

```java
// Auto-configured; typically injected into ConfigurationMetadataRepository.
  ConfigurationMetadataReader reader = configurationMetadataReader();
```

#### `configurationMetadataRepository`

```java
// Auto-configured; provides metadata for configuration endpoints.
  ConfigurationMetadataRepository repo = configurationMetadataRepository(reader);
```

#### `configurationMetadataEndpoint`

```java
// Auto-configured; access via actuator endpoint "/actuator/configMetadata".
```

#### `configurationPropertiesEndpoint`

```java
// Auto-configured; access via actuator endpoint "/actuator/configProperties".
```

#### `setBeanClassLoader`

```java
// Called automatically by the Spring container.
  config.setBeanClassLoader(Thread.currentThread().getContextClassLoader());
```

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
import io.microsphere.spring.boot.actuate.autoconfigure.ActuatorEndpointsAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `artifactsEndpoint` | Creates an `ArtifactsEndpoint` bean using the current class loader. |
| `webEndpoints` | Creates a `WebEndpoints` bean that aggregates all web endpoint read operations. |
| `configurationMetadataReader` | Configuration class that registers configuration-processor-related beans when the |
| `configurationMetadataRepository` | Creates a `ConfigurationMetadataRepository` bean backed by the given reader. |
| `configurationMetadataEndpoint` | Creates a `ConfigurationMetadataEndpoint` bean exposing metadata at an actuator endpoint. |
| `configurationPropertiesEndpoint` | Creates a `ConfigurationPropertiesEndpoint` bean exposing configuration properties |
| `setBeanClassLoader` | Stores the bean `ClassLoader` for use when creating class-loader-aware endpoint beans. |

### Method Details

#### `artifactsEndpoint`

```java
public ArtifactsEndpoint artifactsEndpoint()
```

Creates an `ArtifactsEndpoint` bean using the current class loader.

### Example Usage
<pre>`// Auto-configured as a Spring bean; access via actuator endpoint "/actuator/artifacts".
`</pre>

#### `webEndpoints`

```java
public WebEndpoints webEndpoints(WebEndpointsSupplier webEndpointsSupplier)
```

Creates a `WebEndpoints` bean that aggregates all web endpoint read operations.

### Example Usage
<pre>`// Auto-configured as a Spring bean; access via actuator endpoint "/actuator/webEndpoints".
`</pre>

#### `configurationMetadataReader`

```java
public ConfigurationMetadataReader configurationMetadataReader()
```

Configuration class that registers configuration-processor-related beans when the
Spring Boot Configuration Processor is present on the classpath.

### Example Usage
<pre>`// Automatically imported by ActuatorEndpointsAutoConfiguration when
  // spring-boot-configuration-processor is on the classpath.
`</pre>
/

#### `configurationMetadataRepository`

```java
public ConfigurationMetadataRepository configurationMetadataRepository(ConfigurationMetadataReader configurationMetadataReader)
```

Creates a `ConfigurationMetadataRepository` bean backed by the given reader.

### Example Usage
<pre>`// Auto-configured; provides metadata for configuration endpoints.
  ConfigurationMetadataRepository repo = configurationMetadataRepository(reader);
`</pre>

#### `configurationMetadataEndpoint`

```java
public ConfigurationMetadataEndpoint configurationMetadataEndpoint(ConfigurationMetadataRepository configurationMetadataRepository)
```

Creates a `ConfigurationMetadataEndpoint` bean exposing metadata at an actuator endpoint.

### Example Usage
<pre>`// Auto-configured; access via actuator endpoint "/actuator/configMetadata".
`</pre>

#### `configurationPropertiesEndpoint`

```java
public ConfigurationPropertiesEndpoint configurationPropertiesEndpoint(ConfigurationMetadataRepository configurationMetadataRepository)
```

Creates a `ConfigurationPropertiesEndpoint` bean exposing configuration properties
at an actuator endpoint.

### Example Usage
<pre>`// Auto-configured; access via actuator endpoint "/actuator/configProperties".
`</pre>

#### `setBeanClassLoader`

```java
public void setBeanClassLoader(ClassLoader classLoader)
```

Stores the bean `ClassLoader` for use when creating class-loader-aware endpoint beans.

### Example Usage
<pre>`// Called automatically by the Spring container.
  config.setBeanClassLoader(Thread.currentThread().getContextClassLoader());
`</pre>

## See Also

- `Endpoint`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
