# EventPublishingConfigurationPropertiesBeanPropertyChangedListener

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.bind` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/EventPublishingConfigurationPropertiesBeanPropertyChangedListener.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/EventPublishingConfigurationPropertiesBeanPropertyChangedListener.java)

## Overview

A `BindListener` implementation of `ConfigurationProperties @ConfigurationProperties` Bean to publish
the `ConfigurationPropertiesBeanPropertyChangedEvent`

### Declaration

```java
public class EventPublishingConfigurationPropertiesBeanPropertyChangedListener implements BindListener, BeanFactoryPostProcessor, ApplicationContextAware, SmartInitializingSingleton
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.16-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `onStart`

```java
EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  listener.onStart(ConfigurationPropertyName.of("app"),
      Bindable.of(MyProps.class), context);
```

#### `onSuccess`

```java
EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  listener.onSuccess(ConfigurationPropertyName.of("app.name"),
      Bindable.of(String.class), context, "newValue");
```

#### `postProcessBeanFactory`

```java
EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  listener.initConfigurationPropertiesBeanContext(
      ConfigurationPropertyName.of("app"), Bindable.of(MyProps.class), context);
```

```java
EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  listener.setConfigurationPropertiesBeanProperty(
      ConfigurationPropertyName.of("app.name"),
      Bindable.of(String.class), context, "newValue");
```

```java
EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener =
      new EventPublishingConfigurationPropertiesBeanPropertyChangedListener();
  listener.postProcessBeanFactory(beanFactory);
```

#### `setApplicationContext`

```java
EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener =
      new EventPublishingConfigurationPropertiesBeanPropertyChangedListener();
  listener.setApplicationContext(applicationContext);
```

#### `afterSingletonsInstantiated`

```java
EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  // Called automatically by the Spring container
  listener.afterSingletonsInstantiated();
  assertTrue(listener.isBound());
```

#### `isBound`

```java
EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  if (listener.isBound()) {
      // Property changes will now be published as events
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
import io.microsphere.spring.boot.context.properties.bind.EventPublishingConfigurationPropertiesBeanPropertyChangedListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onStart` | Handles the start of a binding operation. During initial binding, initializes the |
| `onSuccess` | Handles a successful binding operation. After initial binding is complete, detects property |
| `postProcessBeanFactory` | Initializes a `ConfigurationPropertiesBeanContext` for the given |
| `setApplicationContext` | Sets the `ApplicationContext`, which must be a `ConfigurableApplicationContext`, |
| `afterSingletonsInstantiated` | Called after all singleton beans have been instantiated, marking that initial binding |
| `isBound` | Returns whether the initial binding of all singleton beans has been completed. |

### Method Details

#### `onStart`

```java
public <T> void onStart(ConfigurationPropertyName name, Bindable<T> target, BindContext context)
```

Handles the start of a binding operation. During initial binding, initializes the
`ConfigurationPropertiesBeanContext` for the target bean.

### Example Usage
<pre>`EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  listener.onStart(ConfigurationPropertyName.of("app"),
      Bindable.of(MyProps.class), context);
`</pre>

#### `onSuccess`

```java
public void onSuccess(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Object result)
```

Handles a successful binding operation. After initial binding is complete, detects property
changes and publishes `ConfigurationPropertiesBeanPropertyChangedEvent`s.

### Example Usage
<pre>`EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  listener.onSuccess(ConfigurationPropertyName.of("app.name"),
      Bindable.of(String.class), context, "newValue");
`</pre>

#### `postProcessBeanFactory`

```java
public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory)
```

Initializes a `ConfigurationPropertiesBeanContext` for the given
`ConfigurationProperties @ConfigurationProperties` bean if at root binding depth.

### Example Usage
<pre>`EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  listener.initConfigurationPropertiesBeanContext(
      ConfigurationPropertyName.of("app"), Bindable.of(MyProps.class), context);
`</pre>

#### `setApplicationContext`

```java
public void setApplicationContext(ApplicationContext context)
```

Sets the `ApplicationContext`, which must be a `ConfigurableApplicationContext`,
for publishing property change events.

### Example Usage
<pre>`EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener =
      new EventPublishingConfigurationPropertiesBeanPropertyChangedListener();
  listener.setApplicationContext(applicationContext);
`</pre>

#### `afterSingletonsInstantiated`

```java
public void afterSingletonsInstantiated()
```

Called after all singleton beans have been instantiated, marking that initial binding
is complete. Subsequent binding operations will detect and publish property changes.

### Example Usage
<pre>`EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  // Called automatically by the Spring container
  listener.afterSingletonsInstantiated();
  assertTrue(listener.isBound());
`</pre>

#### `isBound`

```java
public boolean isBound()
```

Returns whether the initial binding of all singleton beans has been completed.

### Example Usage
<pre>`EventPublishingConfigurationPropertiesBeanPropertyChangedListener listener = ...;
  if (listener.isBound()) {
      // Property changes will now be published as events
  `
}</pre>

## See Also

- `ConfigurationProperties`
- `ConfigurationPropertiesBeanContext`
- `ConfigurationPropertiesBeanPropertyChangedEvent`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
