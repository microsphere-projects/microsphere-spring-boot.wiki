# EventPublishingConfigurationPropertiesBeanPropertyChangedListener

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.bind` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/EventPublishingConfigurationPropertiesBeanPropertyChangedListener.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/EventPublishingConfigurationPropertiesBeanPropertyChangedListener.java)

## Overview

A `BindListener` implementation of `ConfigurationProperties @ConfigurationProperties` Bean to publish
the `ConfigurationPropertiesBeanPropertyChangedEvent`

### Declaration

```java
public class EventPublishingConfigurationPropertiesBeanPropertyChangedListener implements BindListener, ApplicationContextAware, InitializingBean, SmartInitializingSingleton
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.29-SNAPSHOT`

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
    <artifactId>microsphere-spring-boot-core</artifactId>
    <version>${microsphere-spring-boot.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-boot-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring-boot#getting-started) guide.

### Import

```java
import io.microsphere.spring.boot.context.properties.bind.EventPublishingConfigurationPropertiesBeanPropertyChangedListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onStart` | Handles the start of a binding operation. During initial binding, initializes the |
| `onSuccess` | Handles a successful binding operation. After initial binding is complete, detects property |
| `setApplicationContext` | Sets a property on the `ConfigurationPropertiesBeanContext` when a bound property |
| `afterPropertiesSet` |  |
| `afterSingletonsInstantiated` | Called after all singleton beans have been instantiated, marking that initial binding |
| `isBound` | Returns whether the initial binding of all singleton beans has been completed. |

### Method Details

#### `onStart`

```java
public <T> void onStart(ConfigurationPropertyName name, Bindable<T> target, BindContext context)
```

Handles the start of a binding operation. During initial binding, initializes the
`ConfigurationPropertiesBeanContext` for the target bean.

#### `onSuccess`

```java
public void onSuccess(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Object result)
```

Handles a successful binding operation. After initial binding is complete, detects property
changes and publishes `ConfigurationPropertiesBeanPropertyChangedEvent`s.

#### `setApplicationContext`

```java
public void setApplicationContext(ApplicationContext context)
```

Sets a property on the `ConfigurationPropertiesBeanContext` when a bound property
change is detected. Publishes an event if the value has changed.

#### `afterSingletonsInstantiated`

```java
public void afterSingletonsInstantiated()
```

Called after all singleton beans have been instantiated, marking that initial binding
is complete. Subsequent binding operations will detect and publish property changes.

#### `isBound`

```java
public boolean isBound()
```

Returns whether the initial binding of all singleton beans has been completed.

## See Also

- `ConfigurationProperties`
- `ConfigurationPropertiesBeanContext`
- `ConfigurationPropertiesBeanPropertyChangedEvent`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
