# ServiceRegistrationEndpoint

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.service.registry.endpoint` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/endpoint/ServiceRegistrationEndpoint.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/endpoint/ServiceRegistrationEndpoint.java)

## Overview

The `Endpoint @Endpoint` for Service Registration

### Declaration

```java
public class ServiceRegistrationEndpoint extends AbstractServiceRegistrationEndpoint
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.25-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `start`

```java
// Via actuator HTTP GET to /actuator/serviceRegistration
ServiceRegistrationEndpoint endpoint = context.getBean(ServiceRegistrationEndpoint.class);
Map<String, Object> metadata = endpoint.metadata();
String appName = (String) metadata.get("application-name");
```

```java
// Via actuator HTTP POST to /actuator/serviceRegistration
ServiceRegistrationEndpoint endpoint = context.getBean(ServiceRegistrationEndpoint.class);
boolean wasAlreadyRunning = endpoint.start();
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
import io.microsphere.spring.cloud.client.service.registry.endpoint.ServiceRegistrationEndpoint;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `start` | Returns metadata about the current service registration, including application name, |

### Method Details

#### `start`

```java
public boolean start()
```

Returns metadata about the current service registration, including application name,
registration details, port, status, and running state.
This is a read operation exposed via the `/actuator/serviceRegistration` endpoint.

### Example Usage
<pre>`// Via actuator HTTP GET to /actuator/serviceRegistration
ServiceRegistrationEndpoint endpoint = context.getBean(ServiceRegistrationEndpoint.class);
Map metadata = endpoint.metadata();
String appName = (String) metadata.get("application-name");
`</pre>

## See Also

- `AbstractAutoServiceRegistration`
- `Endpoint`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
