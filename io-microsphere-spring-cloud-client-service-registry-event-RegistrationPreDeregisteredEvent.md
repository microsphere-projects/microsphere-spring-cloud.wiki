# RegistrationPreDeregisteredEvent

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.service.registry.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/event/RegistrationPreDeregisteredEvent.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/event/RegistrationPreDeregisteredEvent.java)

## Overview

The before-`ServiceRegistry#deregister(Registration) deregister` event.

### Declaration

```java
public class RegistrationPreDeregisteredEvent extends RegistrationEvent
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

#### `getType`

```java
ServiceRegistry<Registration> registry = ...;
Registration registration = ...;
RegistrationPreDeregisteredEvent event = new RegistrationPreDeregisteredEvent(registry, registration);
applicationContext.publishEvent(event);
```

```java
RegistrationPreDeregisteredEvent event = ...;
RegistrationEvent.Type type = event.getType();
// type == RegistrationEvent.Type.PRE_DEREGISTERED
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
import io.microsphere.spring.cloud.client.service.registry.event.RegistrationPreDeregisteredEvent;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getType` | Create a new `RegistrationPreDeregisteredEvent` indicating that a |

### Method Details

#### `getType`

```java
public Type getType()
```

Create a new `RegistrationPreDeregisteredEvent` indicating that a
`Registration` is about to be deregistered from the `ServiceRegistry`.

### Example Usage
<pre>`ServiceRegistry registry = ...;
Registration registration = ...;
RegistrationPreDeregisteredEvent event = new RegistrationPreDeregisteredEvent(registry, registration);
applicationContext.publishEvent(event);
`</pre>

## See Also

- `ServiceRegistry`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
