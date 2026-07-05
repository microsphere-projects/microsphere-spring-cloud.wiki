# ServiceDeregistrationEndpoint

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.service.registry.endpoint` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/endpoint/ServiceDeregistrationEndpoint.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/endpoint/ServiceDeregistrationEndpoint.java)

## Overview

The `Endpoint @Endpoint` for Service Deregistration

### Declaration

```java
public class ServiceDeregistrationEndpoint extends AbstractServiceRegistrationEndpoint
```

**Author:** Mercy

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

#### `stop`

```java
// Via actuator HTTP POST to /actuator/serviceDeregistration
ServiceDeregistrationEndpoint endpoint = context.getBean(ServiceDeregistrationEndpoint.class);
boolean wasRunning = endpoint.stop();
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
import io.microsphere.spring.cloud.client.service.registry.endpoint.ServiceDeregistrationEndpoint;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `stop` | Deregisters the service from the `ServiceRegistry` if it is currently running. |

### Method Details

#### `stop`

```java
public boolean stop()
```

Deregisters the service from the `ServiceRegistry` if it is currently running.
This is a write operation exposed via the `/actuator/serviceDeregistration` endpoint.

### Example Usage
<pre>`// Via actuator HTTP POST to /actuator/serviceDeregistration
ServiceDeregistrationEndpoint endpoint = context.getBean(ServiceDeregistrationEndpoint.class);
boolean wasRunning = endpoint.stop();
`</pre>

## See Also

- `AbstractAutoServiceRegistration`
- `Endpoint`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
