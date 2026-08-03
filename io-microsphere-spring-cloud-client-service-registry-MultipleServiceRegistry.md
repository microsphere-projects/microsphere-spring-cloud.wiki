# MultipleServiceRegistry

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.service.registry` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/MultipleServiceRegistry.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/MultipleServiceRegistry.java)

## Overview

The Delegating `ServiceRegistry` for the multiple service registration

### Declaration

```java
public class MultipleServiceRegistry implements ServiceRegistry<MultipleRegistration>
```

**Author:** 韩超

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

#### `register`

```java
ServiceRegistry<DefaultRegistration> simpleRegistry = new InMemoryServiceRegistry();
MultipleServiceRegistry registry =
    new MultipleServiceRegistry(Map.of("default", simpleRegistry));
```

```java
MultipleServiceRegistry registry = new MultipleServiceRegistry(registriesMap);
MultipleRegistration registration = new MultipleRegistration(registrations);
registry.register(registration);
```

#### `deregister`

```java
MultipleServiceRegistry registry = new MultipleServiceRegistry(registriesMap);
MultipleRegistration registration = new MultipleRegistration(registrations);
registry.register(registration);
registry.deregister(registration);
```

#### `close`

```java
MultipleServiceRegistry registry = new MultipleServiceRegistry(registriesMap);
registry.close();
```

#### `setStatus`

```java
MultipleServiceRegistry registry = new MultipleServiceRegistry(registriesMap);
registry.register(registration);
registry.setStatus(registration, "UP");
```

#### `getStatus`

```java
MultipleServiceRegistry registry = new MultipleServiceRegistry(registriesMap);
registry.register(registration);
registry.setStatus(registration, "UP");
Object status = registry.getStatus(registration); // "UP"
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
import io.microsphere.spring.cloud.client.service.registry.MultipleServiceRegistry;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `register` | Spring Bean Name -> Registration.class |
| `deregister` | Deregisters the given `MultipleRegistration` by delegating to each underlying |
| `close` | Closes all underlying `ServiceRegistry` instances. |
| `setStatus` | Sets the status of the given `MultipleRegistration` by delegating to each |
| `getStatus` | Retrieves the status of the given `MultipleRegistration` from the default |

### Method Details

#### `register`

```java
public void register(MultipleRegistration registration)
```

Spring Bean Name -> Registration.class
/
private final Map> beanNameToRegistrationTypesMap;

private ServiceRegistry defaultServiceRegistry;

private String defaultRegistrationBeanName;

/**
Constructs a new `MultipleServiceRegistry` from the given map of bean names
to `ServiceRegistry` instances. Each registry is mapped to its corresponding
`Registration` type.

### Example Usage
<pre>`ServiceRegistry simpleRegistry = new InMemoryServiceRegistry();
MultipleServiceRegistry registry =
    new MultipleServiceRegistry(Map.of("default", simpleRegistry));
`</pre>

#### `deregister`

```java
public void deregister(MultipleRegistration registration)
```

Deregisters the given `MultipleRegistration` by delegating to each underlying
`ServiceRegistry` with the corresponding specific `Registration`.

### Example Usage
<pre>`MultipleServiceRegistry registry = new MultipleServiceRegistry(registriesMap);
MultipleRegistration registration = new MultipleRegistration(registrations);
registry.register(registration);
registry.deregister(registration);
`</pre>

#### `close`

```java
public void close()
```

Closes all underlying `ServiceRegistry` instances.

### Example Usage
<pre>`MultipleServiceRegistry registry = new MultipleServiceRegistry(registriesMap);
registry.close();
`</pre>

#### `setStatus`

```java
public void setStatus(MultipleRegistration registration, String status)
```

Sets the status of the given `MultipleRegistration` by delegating to each
underlying `ServiceRegistry` with the corresponding specific `Registration`.

### Example Usage
<pre>`MultipleServiceRegistry registry = new MultipleServiceRegistry(registriesMap);
registry.register(registration);
registry.setStatus(registration, "UP");
`</pre>

#### `getStatus`

```java
public <T> T getStatus(MultipleRegistration registration)
```

Retrieves the status of the given `MultipleRegistration` from the default
`ServiceRegistry`.

### Example Usage
<pre>`MultipleServiceRegistry registry = new MultipleServiceRegistry(registriesMap);
registry.register(registration);
registry.setStatus(registration, "UP");
Object status = registry.getStatus(registration); // "UP"
`</pre>

## See Also

- `MultipleRegistration`
- `MultipleAutoServiceRegistration`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
