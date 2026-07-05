# ServiceRegistryAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.service.registry.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/autoconfigure/ServiceRegistryAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/autoconfigure/ServiceRegistryAutoConfiguration.java)

## Overview

Auto-Configuration class for `ServiceRegistry ServiceRegistry`

### Declaration

```java
public class ServiceRegistryAutoConfiguration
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

#### `multipleRegistration`

```java
@Autowired
MultipleRegistration multipleRegistration;
// Access individual registrations from the composite
```

#### `multipleServiceRegistry`

```java
@Autowired
MultipleServiceRegistry multipleServiceRegistry;
// Register with all service registries at once
multipleServiceRegistry.register(registration);
```

#### `multipleAutoServiceRegistration`

```java
@Autowired
MultipleAutoServiceRegistration autoRegistration;
// Auto-registration is managed by the Spring lifecycle
boolean running = autoRegistration.isRunning();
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
import io.microsphere.spring.cloud.client.service.registry.autoconfigure.ServiceRegistryAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `multipleRegistration` | The configuration class of the multiple service registration |
| `multipleServiceRegistry` | Creates a primary `MultipleServiceRegistry` bean that delegates to all available |
| `multipleAutoServiceRegistration` | Creates a primary `MultipleAutoServiceRegistration` bean that manages auto-registration |

### Method Details

#### `multipleRegistration`

```java
public MultipleRegistration multipleRegistration(Collection<Registration> registrations)
```

The configuration class of the multiple service registration
/

#### `multipleServiceRegistry`

```java
public MultipleServiceRegistry multipleServiceRegistry(Map<String, ServiceRegistry> registriesMap)
```

Creates a primary `MultipleServiceRegistry` bean that delegates to all available
`ServiceRegistry` instances.

### Example Usage
<pre>{@code

#### `multipleAutoServiceRegistration`

```java
public MultipleAutoServiceRegistration multipleAutoServiceRegistration(MultipleRegistration multipleRegistration,
                                                                               MultipleServiceRegistry multipleServiceRegistry,
                                                                               AutoServiceRegistrationProperties properties)
```

Creates a primary `MultipleAutoServiceRegistration` bean that manages auto-registration
across multiple service registries.

### Example Usage
<pre>{@code

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
