# BindListeners

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.bind` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/BindListeners.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/BindListeners.java)

## Overview

Composite `BindListener`

### Declaration

```java
class BindListeners implements BindListener
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.28-SNAPSHOT`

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
List<BindListener> listeners = Arrays.asList(listener1, listener2);
  BindListeners composite = new BindListeners(listeners);
```

```java
BindListeners listeners = new BindListeners(Arrays.asList(listener1, listener2));
  listeners.onStart(ConfigurationPropertyName.of("app"), Bindable.of(MyBean.class), context);
```

#### `onSuccess`

```java
BindListeners listeners = new BindListeners(Arrays.asList(listener1, listener2));
  listeners.onSuccess(ConfigurationPropertyName.of("app.name"),
      Bindable.of(String.class), context, "value");
```

#### `onCreate`

```java
BindListeners listeners = new BindListeners(Arrays.asList(listener1, listener2));
  listeners.onCreate(ConfigurationPropertyName.of("app"),
      Bindable.of(MyBean.class), context, new MyBean());
```

#### `onFailure`

```java
BindListeners listeners = new BindListeners(Arrays.asList(listener1, listener2));
  listeners.onFailure(ConfigurationPropertyName.of("app.name"),
      Bindable.of(String.class), context, new RuntimeException("bind error"));
```

#### `onFinish`

```java
BindListeners listeners = new BindListeners(Arrays.asList(listener1, listener2));
  listeners.onFinish(ConfigurationPropertyName.of("app"),
      Bindable.of(MyBean.class), context, myBean);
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
import io.microsphere.spring.boot.context.properties.bind.BindListeners;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onStart` | Constructs a composite `BindListener` that delegates to all provided listeners. |
| `onSuccess` | Delegates the `onSuccess` event to all registered `BindListener`s. |
| `onCreate` | Delegates the `onCreate` event to all registered `BindListener`s. |
| `onFailure` | Delegates the `onFailure` event to all registered `BindListener`s. |
| `onFinish` | Delegates the `onFinish` event to all registered `BindListener`s. |

### Method Details

#### `onStart`

```java
public <T> void onStart(ConfigurationPropertyName name, Bindable<T> target, BindContext context)
```

Constructs a composite `BindListener` that delegates to all provided listeners.

### Example Usage
<pre>`List listeners = Arrays.asList(listener1, listener2);
  BindListeners composite = new BindListeners(listeners);
`</pre>

#### `onSuccess`

```java
public void onSuccess(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Object result)
```

Delegates the `onSuccess` event to all registered `BindListener`s.

### Example Usage
<pre>`BindListeners listeners = new BindListeners(Arrays.asList(listener1, listener2));
  listeners.onSuccess(ConfigurationPropertyName.of("app.name"),
      Bindable.of(String.class), context, "value");
`</pre>

#### `onCreate`

```java
public void onCreate(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Object result)
```

Delegates the `onCreate` event to all registered `BindListener`s.

### Example Usage
<pre>`BindListeners listeners = new BindListeners(Arrays.asList(listener1, listener2));
  listeners.onCreate(ConfigurationPropertyName.of("app"),
      Bindable.of(MyBean.class), context, new MyBean());
`</pre>

#### `onFailure`

```java
public void onFailure(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Exception error)
```

Delegates the `onFailure` event to all registered `BindListener`s.

### Example Usage
<pre>`BindListeners listeners = new BindListeners(Arrays.asList(listener1, listener2));
  listeners.onFailure(ConfigurationPropertyName.of("app.name"),
      Bindable.of(String.class), context, new RuntimeException("bind error"));
`</pre>

#### `onFinish`

```java
public void onFinish(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Object result)
```

Delegates the `onFinish` event to all registered `BindListener`s.

### Example Usage
<pre>`BindListeners listeners = new BindListeners(Arrays.asList(listener1, listener2));
  listeners.onFinish(ConfigurationPropertyName.of("app"),
      Bindable.of(MyBean.class), context, myBean);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
