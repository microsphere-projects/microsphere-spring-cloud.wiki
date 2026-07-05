# DecoratedErrorDecoder

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.components` | **Since:** `0.0.1`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedErrorDecoder.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedErrorDecoder.java)

## Overview

`DecoratedErrorDecoder` is a class in the `io.microsphere.spring.cloud.openfeign.components` package of the `microsphere-spring-cloud-openfeign` module.

### Declaration

```java
public class DecoratedErrorDecoder extends DecoratedFeignComponent<ErrorDecoder> implements ErrorDecoder
```

**Author:** 韩超

## Version Information

- **Introduced in:** `0.0.1`
- **Current Project Version:** `0.2.22-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `decode`

```java
DecoratedErrorDecoder decoder = new DecoratedErrorDecoder(
    "my-client", contextFactory, clientProperties, new ErrorDecoder.Default());
```

```java
Class<? extends ErrorDecoder> type = decoratedErrorDecoder.componentType();
```

```java
Exception ex = decoratedErrorDecoder.decode("MyClient#myMethod()", response);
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
import io.microsphere.spring.cloud.openfeign.components.DecoratedErrorDecoder;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `decode` | Constructs a `DecoratedErrorDecoder` wrapping the given `ErrorDecoder` delegate. |

### Method Details

#### `decode`

```java
public Exception decode(String methodKey, Response response)
```

Constructs a `DecoratedErrorDecoder` wrapping the given `ErrorDecoder` delegate.

### Example Usage
<pre>`DecoratedErrorDecoder decoder = new DecoratedErrorDecoder(
    "my-client", contextFactory, clientProperties, new ErrorDecoder.Default());
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
