# ServiceInstancesChangedEvent

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.event`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/event/ServiceInstancesChangedEvent.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/event/ServiceInstancesChangedEvent.java)

## Overview

An event raised when the `ServiceInstance instances` of one service has been
changed.

### Declaration

```java
public class ServiceInstancesChangedEvent extends ApplicationEvent
```

**Author:** Mercy

## Version Information

- **Introduced in:** `0.2.17-SNAPSHOT` (current)
- **Current Project Version:** `0.2.17-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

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
import io.microsphere.spring.cloud.client.event.ServiceInstancesChangedEvent;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getServiceName` | Current event has been processed or not. Typically, Spring Event was based on sync |
| `getServiceInstances` |  |
| `processed` | Mark current event being processed. |
| `isProcessed` | Current event has been processed or not. |

### Method Details

#### `getServiceName`

```java
public String getServiceName()
```

Current event has been processed or not. Typically, Spring Event was based on sync
`ApplicationEventMulticaster`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
