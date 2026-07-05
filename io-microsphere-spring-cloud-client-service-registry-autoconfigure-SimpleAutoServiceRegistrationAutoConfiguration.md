# SimpleAutoServiceRegistrationAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.service.registry.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/autoconfigure/SimpleAutoServiceRegistrationAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/autoconfigure/SimpleAutoServiceRegistrationAutoConfiguration.java)

## Overview

Auto-Configuration class for `SimpleAutoServiceRegistration`

### Declaration

```java
public class SimpleAutoServiceRegistrationAutoConfiguration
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

#### `registration`

```java
// Auto-configured via Spring Boot; the bean is available for injection:
@Autowired
Registration registration;
String serviceId = registration.getServiceId();
```

#### `serviceRegistry`

```java
// Auto-configured when no other ServiceRegistry bean is present:
@Autowired
ServiceRegistry<Registration> serviceRegistry;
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
import io.microsphere.spring.cloud.client.service.registry.autoconfigure.SimpleAutoServiceRegistrationAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registration` | The property name prefix : "microsphere.spring.cloud.service-registry.auto-registration.simple." |
| `serviceRegistry` | Creates an `InMemoryServiceRegistry` bean as the default `ServiceRegistry` implementation. |

### Method Details

#### `registration`

```java
public Registration registration(
            @Value("${spring.application.name:default}")
```

The property name prefix : "microsphere.spring.cloud.service-registry.auto-registration.simple."
/
public static final String PROPERTY_NAME_PREFIX = MICROSPHERE_SPRING_CLOUD_PROPERTY_NAME_PREFIX + "service-registry.auto-registration.simple.";

/**
The property name : "microsphere.spring.cloud.service-registry.auto-registration.simple.enabled"
/

#### `serviceRegistry`

```java
public ServiceRegistry<Registration> serviceRegistry()
```

Creates an `InMemoryServiceRegistry` bean as the default `ServiceRegistry` implementation.

### Example Usage
<pre>{@code
// Auto-configured when no other ServiceRegistry bean is present:

## See Also

- `SimpleAutoServiceRegistration`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
