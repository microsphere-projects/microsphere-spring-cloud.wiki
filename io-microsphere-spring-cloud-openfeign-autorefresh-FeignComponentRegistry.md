# FeignComponentRegistry

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.autorefresh` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autorefresh/FeignComponentRegistry.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autorefresh/FeignComponentRegistry.java)

## Overview

Feign Component Registry

### Declaration

```java
public class FeignComponentRegistry
```

**Author:** 韩超

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.27-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `register`

```java
Class<?> componentClass = FeignComponentRegistry.getComponentClass("retryer");
// returns Retryer.class
```

```java
String normalized = FeignComponentRegistry.normalizeConfig("requestInterceptors[0]");
// returns "request-interceptors"
```

```java
FeignComponentRegistry registry = new FeignComponentRegistry("default", beanFactory);
```

```java
List<Refreshable> components = List.of(decoratedContract, decoratedDecoder);
registry.register("my-client", components);
```

#### `register`

```java
registry.register("my-client", decoratedContract);
```

#### `registerRequestInterceptor`

```java
RequestInterceptor interceptor = template -> template.header("X-Custom", "value");
RequestInterceptor result = registry.registerRequestInterceptor("my-client", interceptor);
```

#### `refresh`

```java
registry.refresh("my-client", "retryer", "decoder");
```

#### `refresh`

```java
Set<String> changed = Set.of("my-client.retryer", "my-client.decoder");
registry.refresh("my-client", changed);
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
import io.microsphere.spring.cloud.openfeign.autorefresh.FeignComponentRegistry;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `register` | Returns the Feign component class corresponding to the given configuration key. |
| `register` | Registers a single `Refreshable` component for the specified Feign client. |
| `registerRequestInterceptor` | Registers a `RequestInterceptor` for the specified Feign client. Interceptors |
| `refresh` | Refreshes the Feign components for the specified client whose configurations have changed. |
| `refresh` | Refreshes the Feign components for the specified client based on a set of changed |

### Method Details

#### `register`

```java
public void register(String clientName, List<Refreshable> components)
```

Returns the Feign component class corresponding to the given configuration key.

### Example Usage
<pre>`Class componentClass = FeignComponentRegistry.getComponentClass("retryer");
// returns Retryer.class
`</pre>

#### `register`

```java
public void register(String clientName, Refreshable component)
```

Registers a single `Refreshable` component for the specified Feign client.

### Example Usage
<pre>`registry.register("my-client", decoratedContract);
`</pre>

#### `registerRequestInterceptor`

```java
public RequestInterceptor registerRequestInterceptor(String clientName, RequestInterceptor requestInterceptor)
```

Registers a `RequestInterceptor` for the specified Feign client. Interceptors
are collected into a `CompositedRequestInterceptor` per client.

### Example Usage
<pre>`RequestInterceptor interceptor = template -> template.header("X-Custom", "value");
RequestInterceptor result = registry.registerRequestInterceptor("my-client", interceptor);
`</pre>

#### `refresh`

```java
public void refresh(String clientName, String... changedConfigs)
```

Refreshes the Feign components for the specified client whose configurations have changed.

### Example Usage
<pre>`registry.refresh("my-client", "retryer", "decoder");
`</pre>

#### `refresh`

```java
public synchronized void refresh(String clientName, Set<String> changedConfigs)
```

Refreshes the Feign components for the specified client based on a set of changed
configuration keys. If the default client configuration changed, all registered
components are refreshed.

### Example Usage
<pre>`Set changed = Set.of("my-client.retryer", "my-client.decoder");
registry.refresh("my-client", changed);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
