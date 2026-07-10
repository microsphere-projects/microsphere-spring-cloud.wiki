# DecoratedRetryer

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.components` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedRetryer.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedRetryer.java)

## Overview

`DecoratedRetryer` is a class in the `io.microsphere.spring.cloud.openfeign.components` package of the `microsphere-spring-cloud-openfeign` module.

### Declaration

```java
public class DecoratedRetryer extends DecoratedFeignComponent<Retryer> implements Retryer
```

**Author:** 韩超

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.23-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `continueOrPropagate`

```java
DecoratedRetryer retryer = new DecoratedRetryer(
    "my-client", contextFactory, clientProperties, new Retryer.Default());
```

```java
Class<? extends Retryer> type = decoratedRetryer.componentType();
```

```java
try {
    // Feign call
} catch (RetryableException e) {
    decoratedRetryer.continueOrPropagate(e);
}
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-cloud-openfeign</artifactId>
    <version>${microsphere-spring-cloud.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-cloud-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring-cloud#getting-started) guide.

### Import

```java
import io.microsphere.spring.cloud.openfeign.components.DecoratedRetryer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `continueOrPropagate` | Constructs a `DecoratedRetryer` wrapping the given `Retryer` delegate. |

### Method Details

#### `continueOrPropagate`

```java
public void continueOrPropagate(RetryableException e)
```

Constructs a `DecoratedRetryer` wrapping the given `Retryer` delegate.

### Example Usage
<pre>`DecoratedRetryer retryer = new DecoratedRetryer(
    "my-client", contextFactory, clientProperties, new Retryer.Default());
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
