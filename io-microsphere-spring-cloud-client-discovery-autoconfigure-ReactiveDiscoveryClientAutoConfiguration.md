# ReactiveDiscoveryClientAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.discovery.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/discovery/autoconfigure/ReactiveDiscoveryClientAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/discovery/autoconfigure/ReactiveDiscoveryClientAutoConfiguration.java)

## Overview

The Auto-Configuration class for `ReactiveDiscoveryClient`

### Declaration

```java
public class ReactiveDiscoveryClientAutoConfiguration
```

**Author:** Mercy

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

#### `reactiveDiscoveryClientAdapter`

```java
// Auto-configured when both reactive and blocking discovery are enabled
DiscoveryClient client = applicationContext.getBean(ReactiveDiscoveryClientAdapter.class);
List<String> services = client.getServices();
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-cloud-commons</artifactId>
    <version>${microsphere-spring-cloud.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-cloud-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring-cloud#getting-started) guide.

### Import

```java
import io.microsphere.spring.cloud.client.discovery.autoconfigure.ReactiveDiscoveryClientAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `reactiveDiscoveryClientAdapter` | Creates a `ReactiveDiscoveryClientAdapter` bean that adapts a |

### Method Details

#### `reactiveDiscoveryClientAdapter`

```java
public ReactiveDiscoveryClientAdapter reactiveDiscoveryClientAdapter(ReactiveDiscoveryClient reactiveDiscoveryClient)
```

Creates a `ReactiveDiscoveryClientAdapter` bean that adapts a
`ReactiveDiscoveryClient` to the blocking `org.springframework.cloud.client.discovery.DiscoveryClient` interface.

### Example Usage
<pre>`// Auto-configured when both reactive and blocking discovery are enabled
DiscoveryClient client = applicationContext.getBean(ReactiveDiscoveryClientAdapter.class);
List services = client.getServices();
`</pre>

## See Also

- `ReactiveDiscoveryClient`
- `DiscoveryClientAutoConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
