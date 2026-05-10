# BannedArtifactClassLoadingListener

**Type:** `Class` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot.classloading` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/classloading/BannedArtifactClassLoadingListener.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/classloading/BannedArtifactClassLoadingListener.java)

## Overview

`ApplicationStartingEvent` `ApplicationListener` that bans loading of artifact collision classes.
### Example Usage
#### Enable artifact banning via system property
<pre>`-Dmicrosphere.spring.boot.banned-artifacts.enabled=true
`</pre>

#### Register listener in Spring Boot application
<pre>`SpringApplication app = new SpringApplication(MyApplication.class);
app.addListeners(new BannedArtifactClassLoadingListener(app));
app.run(args);
`</pre>



When enabled, this listener will prevent loading of banned artifacts during application startup.

### Declaration

```java
public class BannedArtifactClassLoadingListener extends SpringApplicationRunListenerAdapter implements Ordered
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

### Example 1

```java
-Dmicrosphere.spring.boot.banned-artifacts.enabled=true
```

### Example 2

```java
SpringApplication app = new SpringApplication(MyApplication.class);
app.addListeners(new BannedArtifactClassLoadingListener(app));
app.run(args);
```

### Method Examples

#### `starting`

```java
SpringApplication app = new SpringApplication(MyApplication.class);
  BannedArtifactClassLoadingListener listener =
      new BannedArtifactClassLoadingListener(app, args);
```

```java
System.setProperty("microsphere.spring.boot.banned-artifacts.enabled", "true");
  BannedArtifactClassLoadingListener listener =
      new BannedArtifactClassLoadingListener(app, args);
  listener.starting(); // triggers artifact banning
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
import io.microsphere.spring.boot.classloading.BannedArtifactClassLoadingListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `starting` | Construct a new `BannedArtifactClassLoadingListener` with the given application and arguments. |

### Method Details

#### `starting`

```java
public void starting()
```

Construct a new `BannedArtifactClassLoadingListener` with the given application and arguments.
The listener is set to `Ordered#HIGHEST_PRECEDENCE` to execute as early as possible.

### Example Usage
<pre>`SpringApplication app = new SpringApplication(MyApplication.class);
  BannedArtifactClassLoadingListener listener =
      new BannedArtifactClassLoadingListener(app, args);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
