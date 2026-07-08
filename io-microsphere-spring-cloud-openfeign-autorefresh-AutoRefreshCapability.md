# AutoRefreshCapability

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.autorefresh` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autorefresh/AutoRefreshCapability.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autorefresh/AutoRefreshCapability.java)

## Overview

`AutoRefreshCapability` is a class in the `io.microsphere.spring.cloud.openfeign.autorefresh` package of the `microsphere-spring-cloud-openfeign` module.

### Declaration

```java
public class AutoRefreshCapability implements Capability, ApplicationContextAware
```

**Author:** 韩超

## Version Information

- **Introduced in:** `1.0.0`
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

#### `setApplicationContext`

```java
AutoRefreshCapability capability = new AutoRefreshCapability(
    clientProperties, contextFactory, componentRegistry);
```

```java
AutoRefreshCapability capability = new AutoRefreshCapability(props, factory, registry);
capability.setApplicationContext(applicationContext);
```

#### `enrich`

```java
Retryer original = new Retryer.Default();
Retryer enriched = capability.enrich(original);
```

#### `enrich`

```java
Contract original = new Contract.Default();
Contract enriched = capability.enrich(original);
```

#### `enrich`

```java
Decoder original = new Decoder.Default();
Decoder enriched = capability.enrich(original);
```

#### `enrich`

```java
Encoder original = new Encoder.Default();
Encoder enriched = capability.enrich(original);
```

#### `enrich`

```java
ErrorDecoder original = new ErrorDecoder.Default();
ErrorDecoder enriched = capability.enrich(original);
```

#### `enrich`

```java
RequestInterceptor original = template -> template.header("X-Custom", "value");
RequestInterceptor enriched = capability.enrich(original);
```

#### `enrich`

```java
QueryMapEncoder original = new QueryMapEncoder.Default();
QueryMapEncoder enriched = capability.enrich(original);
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
import io.microsphere.spring.cloud.openfeign.autorefresh.AutoRefreshCapability;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setApplicationContext` | Constructs an `AutoRefreshCapability` with the required dependencies. |
| `enrich` | Enriches the given `Retryer` by wrapping it in a `DecoratedRetryer` |
| `enrich` | Enriches the given `Contract` by wrapping it in a `DecoratedContract` |
| `enrich` | Enriches the given `Decoder` by wrapping it in a `DecoratedDecoder` |
| `enrich` | Enriches the given `Encoder` by wrapping it in a `DecoratedEncoder` |
| `enrich` | Enriches the given `ErrorDecoder` by wrapping it in a `DecoratedErrorDecoder` |
| `enrich` | Enriches the given `RequestInterceptor` by registering it in the |
| `enrich` | Enriches the given `QueryMapEncoder` by wrapping it in a `DecoratedQueryMapEncoder` |

### Method Details

#### `setApplicationContext`

```java
public void setApplicationContext(ApplicationContext applicationContext)
```

Constructs an `AutoRefreshCapability` with the required dependencies.

### Example Usage
<pre>`AutoRefreshCapability capability = new AutoRefreshCapability(
    clientProperties, contextFactory, componentRegistry);
`</pre>

#### `enrich`

```java
public Retryer enrich(Retryer retryer)
```

Enriches the given `Retryer` by wrapping it in a `DecoratedRetryer`
that supports auto-refresh on configuration changes.

### Example Usage
<pre>`Retryer original = new Retryer.Default();
Retryer enriched = capability.enrich(original);
`</pre>

#### `enrich`

```java
public Contract enrich(Contract contract)
```

Enriches the given `Contract` by wrapping it in a `DecoratedContract`
that supports auto-refresh on configuration changes.

### Example Usage
<pre>`Contract original = new Contract.Default();
Contract enriched = capability.enrich(original);
`</pre>

#### `enrich`

```java
public Decoder enrich(Decoder decoder)
```

Enriches the given `Decoder` by wrapping it in a `DecoratedDecoder`
that supports auto-refresh on configuration changes.

### Example Usage
<pre>`Decoder original = new Decoder.Default();
Decoder enriched = capability.enrich(original);
`</pre>

#### `enrich`

```java
public Encoder enrich(Encoder encoder)
```

Enriches the given `Encoder` by wrapping it in a `DecoratedEncoder`
that supports auto-refresh on configuration changes.

### Example Usage
<pre>`Encoder original = new Encoder.Default();
Encoder enriched = capability.enrich(original);
`</pre>

#### `enrich`

```java
public ErrorDecoder enrich(ErrorDecoder decoder)
```

Enriches the given `ErrorDecoder` by wrapping it in a `DecoratedErrorDecoder`
that supports auto-refresh on configuration changes.

### Example Usage
<pre>`ErrorDecoder original = new ErrorDecoder.Default();
ErrorDecoder enriched = capability.enrich(original);
`</pre>

#### `enrich`

```java
public RequestInterceptor enrich(RequestInterceptor requestInterceptor)
```

Enriches the given `RequestInterceptor` by registering it in the
`FeignComponentRegistry` as part of a `io.microsphere.spring.cloud.openfeign.components.CompositedRequestInterceptor`.

### Example Usage
<pre>`RequestInterceptor original = template -> template.header("X-Custom", "value");
RequestInterceptor enriched = capability.enrich(original);
`</pre>

#### `enrich`

```java
public QueryMapEncoder enrich(QueryMapEncoder queryMapEncoder)
```

Enriches the given `QueryMapEncoder` by wrapping it in a `DecoratedQueryMapEncoder`
that supports auto-refresh on configuration changes.

### Example Usage
<pre>`QueryMapEncoder original = new QueryMapEncoder.Default();
QueryMapEncoder enriched = capability.enrich(original);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
