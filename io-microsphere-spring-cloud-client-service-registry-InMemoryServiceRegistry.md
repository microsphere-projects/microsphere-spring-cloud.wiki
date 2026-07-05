# InMemoryServiceRegistry

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.service.registry` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/InMemoryServiceRegistry.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/InMemoryServiceRegistry.java)

## Overview

In-Memory `ServiceRegistry`

### Declaration

```java
public class InMemoryServiceRegistry implements ServiceRegistry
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

#### `register`

```java
InMemoryServiceRegistry registry = new InMemoryServiceRegistry();
Registration registration = createRegistration();
registry.register(registration);
```

#### `deregister`

```java
InMemoryServiceRegistry registry = new InMemoryServiceRegistry();
Registration registration = createRegistration();
registry.register(registration);
registry.deregister(registration);
```

#### `close`

```java
InMemoryServiceRegistry registry = new InMemoryServiceRegistry();
registry.register(registration);
registry.close();
```

#### `setStatus`

```java
InMemoryServiceRegistry registry = new InMemoryServiceRegistry();
registry.register(registration);
registry.setStatus(registration, "UP");
```

#### `getStatus`

```java
InMemoryServiceRegistry registry = new InMemoryServiceRegistry();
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
import io.microsphere.spring.cloud.client.service.registry.InMemoryServiceRegistry;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `register` | Registers the given `Registration` instance in the in-memory storage, |
| `deregister` | Removes the given `Registration` instance from the in-memory storage. |
| `close` | Closes this registry by clearing all stored `Registration` instances. |
| `setStatus` | Sets the status of the given `Registration` by storing it in |
| `getStatus` | Retrieves the status of the given `Registration` from its metadata. |

### Method Details

#### `register`

```java
public void register(Registration registration)
```

Registers the given `Registration` instance in the in-memory storage,
keyed by its instance ID.

### Example Usage
<pre>`InMemoryServiceRegistry registry = new InMemoryServiceRegistry();
Registration registration = createRegistration();
registry.register(registration);
`</pre>

#### `deregister`

```java
public void deregister(Registration registration)
```

Removes the given `Registration` instance from the in-memory storage.

### Example Usage
<pre>`InMemoryServiceRegistry registry = new InMemoryServiceRegistry();
Registration registration = createRegistration();
registry.register(registration);
registry.deregister(registration);
`</pre>

#### `close`

```java
public void close()
```

Closes this registry by clearing all stored `Registration` instances.

### Example Usage
<pre>`InMemoryServiceRegistry registry = new InMemoryServiceRegistry();
registry.register(registration);
registry.close();
`</pre>

#### `setStatus`

```java
public void setStatus(Registration registration, String status)
```

Sets the status of the given `Registration` by storing it in
the registration's metadata under the `_status_` key.

### Example Usage
<pre>`InMemoryServiceRegistry registry = new InMemoryServiceRegistry();
registry.register(registration);
registry.setStatus(registration, "UP");
`</pre>

#### `getStatus`

```java
public Object getStatus(Registration registration)
```

Retrieves the status of the given `Registration` from its metadata.

### Example Usage
<pre>`InMemoryServiceRegistry registry = new InMemoryServiceRegistry();
registry.register(registration);
registry.setStatus(registration, "UP");
Object status = registry.getStatus(registration); // "UP"
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
