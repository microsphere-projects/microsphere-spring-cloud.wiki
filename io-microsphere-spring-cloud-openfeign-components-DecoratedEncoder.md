# DecoratedEncoder

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.components` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedEncoder.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedEncoder.java)

## Overview

`DecoratedEncoder` is a class in the `io.microsphere.spring.cloud.openfeign.components` package of the `microsphere-spring-cloud-openfeign` module.

### Declaration

```java
public class DecoratedEncoder extends DecoratedFeignComponent<Encoder> implements Encoder
```

**Author:** 韩超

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

#### `encode`

```java
DecoratedEncoder encoder = new DecoratedEncoder(
    "my-client", contextFactory, clientProperties, new Encoder.Default());
```

```java
Class<? extends Encoder> type = decoratedEncoder.componentType();
```

```java
decoratedEncoder.encode(myObject, MyObject.class, requestTemplate);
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
import io.microsphere.spring.cloud.openfeign.components.DecoratedEncoder;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `encode` | Constructs a `DecoratedEncoder` wrapping the given `Encoder` delegate. |

### Method Details

#### `encode`

```java
public void encode(Object object, Type bodyType, RequestTemplate template)
```

Constructs a `DecoratedEncoder` wrapping the given `Encoder` delegate.

### Example Usage
<pre>`DecoratedEncoder encoder = new DecoratedEncoder(
    "my-client", contextFactory, clientProperties, new Encoder.Default());
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
