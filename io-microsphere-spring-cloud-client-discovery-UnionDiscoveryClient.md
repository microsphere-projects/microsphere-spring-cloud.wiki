# UnionDiscoveryClient

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.discovery` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/discovery/UnionDiscoveryClient.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/discovery/UnionDiscoveryClient.java)

## Overview

The `DiscoveryClient` implementation for a union of the given `DiscoveryClient`

### Example Usage
<pre>`// Register UnionDiscoveryClient as a Spring bean, then retrieve merged service instances
UnionDiscoveryClient unionDiscoveryClient = applicationContext.getBean(UnionDiscoveryClient.class);
List instances = unionDiscoveryClient.getInstances("test");
List services = unionDiscoveryClient.getServices();
`</pre>

### Declaration

```java
public final class UnionDiscoveryClient implements DiscoveryClient, ApplicationContextAware, SmartInitializingSingleton, DisposableBean
```

**Author:** Mercy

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

```java
// Register UnionDiscoveryClient as a Spring bean, then retrieve merged service instances
UnionDiscoveryClient unionDiscoveryClient = applicationContext.getBean(UnionDiscoveryClient.class);
List<ServiceInstance> instances = unionDiscoveryClient.getInstances("test");
List<String> services = unionDiscoveryClient.getServices();
```

### Method Examples

#### `description`

```java
String desc = unionDiscoveryClient.description();
```

#### `getInstances`

```java
List<ServiceInstance> instances = unionDiscoveryClient.getInstances("test");
```

#### `getServices`

```java
List<String> services = unionDiscoveryClient.getServices();
```

#### `getDiscoveryClients`

```java
UnionDiscoveryClient unionClient = applicationContext.getBean(UnionDiscoveryClient.class);
List<DiscoveryClient> clients = unionClient.getDiscoveryClients();
clients.forEach(c -> System.out.println(c.description()));
```

#### `getOrder`

```java
int order = unionDiscoveryClient.getOrder();
```

#### `afterSingletonsInstantiated`

```java
// Automatically called by the Spring container after singleton initialization
unionDiscoveryClient.afterSingletonsInstantiated();
```

#### `destroy`

```java
// Automatically called by the Spring container on shutdown
unionDiscoveryClient.destroy();
```

#### `setApplicationContext`

```java
// Automatically called by the Spring container
unionDiscoveryClient.setApplicationContext(applicationContext);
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
import io.microsphere.spring.cloud.client.discovery.UnionDiscoveryClient;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `description` | Returns a human-readable description of this `DiscoveryClient`. |
| `getInstances` | Returns a merged list of `ServiceInstance` objects from all registered |
| `getServices` | Returns a deduplicated list of service names from all registered `DiscoveryClient` |
| `getDiscoveryClients` | Returns the sorted list of underlying `DiscoveryClient DiscoveryClients`, excluding |
| `getOrder` | Returns the order value of this client. This client uses `HIGHEST_PRECEDENCE` |
| `afterSingletonsInstantiated` | Callback invoked after all singleton beans have been instantiated. Eagerly initializes |
| `destroy` | Clears the cached list of `DiscoveryClient` instances when this bean is destroyed. |
| `setApplicationContext` | Sets the `ApplicationContext` used to look up `DiscoveryClient` beans. |

### Method Details

#### `description`

```java
public String description()
```

Returns a human-readable description of this `DiscoveryClient`.

### Example Usage
<pre>`String desc = unionDiscoveryClient.description();
`</pre>

#### `getInstances`

```java
public List<ServiceInstance> getInstances(String serviceId)
```

Returns a merged list of `ServiceInstance` objects from all registered
`DiscoveryClient` instances for the given service ID.

### Example Usage
<pre>`List instances = unionDiscoveryClient.getInstances("test");
`</pre>

#### `getServices`

```java
public List<String> getServices()
```

Returns a deduplicated list of service names from all registered `DiscoveryClient`
instances, preserving insertion order.

### Example Usage
<pre>`List services = unionDiscoveryClient.getServices();
`</pre>

#### `getDiscoveryClients`

```java
public List<DiscoveryClient> getDiscoveryClients()
```

Returns the sorted list of underlying `DiscoveryClient DiscoveryClients`, excluding
`CompositeDiscoveryClient` and this instance itself. The list is lazily initialized
from the `ApplicationContext` on first access and cached for subsequent calls.

### Example Usage
<pre>`UnionDiscoveryClient unionClient = applicationContext.getBean(UnionDiscoveryClient.class);
List clients = unionClient.getDiscoveryClients();
clients.forEach(c -> System.out.println(c.description()));
`</pre>

#### `getOrder`

```java
public int getOrder()
```

Returns the order value of this client. This client uses `HIGHEST_PRECEDENCE`
to ensure it takes priority over other `DiscoveryClient` implementations.

### Example Usage
<pre>`int order = unionDiscoveryClient.getOrder();
`</pre>

#### `afterSingletonsInstantiated`

```java
public void afterSingletonsInstantiated()
```

Callback invoked after all singleton beans have been instantiated. Eagerly initializes
the internal list of `DiscoveryClient` instances.

### Example Usage
<pre>`// Automatically called by the Spring container after singleton initialization
unionDiscoveryClient.afterSingletonsInstantiated();
`</pre>

#### `destroy`

```java
public void destroy()
```

Clears the cached list of `DiscoveryClient` instances when this bean is destroyed.

### Example Usage
<pre>`// Automatically called by the Spring container on shutdown
unionDiscoveryClient.destroy();
`</pre>

#### `setApplicationContext`

```java
public void setApplicationContext(ApplicationContext applicationContext)
```

Sets the `ApplicationContext` used to look up `DiscoveryClient` beans.

### Example Usage
<pre>`// Automatically called by the Spring container
unionDiscoveryClient.setApplicationContext(applicationContext);
`</pre>

## See Also

- `CompositeDiscoveryClient`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
