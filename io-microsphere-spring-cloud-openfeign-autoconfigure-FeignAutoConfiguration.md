# FeignAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.autoconfigure` | **Since:** `0.0.1`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autoconfigure/FeignAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autoconfigure/FeignAutoConfiguration.java)

## Overview

The Auto-Configuration class for Spring Cloud OpenFeign

### Declaration

```java
public class FeignAutoConfiguration
```

**Author:** 韩超

## Version Information

- **Introduced in:** `0.0.1`
- **Current Project Version:** `0.2.9-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `addDefaultRequestInterceptorCustomizer`

```java
// Automatically registered as a Spring bean; customizes every Feign builder
FeignBuilderCustomizer customizer = addDefaultRequestInterceptorCustomizer();
```

#### `feignClientSpecificationPostProcessor`

```java
// Automatically registered as a Spring bean
FeignClientSpecificationPostProcessor processor = feignClientSpecificationPostProcessor();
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
import io.microsphere.spring.cloud.openfeign.autoconfigure.FeignAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `addDefaultRequestInterceptorCustomizer` | Creates a `FeignBuilderCustomizer` that adds the `NoOpRequestInterceptor` |
| `feignClientSpecificationPostProcessor` | Creates the `FeignClientSpecificationPostProcessor` bean that injects |

### Method Details

#### `addDefaultRequestInterceptorCustomizer`

```java
public FeignBuilderCustomizer addDefaultRequestInterceptorCustomizer()
```

Creates a `FeignBuilderCustomizer` that adds the `NoOpRequestInterceptor`
as a default request interceptor to every Feign client builder.



Example Usage:
<pre>`// Automatically registered as a Spring bean; customizes every Feign builder
FeignBuilderCustomizer customizer = addDefaultRequestInterceptorCustomizer();
`</pre>

#### `feignClientSpecificationPostProcessor`

```java
public FeignClientSpecificationPostProcessor feignClientSpecificationPostProcessor()
```

Creates the `FeignClientSpecificationPostProcessor` bean that injects
the `io.microsphere.spring.cloud.openfeign.autorefresh.AutoRefreshCapability`
into default Feign client specifications.



Example Usage:
<pre>`// Automatically registered as a Spring bean
FeignClientSpecificationPostProcessor processor = feignClientSpecificationPostProcessor();
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
