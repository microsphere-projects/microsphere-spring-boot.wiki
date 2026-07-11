# ConfigurableAutoConfigurationImportFilter

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/autoconfigure/ConfigurableAutoConfigurationImportFilter.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/autoconfigure/ConfigurableAutoConfigurationImportFilter.java)

## Overview

Configurable `AutoConfigurationImportFilter` for excluding specific Spring Boot auto-configuration classes.

### Example Usage
#### Exclude auto-configuration classes via property
<pre>`microsphere.autoconfigure.exclude=com.example.FooAutoConfiguration,com.example.BarAutoConfiguration
`</pre>
or
<pre>`microsphere.autoconfigure.exclude[0]=com.example.FooAutoConfiguration
microsphere.autoconfigure.exclude[1]=com.example.BarAutoConfiguration
`</pre>

#### Programmatically exclude classes
<pre>`ConfigurableAutoConfigurationImportFilter.addExcludedAutoConfigurationClass(environment, "com.example.FooAutoConfiguration");
ConfigurableAutoConfigurationImportFilter.addExcludedAutoConfigurationClasses(environment, "com.example.BarAutoConfiguration", "com.example.BazAutoConfiguration");
`</pre>

### Declaration

```java
public class ConfigurableAutoConfigurationImportFilter implements AutoConfigurationImportFilter, EnvironmentAware, Ordered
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
microsphere.autoconfigure.exclude=com.example.FooAutoConfiguration,com.example.BarAutoConfiguration
```

### Example 2

```java
microsphere.autoconfigure.exclude[0]=com.example.FooAutoConfiguration
microsphere.autoconfigure.exclude[1]=com.example.BarAutoConfiguration
```

### Example 3

```java
ConfigurableAutoConfigurationImportFilter.addExcludedAutoConfigurationClass(environment, "com.example.FooAutoConfiguration");
ConfigurableAutoConfigurationImportFilter.addExcludedAutoConfigurationClasses(environment, "com.example.BarAutoConfiguration", "com.example.BazAutoConfiguration");
```

### Method Examples

#### `match`

```java
String[] candidates = {"com.example.FooAutoConfiguration", "com.example.BarAutoConfiguration"};
  boolean[] results = filter.match(candidates, metadata);
  // results[i] is false if candidate[i] is excluded
```

#### `setEnvironment`

```java
ConfigurableAutoConfigurationImportFilter filter =
      new ConfigurableAutoConfigurationImportFilter();
  filter.setEnvironment(applicationContext.getEnvironment());
```

#### `getExcludedAutoConfigurationClasses`

```java
Set<String> excluded =
      ConfigurableAutoConfigurationImportFilter.getExcludedAutoConfigurationClasses(environment);
  excluded.forEach(cls -> System.out.println("Excluded: " + cls));
```

#### `addClasses`

```java
ExcludedAutoConfigurationClassPropertySource source =
      ExcludedAutoConfigurationClassPropertySource.get(environment);
  source.addClasses(Arrays.asList(
      "com.example.FooAutoConfiguration",
      "com.example.BarAutoConfiguration"
  ));
```

#### `getOrder`

```java
ConfigurableAutoConfigurationImportFilter filter = new ConfigurableAutoConfigurationImportFilter();
  filter.setEnvironment(environment);
  boolean excluded = filter.isExcluded("com.example.FooAutoConfiguration");
```

```java
int order = filter.getOrder();
  // returns Ordered.HIGHEST_PRECEDENCE + 99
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
import io.microsphere.spring.boot.autoconfigure.ConfigurableAutoConfigurationImportFilter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `match` | Filters the given auto-configuration classes, returning an array of booleans indicating |
| `setEnvironment` | Sets the `Environment` and resolves the set of excluded auto-configuration |
| `getExcludedAutoConfigurationClasses` | Retrieves the complete set of excluded auto-configuration class names from the |
| `addExcludedAutoConfigurationClass` | Add a class name to exclude Spring Boot Auto-Configuration |
| `addExcludedAutoConfigurationClasses` | Add one or more class names to exclude Spring Boot Auto-Configuration |
| `addExcludedAutoConfigurationClasses` | Add the class names to exclude Spring Boot Auto-Configuration |
| `getProperty` |  |
| `addClasses` | Adds the given auto-configuration class names to the exclusion set. |
| `getOrder` | Checks whether the given auto-configuration class name is in the exclusion set. |

### Method Details

#### `match`

```java
public boolean[] match(String[] autoConfigurationClasses, AutoConfigurationMetadata autoConfigurationMetadata)
```

Filters the given auto-configuration classes, returning an array of booleans indicating
which classes should be imported (`true`) and which are excluded (`false`).

### Example Usage
<pre>`String[] candidates = {"com.example.FooAutoConfiguration", "com.example.BarAutoConfiguration"`;
  boolean[] results = filter.match(candidates, metadata);
  // results[i] is false if candidate[i] is excluded
}</pre>

#### `setEnvironment`

```java
public void setEnvironment(Environment environment)
```

Sets the `Environment` and resolves the set of excluded auto-configuration
class names from the configured properties.

### Example Usage
<pre>`ConfigurableAutoConfigurationImportFilter filter =
      new ConfigurableAutoConfigurationImportFilter();
  filter.setEnvironment(applicationContext.getEnvironment());
`</pre>

#### `getExcludedAutoConfigurationClasses`

```java
public static Set<String> getExcludedAutoConfigurationClasses(Environment environment)
```

Retrieves the complete set of excluded auto-configuration class names from the
given `Environment`, combining property source values and `Binder` results.

### Example Usage
<pre>`Set excluded =
      ConfigurableAutoConfigurationImportFilter.getExcludedAutoConfigurationClasses(environment);
  excluded.forEach(cls -> System.out.println("Excluded: " + cls));
`</pre>

#### `addExcludedAutoConfigurationClass`

```java
public static void addExcludedAutoConfigurationClass(Environment environment, String className)
```

Add a class name to exclude Spring Boot Auto-Configuration

#### `addExcludedAutoConfigurationClasses`

```java
public static void addExcludedAutoConfigurationClasses(Environment environment, String className, String... otherClassNames)
```

Add one or more class names to exclude Spring Boot Auto-Configuration

#### `addExcludedAutoConfigurationClasses`

```java
public static void addExcludedAutoConfigurationClasses(Environment environment, Iterable<String> classNames)
```

Add the class names to exclude Spring Boot Auto-Configuration

#### `addClasses`

```java
public void addClasses(Iterable<String> classNames)
```

Adds the given auto-configuration class names to the exclusion set.

### Example Usage
<pre>`ExcludedAutoConfigurationClassPropertySource source =
      ExcludedAutoConfigurationClassPropertySource.get(environment);
  source.addClasses(Arrays.asList(
      "com.example.FooAutoConfiguration",
      "com.example.BarAutoConfiguration"
  ));
`</pre>

#### `getOrder`

```java
public int getOrder()
```

Checks whether the given auto-configuration class name is in the exclusion set.

### Example Usage
<pre>`ConfigurableAutoConfigurationImportFilter filter = new ConfigurableAutoConfigurationImportFilter();
  filter.setEnvironment(environment);
  boolean excluded = filter.isExcluded("com.example.FooAutoConfiguration");
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
