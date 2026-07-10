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

#### `description`

```java
ReactiveDiscoveryClient reactiveClient = new SimpleReactiveDiscoveryClient(properties);
DiscoveryClient adapter = new ReactiveDiscoveryClientAdapter(reactiveClient);
List<String> services = adapter.getServices();
```

```java
String desc = adapter.description();
```

#### `getInstances`

```java
List<ServiceInstance> instances = adapter.getInstances("test-service");
```

#### `getServices`

```java
List<String> services = adapter.getServices();
```

#### `probe`

```java
adapter.probe();
```

#### `getOrder`

```java
int order = adapter.getOrder();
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
| `getInstances` | Returns a blocking list of `ServiceInstance` objects for the given service ID |
| `getServices` | Returns a blocking list of service names by collecting results from the |
| `probe` | Delegates to the underlying `ReactiveDiscoveryClient#probe()` method to |
| `getOrder` | Returns the order value from the underlying `ReactiveDiscoveryClient`. |

### Method Details

#### `description`

```java
public String description()
```

Create a new `ReactiveDiscoveryClientAdapter` that wraps the given
`ReactiveDiscoveryClient` as a blocking `DiscoveryClient`.

### Example Usage
<pre>`ReactiveDiscoveryClient reactiveClient = new SimpleReactiveDiscoveryClient(properties);
DiscoveryClient adapter = new ReactiveDiscoveryClientAdapter(reactiveClient);
List services = adapter.getServices();
`</pre>

#### `getInstances`

```java
public List<ServiceInstance> getInstances(String serviceId)
```

Returns a blocking list of `ServiceInstance` objects for the given service ID
by collecting results from the underlying `ReactiveDiscoveryClient`.

### Example Usage
<pre>`List instances = adapter.getInstances("test-service");
`</pre>

#### `getServices`

```java
public List<String> getServices()
```

Returns a blocking list of service names by collecting results from the
underlying `ReactiveDiscoveryClient`.

### Example Usage
<pre>`List services = adapter.getServices();
`</pre>

#### `probe`

```java
public void probe()
```

Delegates to the underlying `ReactiveDiscoveryClient#probe()` method to
verify the discovery client is operational.

### Example Usage
<pre>`adapter.probe();
`</pre>

#### `getOrder`

```java
public int getOrder()
```

Returns the order value from the underlying `ReactiveDiscoveryClient`.

### Example Usage
<pre>`int order = adapter.getOrder();
`</pre>

## See Also

- `DiscoveryClient`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
