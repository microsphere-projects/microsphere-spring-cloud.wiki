# DecoratedDecoder

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.components` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedDecoder.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedDecoder.java)

## Overview

`DecoratedDecoder` is a class in the `io.microsphere.spring.cloud.openfeign.components` package of the `microsphere-spring-cloud-openfeign` module.

### Declaration

```java
public class DecoratedDecoder extends DecoratedFeignComponent<Decoder> implements Decoder
```

**Author:** 韩超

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

### Method Examples

#### `decode`

```java
DecoratedDecoder decoder = new DecoratedDecoder(
    "my-client", contextFactory, clientProperties, new Decoder.Default());
```

```java
Class<? extends Decoder> type = decoratedDecoder.componentType();
```

```java
Object result = decoratedDecoder.decode(response, String.class);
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
import io.microsphere.spring.cloud.openfeign.components.DecoratedDecoder;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `decode` | Constructs a `DecoratedDecoder` wrapping the given `Decoder` delegate. |

### Method Details

#### `decode`

```java
public Object decode(Response response, Type type)
```

Constructs a `DecoratedDecoder` wrapping the given `Decoder` delegate.

### Example Usage
<pre>`DecoratedDecoder decoder = new DecoratedDecoder(
    "my-client", contextFactory, clientProperties, new Decoder.Default());
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
