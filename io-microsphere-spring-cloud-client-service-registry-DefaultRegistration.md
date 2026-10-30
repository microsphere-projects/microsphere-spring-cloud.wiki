# DefaultRegistration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.service.registry` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/DefaultRegistration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/DefaultRegistration.java)

## Overview

Default `Registration` implementation for Spring Cloud service instances.



This class extends `DefaultServiceInstance` and implements the `Registration` interface,
providing a concrete registration mechanism for services in the Spring Cloud registry.

### Example Usage
<pre>`// Create a default service instance registration
Registration registration = new DefaultRegistration(
    "my-service",
    "localhost",
    8080,
    true,
    Map.of("version", "1.0.0")
);

// Use the registration to register the service
serviceRegistry.register(registration);
`</pre>

### Declaration

```java
public class DefaultRegistration extends DefaultServiceInstance implements Registration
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
// Create a default service instance registration
Registration registration = new DefaultRegistration(
    "my-service",
    "localhost",
    8080,
    true,
    Map.of("version", "1.0.0")
);

// Use the registration to register the service
serviceRegistry.register(registration);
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
import io.microsphere.spring.cloud.client.service.registry.DefaultRegistration;
```

## See Also

- `DefaultServiceInstance`
- `Registration`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
