# ListenableConfigurationPropertiesBindHandlerAdvisor

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/ListenableConfigurationPropertiesBindHandlerAdvisor.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/ListenableConfigurationPropertiesBindHandlerAdvisor.java)

## Overview

`ConfigurationPropertiesBindHandlerAdvisor` supports the chaining of the `BindListener BindListeners' beans`

### Example Usage
<pre>{@code

### Declaration

```java
public class ListenableConfigurationPropertiesBindHandlerAdvisor implements ConfigurationPropertiesBindHandlerAdvisor,
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.24-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
@Component
public class MyBindListener implements BindListener {

    @Override
    public void onStart(ConfigurationPropertyName name, Bindable<?> target, BindContext context) {
        System.out.println("Binding started for: " + name);
    }

    @Override
    public Object onSuccess(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Object result) {
        System.out.println("Binding succeeded for: " + name);
        return result;
    }

    @Override
    public Object onFailure(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Exception error) {
        System.out.println("Binding failed for: " + name + ", error: " + error.getMessage());
        return null;
    }
}
```

### Method Examples

#### `apply`

```java
ListenableConfigurationPropertiesBindHandlerAdvisor advisor =
      new ListenableConfigurationPropertiesBindHandlerAdvisor();
  advisor.setBeanFactory(beanFactory);
  BindHandler handler = advisor.apply(existingHandler);
```

#### `setBeanFactory`

```java
ListenableConfigurationPropertiesBindHandlerAdvisor advisor =
      new ListenableConfigurationPropertiesBindHandlerAdvisor();
  advisor.setBeanFactory(applicationContext.getBeanFactory());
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
import io.microsphere.spring.boot.context.properties.ListenableConfigurationPropertiesBindHandlerAdvisor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `apply` | Applies this advisor by wrapping the given `BindHandler` with a |
| `setBeanFactory` | Sets the `BeanFactory` used to discover `BindListener` beans. |
| `setOrder` | Set the order for this `Ordered` component. |
| `getOrder` |  |

### Method Details

#### `apply`

```java
public BindHandler apply(BindHandler bindHandler)
```

Applies this advisor by wrapping the given `BindHandler` with a
`ListenableBindHandlerAdapter` that delegates to all discovered `BindListener` beans.

### Example Usage
<pre>`ListenableConfigurationPropertiesBindHandlerAdvisor advisor =
      new ListenableConfigurationPropertiesBindHandlerAdvisor();
  advisor.setBeanFactory(beanFactory);
  BindHandler handler = advisor.apply(existingHandler);
`</pre>

#### `setBeanFactory`

```java
public void setBeanFactory(BeanFactory beanFactory)
```

Sets the `BeanFactory` used to discover `BindListener` beans.

### Example Usage
<pre>`ListenableConfigurationPropertiesBindHandlerAdvisor advisor =
      new ListenableConfigurationPropertiesBindHandlerAdvisor();
  advisor.setBeanFactory(applicationContext.getBeanFactory());
`</pre>

## See Also

- `ConfigurationPropertiesBindHandlerAdvisor`
- `BindHandler`
- `Binder`
- `Bindable`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
