# FeignAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.autoconfigure`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autoconfigure/FeignAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autoconfigure/FeignAutoConfiguration.java)

## Overview

The Auto-Configuration class for Spring Cloud OpenFeign

### Declaration

```java
public class FeignAutoConfiguration
```

**Author:** 韩超

## Version Information

- **Introduced in:** `0.2.24-SNAPSHOT` (current)
- **Current Project Version:** `0.2.24-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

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
import io.microsphere.spring.cloud.openfeign.autoconfigure.FeignAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `addDefaultRequestInterceptorCustomizer` | Creates a `FeignBuilderCustomizer` that adds the `NoOpRequestInterceptor` |

### Method Details

#### `addDefaultRequestInterceptorCustomizer`

```java
public FeignBuilderCustomizer addDefaultRequestInterceptorCustomizer()
```

Creates a `FeignBuilderCustomizer` that adds the `NoOpRequestInterceptor`
as a default request interceptor to every Feign client builder.

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
