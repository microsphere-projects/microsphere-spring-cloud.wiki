# FeignClientSpecificationPostProcessor

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.autoconfigure` | **Since:** `0.0.1`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autoconfigure/FeignClientSpecificationPostProcessor.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autoconfigure/FeignClientSpecificationPostProcessor.java)

## Overview

`BeanPostProcessor` for `FeignClientSpecification`

### Declaration

```java
public class FeignClientSpecificationPostProcessor implements BeanPostProcessor
```

**Author:** 韩超

## Version Information

- **Introduced in:** `0.0.1`
- **Current Project Version:** `0.2.5-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `postProcessAfterInitialization`

```java
// Invoked automatically by the Spring container during bean post-processing
Object processed = postProcessAfterInitialization(bean, "default.my-client");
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
import io.microsphere.spring.cloud.openfeign.autoconfigure.FeignClientSpecificationPostProcessor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `postProcessAfterInitialization` | Injects the `AutoRefreshCapability` into default `FeignClientSpecification` |

### Method Details

#### `postProcessAfterInitialization`

```java
public Object postProcessAfterInitialization(Object bean, String beanName)
```

Injects the `AutoRefreshCapability` into default `FeignClientSpecification`
beans after initialization.



Example Usage:
<pre>`// Invoked automatically by the Spring container during bean post-processing
Object processed = postProcessAfterInitialization(bean, "default.my-client");
`</pre>

## See Also

- `org.springframework.cloud.openfeign.FeignClientSpecification`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
