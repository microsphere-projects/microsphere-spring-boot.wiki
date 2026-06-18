# ConfigurationMetadataRepository

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.env.config.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/config/metadata/ConfigurationMetadataRepository.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/env/config/metadata/ConfigurationMetadataRepository.java)

## Overview

The Repository for `ConfigurationMetadata`

### Declaration

```java
public class ConfigurationMetadataRepository implements CommandLineRunner
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.21-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getPropertyGroups`

```java
ConfigurationMetadataReader reader = new ConfigurationMetadataReader();
  ConfigurationMetadataRepository repository = new ConfigurationMetadataRepository(reader);
```

```java
ConfigurationMetadataRepository repository = // obtain instance
  Set<String> groupNames = repository.getPropertyGroups();
  groupNames.forEach(name -> System.out.println("Group: " + name));
```

#### `getPropertyNames`

```java
ConfigurationMetadataRepository repository = // obtain instance
  Set<String> propertyNames = repository.getPropertyNames();
  propertyNames.forEach(name -> System.out.println("Property: " + name));
```

#### `getGroups`

```java
ConfigurationMetadataRepository repository = // obtain instance
  Collection<ItemMetadata> groups = repository.getGroups();
  groups.forEach(group -> System.out.println("Group type: " + group.getType()));
```

#### `getProperties`

```java
ConfigurationMetadataRepository repository = // obtain instance
  Collection<ItemMetadata> properties = repository.getProperties();
  properties.forEach(prop -> System.out.println(prop.getName() + " = " + prop.getDefaultValue()));
```

#### `getGroup`

```java
ConfigurationMetadataRepository repository = // obtain instance
  ItemMetadata group = repository.getGroup("spring.datasource");
  if (group != null) {
      System.out.println("Source type: " + group.getSourceType());
  }
```

#### `getProperty`

```java
ConfigurationMetadataRepository repository = // obtain instance
  ItemMetadata property = repository.getProperty("server.port");
  if (property != null) {
      System.out.println("Default: " + property.getDefaultValue());
  }
```

#### `getHints`

```java
ConfigurationMetadataRepository repository = // obtain instance
  List<ItemHint> hints = repository.getHints("spring.profiles.active");
  hints.forEach(hint -> System.out.println("Hint: " + hint.getName()));
```

#### `getConfigurationMetadataReader`

```java
ConfigurationMetadataRepository repository = // obtain instance
  ConfigurationMetadataReader reader = repository.getConfigurationMetadataReader();
  ConfigurationMetadata metadata = reader.read();
```

#### `run`

```java
ConfigurationMetadataRepository repository =
      new ConfigurationMetadataRepository(metadataReader);
  repository.run(); // initializes the repository
  Set<String> names = repository.getPropertyNames();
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
import io.microsphere.spring.boot.env.config.metadata.ConfigurationMetadataRepository;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getPropertyGroups` | Constructs a new `ConfigurationMetadataRepository` backed by the given |
| `getPropertyNames` | Returns the set of all configuration property names. |
| `getGroups` | Returns all configuration metadata group items. |
| `getProperties` | Returns all configuration metadata property items. |
| `getGroup` | Returns the configuration metadata group item for the given name. |
| `getProperty` | Returns the configuration metadata property item for the given name. |
| `getHints` | Returns the list of `ItemHint` instances associated with the given property name. |
| `getConfigurationMetadataReader` | Returns the underlying `ConfigurationMetadataReader` used to read configuration metadata. |
| `run` | Reads the `ConfigurationMetadata` and initializes the internal indexed maps |

### Method Details

#### `getPropertyGroups`

```java
public Set<String> getPropertyGroups()
```

Constructs a new `ConfigurationMetadataRepository` backed by the given
`ConfigurationMetadataReader`.

### Example Usage
<pre>`ConfigurationMetadataReader reader = new ConfigurationMetadataReader();
  ConfigurationMetadataRepository repository = new ConfigurationMetadataRepository(reader);
`</pre>

#### `getPropertyNames`

```java
public Set<String> getPropertyNames()
```

Returns the set of all configuration property names.

### Example Usage
<pre>`ConfigurationMetadataRepository repository = // obtain instance
  Set propertyNames = repository.getPropertyNames();
  propertyNames.forEach(name -> System.out.println("Property: " + name));
`</pre>

#### `getGroups`

```java
public Collection<ItemMetadata> getGroups()
```

Returns all configuration metadata group items.

### Example Usage
<pre>`ConfigurationMetadataRepository repository = // obtain instance
  Collection groups = repository.getGroups();
  groups.forEach(group -> System.out.println("Group type: " + group.getType()));
`</pre>

#### `getProperties`

```java
public Collection<ItemMetadata> getProperties()
```

Returns all configuration metadata property items.

### Example Usage
<pre>`ConfigurationMetadataRepository repository = // obtain instance
  Collection properties = repository.getProperties();
  properties.forEach(prop -> System.out.println(prop.getName() + " = " + prop.getDefaultValue()));
`</pre>

#### `getGroup`

```java
public ItemMetadata getGroup(String name)
```

Returns the configuration metadata group item for the given name.

### Example Usage
<pre>`ConfigurationMetadataRepository repository = // obtain instance
  ItemMetadata group = repository.getGroup("spring.datasource");
  if (group != null) {
      System.out.println("Source type: " + group.getSourceType());
  `
}</pre>

#### `getProperty`

```java
public ItemMetadata getProperty(String name)
```

Returns the configuration metadata property item for the given name.

### Example Usage
<pre>`ConfigurationMetadataRepository repository = // obtain instance
  ItemMetadata property = repository.getProperty("server.port");
  if (property != null) {
      System.out.println("Default: " + property.getDefaultValue());
  `
}</pre>

#### `getHints`

```java
public List<ItemHint> getHints(String name)
```

Returns the list of `ItemHint` instances associated with the given property name.

### Example Usage
<pre>`ConfigurationMetadataRepository repository = // obtain instance
  List hints = repository.getHints("spring.profiles.active");
  hints.forEach(hint -> System.out.println("Hint: " + hint.getName()));
`</pre>

#### `getConfigurationMetadataReader`

```java
public ConfigurationMetadataReader getConfigurationMetadataReader()
```

Returns the underlying `ConfigurationMetadataReader` used to read configuration metadata.

### Example Usage
<pre>`ConfigurationMetadataRepository repository = // obtain instance
  ConfigurationMetadataReader reader = repository.getConfigurationMetadataReader();
  ConfigurationMetadata metadata = reader.read();
`</pre>

#### `run`

```java
public void run(String... args)
```

Reads the `ConfigurationMetadata` and initializes the internal indexed maps
for groups, properties, and hints. This override is invoked automatically as a
`CommandLineRunner` callback after application startup.

### Example Usage
<pre>`ConfigurationMetadataRepository repository =
      new ConfigurationMetadataRepository(metadataReader);
  repository.run(); // initializes the repository
  Set names = repository.getPropertyNames();
`</pre>

## See Also

- `ConfigurationMetadata`
- `ConfigurationMetadataReader`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
