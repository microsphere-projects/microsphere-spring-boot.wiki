# OnceApplicationPreparedEventListener

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.context` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/OnceApplicationPreparedEventListener.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/context/OnceApplicationPreparedEventListener.java)

## Overview

This abstract class provides a base implementation for application listeners that should only
execute once per application context. It handles the logic of tracking which contexts have
already been processed to prevent duplicate execution.

### Example Usage
<pre>{@code
public class MyOnceApplicationPreparedEventListener extends OnceApplicationPreparedEventListener {

### Declaration

```java
public abstract class OnceApplicationPreparedEventListener implements ApplicationListener<ApplicationPreparedEvent>, Ordered
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.25-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
public class MyOnceApplicationPreparedEventListener extends OnceApplicationPreparedEventListener {

    @Override
    protected boolean isIgnored(SpringApplication springApplication, String[] args,
                              ConfigurableApplicationContext context) {
        // Return true to skip processing for this context
        return false; // Process all contexts by default
    }

    @Override
    protected void onApplicationEvent(SpringApplication springApplication, String[] args,
                                    ConfigurableApplicationContext context) {
        // Your one-time initialization logic here
        System.out.println("Application prepared event handled once for context: " + context.getId());
    }
}
```

### Method Examples

#### `onApplicationEvent`

```java
public class MyListener extends OnceApplicationPreparedEventListener {
      public MyListener() {
          // The superclass constructor tracks processed context ids automatically
          super();
      }
  }
```

```java
// This method is invoked automatically by the Spring event mechanism:
  ApplicationPreparedEvent event = ...;
  listener.onApplicationEvent(event);
```

#### `setOrder`

```java
if (isProcessed(context.getId())) {
      // skip duplicate processing
  }
```

```java
markProcessed(context.getId());
  // Future calls to isProcessed(context.getId()) will return true
```

```java
@Override
  protected boolean isIgnored(SpringApplication springApplication, String[] args,
                              ConfigurableApplicationContext context) {
      return "test".equals(context.getId());
  }
```

```java
@Override
  protected void onApplicationEvent(SpringApplication springApplication, String[] args,
                                    ConfigurableApplicationContext context) {
      System.out.println("Context prepared: " + context.getId());
  }
```

```java
OnceApplicationPreparedEventListener listener = ...;
  listener.setOrder(Ordered.HIGHEST_PRECEDENCE);
```

#### `getOrder`

```java
int order = listener.getOrder();
  System.out.println("Listener order: " + order);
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
import io.microsphere.spring.boot.context.OnceApplicationPreparedEventListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onApplicationEvent` | Constructs a new `OnceApplicationPreparedEventListener` and initializes |
| `setOrder` | Checks whether the application context with the given id has already been processed |
| `getOrder` | Returns the order value of this listener, as set by `#setOrder(int)`. |

### Method Details

#### `onApplicationEvent`

```java
public final void onApplicationEvent(ApplicationPreparedEvent event)
```

Constructs a new `OnceApplicationPreparedEventListener` and initializes
the set of processed context ids for the concrete listener class.

### Example Usage
<pre>`public class MyListener extends OnceApplicationPreparedEventListener {
      public MyListener() {
          // The superclass constructor tracks processed context ids automatically
          super();
      `
  }
}</pre>
/
public OnceApplicationPreparedEventListener() {
this.processedContextIds = getProcessedContextIds(getClass());
}

/**
Handles the `ApplicationPreparedEvent` by ensuring the event is processed only once
per application context. If the context has already been processed or is ignored, the
event is skipped. Otherwise, it delegates to
`#onApplicationEvent(SpringApplication, String[], ConfigurableApplicationContext)`.

### Example Usage
<pre>`// This method is invoked automatically by the Spring event mechanism:
  ApplicationPreparedEvent event = ...;
  listener.onApplicationEvent(event);
`</pre>

#### `setOrder`

```java
public final void setOrder(int order)
```

Checks whether the application context with the given id has already been processed
by this listener.

### Example Usage
<pre>`if (isProcessed(context.getId())) {
      // skip duplicate processing
  `
}</pre>

#### `getOrder`

```java
public final int getOrder()
```

Returns the order value of this listener, as set by `#setOrder(int)`.
Defaults to `Ordered#LOWEST_PRECEDENCE`.

### Example Usage
<pre>`int order = listener.getOrder();
  System.out.println("Listener order: " + order);
`</pre>

## See Also

- `io.microsphere.spring.context.event.OnceApplicationContextEventListener`

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
