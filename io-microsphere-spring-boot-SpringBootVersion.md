# SpringBootVersion

**Type:** `Enum` | **Module:** `microsphere-spring-boot-core` | **Package:** `io.microsphere.spring.boot` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/SpringBootVersion.java`](https://github.com/microsphere-projects/microsphere-spring-boot/blob/main/microsphere-spring-boot-core/src/main/java/io/microsphere/spring/boot/SpringBootVersion.java)

## Overview

The enumeration for the released Spring Boot versions since 3.0

### Declaration

```java
public enum SpringBootVersion
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.35-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getVersion`

```java
SpringBootVersion current = SpringBootVersion.CURRENT;
  System.out.println("Current version: " + current.getVersion());
```

```java
Version v = of("3.0.0");
  SpringBootVersion springBootVersion = new SpringBootVersion(v);
  System.out.println("Version: " + springBootVersion.getVersion());
```

```java
Version v1 = SpringBootVersion.resolveVersion("SPRING_BOOT_3_0_0"); // 3.0.0
  Version v2 = SpringBootVersion.resolveVersion("SPRING_BOOT_3_1_2"); // 3.1.2
```

```java
SpringBootVersion version = SpringBootVersion.SPRING_BOOT_3_0_0;
  Version v = version.getVersion();
  System.out.println("Major: " + v.getMajor()); // 3
  System.out.println("Minor: " + v.getMinor()); // 0
  System.out.println("Patch: " + v.getPatch()); // 0
```

#### `getMajor`

```java
SpringBootVersion v = SpringBootVersion.SPRING_BOOT_3_2_1;
  int major = v.getMajor(); // returns 3
  if (major >= 3) {
      // Use Spring Boot 3+ features
  }
```

#### `getMinor`

```java
SpringBootVersion v = SpringBootVersion.SPRING_BOOT_3_2_1;
  int minor = v.getMinor(); // returns 2
```

#### `getPatch`

```java
SpringBootVersion v = SpringBootVersion.SPRING_BOOT_3_2_1;
  int patch = v.getPatch(); // returns 1
```

#### `gt`

```java
SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_1_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_0_0;
  boolean result = v1.gt(v2); // true, 3.1.0 > 3.0.0
```

#### `isGreaterThan`

```java
SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_2_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_2_0;
  boolean isGreaterThan = v1.isGreaterThan(v2); // false, 3.2.0 is not greater than 3.2.0
```

#### `ge`

```java
SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_1_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_0_0;
  boolean result = v1.ge(v2); // true, 3.1.0 >= 3.0.0
  boolean sameResult = v1.ge(v1); // true, 3.1.0 >= 3.1.0
```

#### `isGreaterOrEqual`

```java
SpringBootVersion current = SpringBootVersion.CURRENT;
  boolean supportsNewFeatures = current.isGreaterOrEqual(SpringBootVersion.SPRING_BOOT_3_0_0);
```

#### `lt`

```java
SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_0_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_1_0;
  boolean result = v1.lt(v2); // true, 3.0.0 < 3.1.0
```

#### `isLessThan`

```java
SpringBootVersion oldVersion = SpringBootVersion.SPRING_BOOT_3_0_0;
  boolean isOld = oldVersion.isLessThan(SpringBootVersion.SPRING_BOOT_3_1_0); // true
```

#### `le`

```java
SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_0_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_1_0;
  boolean result1 = v1.le(v2); // true, 3.0.0 <= 3.1.0
  boolean result2 = v1.le(v1); // true, 3.0.0 <= 3.0.0
```

#### `isLessOrEqual`

```java
SpringBootVersion requiredMin = SpringBootVersion.SPRING_BOOT_3_0_0;
  boolean meetsMinimum = SpringBootVersion.CURRENT.le(requiredMin);
```

#### `eq`

```java
SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_0_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_0_0;
  boolean result = v1.eq(v2); // true, both are 3.0.0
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
import io.microsphere.spring.boot.SpringBootVersion;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getVersion` | Creates a new instance of `SpringBootVersion` with the resolved version from enumeration name. |
| `getMajor` | Returns the major version number (e.g., 3 for version 3.0.0). |
| `getMinor` | Returns the minor version number (e.g., 2 for version 3.2.1). |
| `getPatch` | Returns the patch/fix version number (e.g., 1 for version 3.2.1). |
| `gt` | Checks if this version is greater than the given version using strict comparison (> operator). |
| `isGreaterThan` | Checks if this version is greater than the given version using strict comparison (> operator). |
| `ge` | Checks if this version is greater than or equal to the given version using non-strict comparison (>= operator). |
| `isGreaterOrEqual` | Checks if this version is greater than or equal to the given version using non-strict comparison (>= operator). |
| `lt` | Checks if this version is less than the given version using strict comparison (< operator). |
| `isLessThan` | Checks if this version is less than the given version using strict comparison (< operator). |
| `le` | Checks if this version is less than or equal to the given version using non-strict comparison (<= operator). |
| `isLessOrEqual` | Checks if this version is less than or equal to the given version using non-strict comparison (<= operator). |
| `eq` | Checks if this version is equal to the given version using exact comparison (== operator). |

### Method Details

#### `getVersion`

```java
public Version getVersion()
```

Creates a new instance of `SpringBootVersion` with the resolved version from enumeration name.

### Example Usage
<pre>`SpringBootVersion current = SpringBootVersion.CURRENT;
  System.out.println("Current version: " + current.getVersion());
`</pre>
/
SpringBootVersion() {
this.version = resolveVersion(name());
}

/**
Creates a new instance of `SpringBootVersion` with the specified version.

### Example Usage
<pre>`Version v = of("3.0.0");
  SpringBootVersion springBootVersion = new SpringBootVersion(v);
  System.out.println("Version: " + springBootVersion.getVersion());
`</pre>

#### `getMajor`

```java
public int getMajor()
```

Returns the major version number (e.g., 3 for version 3.0.0).

### Example Usage
<pre>`SpringBootVersion v = SpringBootVersion.SPRING_BOOT_3_2_1;
  int major = v.getMajor(); // returns 3
  if (major >= 3) {
      // Use Spring Boot 3+ features
  `
}</pre>

#### `getMinor`

```java
public int getMinor()
```

Returns the minor version number (e.g., 2 for version 3.2.1).

### Example Usage
<pre>`SpringBootVersion v = SpringBootVersion.SPRING_BOOT_3_2_1;
  int minor = v.getMinor(); // returns 2
`</pre>

#### `getPatch`

```java
public int getPatch()
```

Returns the patch/fix version number (e.g., 1 for version 3.2.1).

### Example Usage
<pre>`SpringBootVersion v = SpringBootVersion.SPRING_BOOT_3_2_1;
  int patch = v.getPatch(); // returns 1
`</pre>

#### `gt`

```java
public boolean gt(SpringBootVersion that)
```

Checks if this version is greater than the given version using strict comparison (> operator).

### Example Usage
<pre>`SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_1_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_0_0;
  boolean result = v1.gt(v2); // true, 3.1.0 > 3.0.0
`</pre>

#### `isGreaterThan`

```java
public boolean isGreaterThan(SpringBootVersion that)
```

Checks if this version is greater than the given version using strict comparison (> operator).
This is an alias for `#gt(SpringBootVersion)`.

### Example Usage
<pre>`SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_2_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_2_0;
  boolean isGreaterThan = v1.isGreaterThan(v2); // false, 3.2.0 is not greater than 3.2.0
`</pre>

#### `ge`

```java
public boolean ge(SpringBootVersion that)
```

Checks if this version is greater than or equal to the given version using non-strict comparison (>= operator).

### Example Usage
<pre>`SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_1_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_0_0;
  boolean result = v1.ge(v2); // true, 3.1.0 >= 3.0.0
  boolean sameResult = v1.ge(v1); // true, 3.1.0 >= 3.1.0
`</pre>

#### `isGreaterOrEqual`

```java
public boolean isGreaterOrEqual(SpringBootVersion that)
```

Checks if this version is greater than or equal to the given version using non-strict comparison (>= operator).
This is an alias for `#ge(SpringBootVersion)`.

### Example Usage
<pre>`SpringBootVersion current = SpringBootVersion.CURRENT;
  boolean supportsNewFeatures = current.isGreaterOrEqual(SpringBootVersion.SPRING_BOOT_3_0_0);
`</pre>

#### `lt`

```java
public boolean lt(SpringBootVersion that)
```

Checks if this version is less than the given version using strict comparison (`SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_0_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_1_0;
  boolean result = v1.lt(v2); // true, 3.0.0

#### `isLessThan`

```java
public boolean isLessThan(SpringBootVersion that)
```

Checks if this version is less than the given version using strict comparison (`SpringBootVersion oldVersion = SpringBootVersion.SPRING_BOOT_3_0_0;
  boolean isOld = oldVersion.isLessThan(SpringBootVersion.SPRING_BOOT_3_1_0); // true
`</pre>

#### `le`

```java
public boolean le(SpringBootVersion that)
```

Checks if this version is less than or equal to the given version using non-strict comparison (`SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_0_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_1_0;
  boolean result1 = v1.le(v2); // true, 3.0.0

#### `isLessOrEqual`

```java
public boolean isLessOrEqual(SpringBootVersion that)
```

Checks if this version is less than or equal to the given version using non-strict comparison (`SpringBootVersion requiredMin = SpringBootVersion.SPRING_BOOT_3_0_0;
  boolean meetsMinimum = SpringBootVersion.CURRENT.le(requiredMin);
`</pre>

#### `eq`

```java
public boolean eq(SpringBootVersion that)
```

Checks if this version is equal to the given version using exact comparison (== operator).

### Example Usage
<pre>`SpringBootVersion v1 = SpringBootVersion.SPRING_BOOT_3_0_0;
  SpringBootVersion v2 = SpringBootVersion.SPRING_BOOT_3_0_0;
  boolean result = v1.eq(v2); // true, both are 3.0.0
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot).*
