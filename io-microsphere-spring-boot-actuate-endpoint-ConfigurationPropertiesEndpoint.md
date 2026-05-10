# ConfigurationPropertiesEndpoint

**Type:** `Class` | **Module:** `microsphere-spring-boot-actuator` | **Package:** `io.microsphere.spring.boot.actuate.endpoint` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-actuator/src/main/java/io/microsphere/spring/boot/actuate/endpoint/ConfigurationPropertiesEndpoint.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-actuator/src/main/java/io/microsphere/spring/boot/actuate/endpoint/ConfigurationPropertiesEndpoint.java)

## Overview

`Endpoint @Endpoint` to expose the configuration properties.

### Declaration

```java
public class ConfigurationPropertiesEndpoint
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.12-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getConfigurationProperties`

```java
ConfigurationMetadataRepository repository = new ConfigurationMetadataRepository(reader);
  ConfigurationPropertiesEndpoint endpoint = new ConfigurationPropertiesEndpoint(repository);
```

```java
ConfigurationPropertiesEndpoint endpoint = new ConfigurationPropertiesEndpoint(repository);
  ConfigurationPropertiesDescriptor descriptor = endpoint.getConfigurationProperties();
```

#### `getConfigurationProperties`

```java
ConfigurationPropertiesDescriptor descriptor = new ConfigurationPropertiesDescriptor();
  descriptor.addConfigurationProperties(propertiesList);
  List<ConfigurationProperty> all = descriptor.getConfigurationProperties();
```

```java
ConfigurationPropertiesDescriptor descriptor = new ConfigurationPropertiesDescriptor();
  List<ConfigurationProperty> properties = descriptor.getConfigurationProperties();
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
import io.microsphere.spring.boot.actuate.endpoint.ConfigurationPropertiesEndpoint;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getConfigurationProperties` | Constructs a new `ConfigurationPropertiesEndpoint` with the given `ConfigurationMetadataRepository`. |
| `getConfigurationProperties` | Descriptor class that holds a collection of `ConfigurationProperty` instances, |

### Method Details

#### `getConfigurationProperties`

```java
public ConfigurationPropertiesDescriptor getConfigurationProperties()
```

Constructs a new `ConfigurationPropertiesEndpoint` with the given `ConfigurationMetadataRepository`.

### Example Usage
<pre>`ConfigurationMetadataRepository repository = new ConfigurationMetadataRepository(reader);
  ConfigurationPropertiesEndpoint endpoint = new ConfigurationPropertiesEndpoint(repository);
`</pre>

#### `getConfigurationProperties`

```java
public List<ConfigurationProperty> getConfigurationProperties()
```

Descriptor class that holds a collection of `ConfigurationProperty` instances,
implementing `OperationResponseBody` for actuator endpoint serialization.

### Example Usage
<pre>`ConfigurationPropertiesDescriptor descriptor = new ConfigurationPropertiesDescriptor();
  descriptor.addConfigurationProperties(propertiesList);
  List all = descriptor.getConfigurationProperties();
`</pre>
/
public static class ConfigurationPropertiesDescriptor implements OperationResponseBody {

private final List configurationProperties = new LinkedList<>();

/**
Returns the accumulated list of `ConfigurationProperty` instances.

### Example Usage
<pre>`ConfigurationPropertiesDescriptor descriptor = new ConfigurationPropertiesDescriptor();
  List properties = descriptor.getConfigurationProperties();
`</pre>

## See Also

- `ConfigurationMetadata`
- `ConfigurationProperties`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
