# SpringApplicationRunListenerAdapter

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.listener` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/listener/SpringApplicationRunListenerAdapter.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/listener/SpringApplicationRunListenerAdapter.java)

## Overview

`SpringApplicationRunListener` Adapter

### Declaration

```java
public abstract class SpringApplicationRunListenerAdapter implements SpringApplicationRunListener, Ordered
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

### Method Examples

#### `starting`

```java
public class MyRunListener extends SpringApplicationRunListenerAdapter {
      public MyRunListener(SpringApplication app, String[] args) {
          super(app, args);
      }
  }
```

```java
@Override
  public void starting(ConfigurableBootstrapContext bootstrapContext) {
      System.out.println("Application is starting with bootstrap context");
  }
```

#### `starting`

```java
@Override
  public void starting() {
      System.out.println("Application is starting");
  }
```

#### `environmentPrepared`

```java
@Override
  public void environmentPrepared(ConfigurableEnvironment environment) {
      environment.getPropertySources().addLast(myPropertySource);
  }
```

#### `contextPrepared`

```java
@Override
  public void contextPrepared(ConfigurableApplicationContext context) {
      System.out.println("Context prepared: " + context.getId());
  }
```

#### `contextLoaded`

```java
@Override
  public void contextLoaded(ConfigurableApplicationContext context) {
      System.out.println("Context loaded: " + context.getId());
  }
```

#### `started`

```java
@Override
  public void started(ConfigurableApplicationContext context) {
      System.out.println("Application started: " + context.getId());
  }
```

#### `running`

```java
@Override
  public void running(ConfigurableApplicationContext context) {
      System.out.println("Application running: " + context.getId());
  }
```

#### `failed`

```java
@Override
  public void failed(ConfigurableApplicationContext context, Throwable exception) {
      System.err.println("Application failed: " + exception.getMessage());
  }
```

#### `getSpringApplication`

```java
SpringApplication app = listener.getSpringApplication();
  Class<?> mainClass = app.getMainApplicationClass();
```

#### `getArgs`

```java
String[] args = listener.getArgs();
  for (String arg : args) {
      System.out.println("Argument: " + arg);
  }
```

#### `setOrder`

```java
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
import io.microsphere.spring.boot.listener.SpringApplicationRunListenerAdapter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `starting` | Construct a new `SpringApplicationRunListenerAdapter` with the given application and arguments. |
| `starting` | Called when the application is starting up (legacy callback without bootstrap context). |
| `environmentPrepared` | Called when the `ConfigurableEnvironment` has been prepared. |
| `contextPrepared` | Called when the `ConfigurableApplicationContext` has been prepared but before bean definitions are loaded. |
| `contextLoaded` | Called when the `ConfigurableApplicationContext` has been loaded with bean definitions |
| `started` | Called when the application context has been refreshed and started. |
| `running` | Called when the application is fully running. |
| `failed` | Called when the application has failed to start. |
| `getSpringApplication` | Return the underlying `SpringApplication` instance. |
| `getArgs` | Return the command line arguments passed to the application. |
| `setOrder` | Set the order of this listener. Lower values have higher priority. |
| `getOrder` | Return the order of this listener. Lower values have higher priority. |

### Method Details

#### `starting`

```java
public void starting(ConfigurableBootstrapContext bootstrapContext)
```

Construct a new `SpringApplicationRunListenerAdapter` with the given application and arguments.

### Example Usage
<pre>`public class MyRunListener extends SpringApplicationRunListenerAdapter {
      public MyRunListener(SpringApplication app, String[] args) {
          super(app, args);
      `
  }
}</pre>

#### `starting`

```java
public void starting()
```

Called when the application is starting up (legacy callback without bootstrap context).
Subclasses may override this method to perform custom logic during the starting phase.

### Example Usage
<pre>{@code

#### `environmentPrepared`

```java
public void environmentPrepared(ConfigurableEnvironment environment)
```

Called when the `ConfigurableEnvironment` has been prepared.
Subclasses may override this method to customize the environment before the context is created.

### Example Usage
<pre>{@code

#### `contextPrepared`

```java
public void contextPrepared(ConfigurableApplicationContext context)
```

Called when the `ConfigurableApplicationContext` has been prepared but before bean definitions are loaded.
Subclasses may override this method to perform custom logic after context preparation.

### Example Usage
<pre>{@code

#### `contextLoaded`

```java
public void contextLoaded(ConfigurableApplicationContext context)
```

Called when the `ConfigurableApplicationContext` has been loaded with bean definitions
but not yet refreshed.
Subclasses may override this method to perform custom logic after context loading.

### Example Usage
<pre>{@code

#### `started`

```java
public void started(ConfigurableApplicationContext context)
```

Called when the application context has been refreshed and started.
Subclasses may override this method to perform custom logic after the context is started.

### Example Usage
<pre>{@code

#### `running`

```java
public void running(ConfigurableApplicationContext context)
```

Called when the application is fully running.
Subclasses may override this method to perform custom logic when the application is ready.

### Example Usage
<pre>{@code

#### `failed`

```java
public void failed(ConfigurableApplicationContext context, Throwable exception)
```

Called when the application has failed to start.
Subclasses may override this method to handle startup failures.

### Example Usage
<pre>{@code

#### `getSpringApplication`

```java
public final SpringApplication getSpringApplication()
```

Return the underlying `SpringApplication` instance.

### Example Usage
<pre>`SpringApplication app = listener.getSpringApplication();
  Class mainClass = app.getMainApplicationClass();
`</pre>

#### `getArgs`

```java
public final String[] getArgs()
```

Return the command line arguments passed to the application.

### Example Usage
<pre>`String[] args = listener.getArgs();
  for (String arg : args) {
      System.out.println("Argument: " + arg);
  `
}</pre>

#### `setOrder`

```java
public final void setOrder(int order)
```

Set the order of this listener. Lower values have higher priority.

### Example Usage
<pre>`listener.setOrder(Ordered.HIGHEST_PRECEDENCE);
`</pre>

#### `getOrder`

```java
public final int getOrder()
```

Return the order of this listener. Lower values have higher priority.

### Example Usage
<pre>`int order = listener.getOrder();
  System.out.println("Listener order: " + order);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
