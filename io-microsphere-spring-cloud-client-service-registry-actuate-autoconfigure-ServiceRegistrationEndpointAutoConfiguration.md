# ServiceRegistrationEndpointAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.service.registry.actuate.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/actuate/autoconfigure/ServiceRegistrationEndpointAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/actuate/autoconfigure/ServiceRegistrationEndpointAutoConfiguration.java)

## Overview

Microsphere `Endpoint @Endpoints` Auto-Configuration for Service Registration

### Declaration

```java
public class ServiceRegistrationEndpointAutoConfiguration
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

#### `serviceRegistrationEndpoint`

```java
// The endpoint is auto-configured and accessible at /actuator/serviceRegistration
@Autowired
ServiceRegistrationEndpoint endpoint;
Map<String, Object> metadata = endpoint.metadata();
```

#### `serviceDeregistrationEndpoint`

```java
// The endpoint is auto-configured and accessible at /actuator/serviceDeregistration
@Autowired
ServiceDeregistrationEndpoint endpoint;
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
import io.microsphere.spring.cloud.client.service.registry.actuate.autoconfigure.ServiceRegistrationEndpointAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `serviceRegistrationEndpoint` | Creates a `ServiceRegistrationEndpoint` bean for managing service registration via actuator. |
| `serviceDeregistrationEndpoint` | Creates a `ServiceDeregistrationEndpoint` bean for managing service deregistration via actuator. |

### Method Details

#### `serviceRegistrationEndpoint`

```java
public ServiceRegistrationEndpoint serviceRegistrationEndpoint()
```

Creates a `ServiceRegistrationEndpoint` bean for managing service registration via actuator.

### Example Usage
<pre>{@code
// The endpoint is auto-configured and accessible at /actuator/serviceRegistration

#### `serviceDeregistrationEndpoint`

```java
public ServiceDeregistrationEndpoint serviceDeregistrationEndpoint()
```

Creates a `ServiceDeregistrationEndpoint` bean for managing service deregistration via actuator.

### Example Usage
<pre>{@code
// The endpoint is auto-configured and accessible at /actuator/serviceDeregistration

## See Also

- `Endpoint`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
