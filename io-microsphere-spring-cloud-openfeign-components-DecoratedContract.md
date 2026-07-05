# DecoratedContract

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.components` | **Since:** `0.0.1`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedContract.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedContract.java)

## Overview

`DecoratedContract` is a class in the `io.microsphere.spring.cloud.openfeign.components` package of the `microsphere-spring-cloud-openfeign` module.

### Declaration

```java
public class DecoratedContract extends DecoratedFeignComponent<Contract> implements Contract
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

#### `parseAndValidateMetadata`

```java
DecoratedContract contract = new DecoratedContract(
    "my-client", contextFactory, clientProperties, new Contract.Default());
```

```java
Class<? extends Contract> type = decoratedContract.componentType();
```

```java
List<MethodMetadata> metadata = decoratedContract.parseAndValidateMetadata(MyFeignClient.class);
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
import io.microsphere.spring.cloud.openfeign.components.DecoratedContract;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `parseAndValidateMetadata` | Constructs a `DecoratedContract` wrapping the given `Contract` delegate. |

### Method Details

#### `parseAndValidateMetadata`

```java
public List<MethodMetadata> parseAndValidateMetadata(Class<?> targetType)
```

Constructs a `DecoratedContract` wrapping the given `Contract` delegate.

### Example Usage
<pre>`DecoratedContract contract = new DecoratedContract(
    "my-client", contextFactory, clientProperties, new Contract.Default());
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
