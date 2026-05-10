# ListenableBindHandlerAdapter

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context.properties.bind` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/ListenableBindHandlerAdapter.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/properties/bind/ListenableBindHandlerAdapter.java)

## Overview

Listable `BindHandler` Adapter

### Declaration

```java
public class ListenableBindHandlerAdapter extends AbstractBindHandler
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

#### `onStart`

```java
List<BindListener> listeners = Arrays.asList(myListener);
  ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
```

```java
List<BindListener> listeners = Arrays.asList(myListener);
  BindHandler parent = new AbstractBindHandler() {};
  ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(parent, listeners);
```

```java
ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
  Bindable<MyBean> target = Bindable.of(MyBean.class);
  adapter.onStart(ConfigurationPropertyName.of("app"), target, context);
```

#### `onSuccess`

```java
ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
  Object result = adapter.onSuccess(
      ConfigurationPropertyName.of("app.name"), Bindable.of(String.class), context, "value");
```

#### `onCreate`

```java
ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
  Object created = adapter.onCreate(
      ConfigurationPropertyName.of("app"), Bindable.of(MyBean.class), context, new MyBean());
```

#### `onFailure`

```java
ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
  try {
      adapter.onFailure(ConfigurationPropertyName.of("app.name"),
          Bindable.of(String.class), context, new RuntimeException("bind error"));
  } catch (Exception e) {
      // handle failure
  }
```

#### `onFinish`

```java
ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
  adapter.onFinish(ConfigurationPropertyName.of("app"), Bindable.of(MyBean.class), context, myBean);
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
import io.microsphere.spring.boot.context.properties.bind.ListenableBindHandlerAdapter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onStart` | Constructs a `ListenableBindHandlerAdapter` with the default parent `BindHandler`. |
| `onSuccess` | Delegates to the parent handler's `onSuccess` and then notifies all registered `BindListener`s. |
| `onCreate` | Delegates to the parent handler's `onCreate` and then notifies all registered `BindListener`s. |
| `onFailure` | Delegates to the parent handler's `onFailure` and notifies all registered `BindListener`s |
| `onFinish` | Delegates to the parent handler's `onFinish` and then notifies all registered `BindListener`s. |

### Method Details

#### `onStart`

```java
public <T> Bindable<T> onStart(ConfigurationPropertyName name, Bindable<T> target, BindContext context)
```

Constructs a `ListenableBindHandlerAdapter` with the default parent `BindHandler`.

### Example Usage
<pre>`List listeners = Arrays.asList(myListener);
  ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
`</pre>

#### `onSuccess`

```java
public Object onSuccess(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Object result)
```

Delegates to the parent handler's `onSuccess` and then notifies all registered `BindListener`s.

### Example Usage
<pre>`ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
  Object result = adapter.onSuccess(
      ConfigurationPropertyName.of("app.name"), Bindable.of(String.class), context, "value");
`</pre>

#### `onCreate`

```java
public Object onCreate(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Object result)
```

Delegates to the parent handler's `onCreate` and then notifies all registered `BindListener`s.

### Example Usage
<pre>`ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
  Object created = adapter.onCreate(
      ConfigurationPropertyName.of("app"), Bindable.of(MyBean.class), context, new MyBean());
`</pre>

#### `onFailure`

```java
public Object onFailure(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Exception error)
```

Delegates to the parent handler's `onFailure` and notifies all registered `BindListener`s
if the parent throws an exception.

### Example Usage
<pre>`ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
  try {
      adapter.onFailure(ConfigurationPropertyName.of("app.name"),
          Bindable.of(String.class), context, new RuntimeException("bind error"));
  ` catch (Exception e) {
      // handle failure
  }
}</pre>

#### `onFinish`

```java
public void onFinish(ConfigurationPropertyName name, Bindable<?> target, BindContext context, Object result)
```

Delegates to the parent handler's `onFinish` and then notifies all registered `BindListener`s.

### Example Usage
<pre>`ListenableBindHandlerAdapter adapter = new ListenableBindHandlerAdapter(listeners);
  adapter.onFinish(ConfigurationPropertyName.of("app"), Bindable.of(MyBean.class), context, myBean);
`</pre>

## See Also

- `ListenableConfigurationPropertiesBindHandlerAdvisor`
- `BindHandler`
- `Binder`
- `Bindable`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
