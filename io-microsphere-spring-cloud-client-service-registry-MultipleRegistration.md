# MultipleRegistration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.service.registry` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/MultipleRegistration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/service/registry/MultipleRegistration.java)

## Overview

The Delegating `Registration` for the multiple service registration

### Declaration

```java
public class MultipleRegistration implements Registration
```

**Author:** 韩超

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

#### `getInstanceId`

```java
DefaultRegistration registration = new DefaultRegistration();
registration.setServiceId("test-service");
MultipleRegistration multipleRegistration =
    new MultipleRegistration(List.of(registration));
```

```java
MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
String instanceId = multipleRegistration.getInstanceId();
```

#### `getServiceId`

```java
MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
String serviceId = multipleRegistration.getServiceId();
```

#### `getHost`

```java
MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
String host = multipleRegistration.getHost();
```

#### `getPort`

```java
MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
int port = multipleRegistration.getPort();
```

#### `isSecure`

```java
MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
boolean secure = multipleRegistration.isSecure();
```

#### `getUri`

```java
MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
URI uri = multipleRegistration.getUri();
```

#### `getDefaultRegistration`

```java
MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
Map<String, String> metadata = multipleRegistration.getMetadata();
```

```java
MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
Registration defaultReg = multipleRegistration.getDefaultRegistration();
```

#### `special`

```java
MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
DefaultRegistration specific = multipleRegistration.special(DefaultRegistration.class);
Registration self = multipleRegistration.special(Registration.class);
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
import io.microsphere.spring.cloud.client.service.registry.MultipleRegistration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getInstanceId` | Constructs a new `MultipleRegistration` from the given collection of |
| `getServiceId` | Returns the service ID from the default `Registration`. |
| `getHost` | Returns the host from the default `Registration`. |
| `getPort` | Returns the port from the default `Registration`. |
| `isSecure` | Returns whether the default `Registration` is secure. |
| `getUri` | Returns the `URI` from the default `Registration`. |
| `getDefaultRegistration` | Returns the aggregated `RegistrationMetaData` that synchronizes metadata |
| `special` | Retrieves a specific `Registration` by its class type. If the specified |

### Method Details

#### `getInstanceId`

```java
public String getInstanceId()
```

Constructs a new `MultipleRegistration` from the given collection of
`Registration` instances. The last registration in the collection becomes
the default registration.

### Example Usage
<pre>`DefaultRegistration registration = new DefaultRegistration();
registration.setServiceId("test-service");
MultipleRegistration multipleRegistration =
    new MultipleRegistration(List.of(registration));
`</pre>

#### `getServiceId`

```java
public String getServiceId()
```

Returns the service ID from the default `Registration`.

### Example Usage
<pre>`MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
String serviceId = multipleRegistration.getServiceId();
`</pre>

#### `getHost`

```java
public String getHost()
```

Returns the host from the default `Registration`.

### Example Usage
<pre>`MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
String host = multipleRegistration.getHost();
`</pre>

#### `getPort`

```java
public int getPort()
```

Returns the port from the default `Registration`.

### Example Usage
<pre>`MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
int port = multipleRegistration.getPort();
`</pre>

#### `isSecure`

```java
public boolean isSecure()
```

Returns whether the default `Registration` is secure.

### Example Usage
<pre>`MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
boolean secure = multipleRegistration.isSecure();
`</pre>

#### `getUri`

```java
public URI getUri()
```

Returns the `URI` from the default `Registration`.

### Example Usage
<pre>`MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
URI uri = multipleRegistration.getUri();
`</pre>

#### `getDefaultRegistration`

```java
public Registration getDefaultRegistration()
```

Returns the aggregated `RegistrationMetaData` that synchronizes metadata
across all underlying `Registration` instances.

### Example Usage
<pre>`MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
Map metadata = multipleRegistration.getMetadata();
`</pre>

#### `special`

```java
public <T extends Registration> T special(Class<T> specialClass)
```

Retrieves a specific `Registration` by its class type. If the specified
class is `Registration` itself, returns this `MultipleRegistration`.

### Example Usage
<pre>`MultipleRegistration multipleRegistration = new MultipleRegistration(registrations);
DefaultRegistration specific = multipleRegistration.special(DefaultRegistration.class);
Registration self = multipleRegistration.special(Registration.class);
`</pre>

## See Also

- `MultipleAutoServiceRegistration`
- `MultipleServiceRegistry`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
