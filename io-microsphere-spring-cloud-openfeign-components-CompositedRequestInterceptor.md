# CompositedRequestInterceptor

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.components` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/CompositedRequestInterceptor.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/CompositedRequestInterceptor.java)

## Overview

`CompositedRequestInterceptor` is a class in the `io.microsphere.spring.cloud.openfeign.components` package of the `microsphere-spring-cloud-openfeign` module.

### Declaration

```java
public class CompositedRequestInterceptor implements RequestInterceptor, Refreshable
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

#### `getRequestInterceptors`

```java
CompositedRequestInterceptor interceptor =
    new CompositedRequestInterceptor("my-client", beanFactory);
```

```java
Set<RequestInterceptor> interceptors = compositedInterceptor.getRequestInterceptors();
```

#### `apply`

```java
RequestTemplate template = new RequestTemplate();
compositedInterceptor.apply(template);
```

#### `addRequestInterceptor`

```java
boolean wasFirst = compositedInterceptor.addRequestInterceptor(
    template -> template.header("Authorization", "Bearer token"));
```

#### `refresh`

```java
compositedInterceptor.refresh();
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
import io.microsphere.spring.cloud.openfeign.components.CompositedRequestInterceptor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getRequestInterceptors` | Constructs a `CompositedRequestInterceptor` for the specified Feign client context. |
| `apply` | Applies all registered `RequestInterceptor` instances to the given |
| `addRequestInterceptor` | Adds a `RequestInterceptor` to this composite. Returns `true` if this |
| `refresh` | Refreshes the set of `RequestInterceptor` instances by re-reading the |

### Method Details

#### `getRequestInterceptors`

```java
public Set<RequestInterceptor> getRequestInterceptors()
```

Constructs a `CompositedRequestInterceptor` for the specified Feign client context.

### Example Usage
<pre>`CompositedRequestInterceptor interceptor =
    new CompositedRequestInterceptor("my-client", beanFactory);
`</pre>

#### `apply`

```java
public void apply(RequestTemplate template)
```

Applies all registered `RequestInterceptor` instances to the given
`RequestTemplate` in order.
### Example Usage
<pre>`RequestTemplate template = new RequestTemplate();
compositedInterceptor.apply(template);
`</pre>

#### `addRequestInterceptor`

```java
public boolean addRequestInterceptor(RequestInterceptor requestInterceptor)
```

Adds a `RequestInterceptor` to this composite. Returns `true` if this
is the first interceptor added (i.e., the composite was previously empty).

### Example Usage
<pre>`boolean wasFirst = compositedInterceptor.addRequestInterceptor(
    template -> template.header("Authorization", "Bearer token"));
`</pre>

#### `refresh`

```java
public void refresh()
```

Refreshes the set of `RequestInterceptor` instances by re-reading the
`FeignClientProperties` configuration for request interceptors, default
headers, and default query parameters.

### Example Usage
<pre>`compositedInterceptor.refresh();
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
