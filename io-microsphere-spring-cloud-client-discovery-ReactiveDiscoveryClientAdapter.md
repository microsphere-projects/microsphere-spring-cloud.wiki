# ReactiveDiscoveryClientAdapter

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.discovery` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/discovery/ReactiveDiscoveryClientAdapter.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/discovery/ReactiveDiscoveryClientAdapter.java)

## Overview

An adapter `DiscoveryClient` class based on `ReactiveDiscoveryClient`

### Declaration

```java
public class ReactiveDiscoveryClientAdapter implements DiscoveryClient
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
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

#### `description`

```java
ReactiveDiscoveryClient reactiveClient = new SimpleReactiveDiscoveryClient(properties);
DiscoveryClient adapter = new ReactiveDiscoveryClientAdapter(reactiveClient);
List<String> services = adapter.getServices();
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
import io.microsphere.spring.cloud.client.discovery.ReactiveDiscoveryClientAdapter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `description` | Create a new `ReactiveDiscoveryClientAdapter` that wraps the given |
| `getInstances` | {@inheritDoc} |
| `getServices` | {@inheritDoc} |
| `probe` | {@inheritDoc} |
| `getOrder` | {@inheritDoc} |

### Method Details

#### `description`

```java
public String description()
```

Create a new `ReactiveDiscoveryClientAdapter` that wraps the given
`ReactiveDiscoveryClient` as a blocking `DiscoveryClient`.



Example Usage:
<pre>`ReactiveDiscoveryClient reactiveClient = new SimpleReactiveDiscoveryClient(properties);
DiscoveryClient adapter = new ReactiveDiscoveryClientAdapter(reactiveClient);
List services = adapter.getServices();
`</pre>

#### `getInstances`

```java
public List<ServiceInstance> getInstances(String serviceId)
```

{@inheritDoc}


Delegates to `ReactiveDiscoveryClient#getInstances(String)` and collects the
reactive `Flux` result into a blocking `List`.

#### `getServices`

```java
public List<String> getServices()
```

{@inheritDoc}


Delegates to `ReactiveDiscoveryClient#getServices()` and collects the
reactive `Flux` result into a blocking `List`.

#### `probe`

```java
public void probe()
```

{@inheritDoc}


Delegates to `ReactiveDiscoveryClient#probe()`.

#### `getOrder`

```java
public int getOrder()
```

{@inheritDoc}


Delegates to `ReactiveDiscoveryClient#getOrder()`.

## See Also

- `DiscoveryClient`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
