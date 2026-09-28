# DiscoveryClientAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.discovery.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/discovery/autoconfigure/DiscoveryClientAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/discovery/autoconfigure/DiscoveryClientAutoConfiguration.java)

## Overview

`UnionDiscoveryClient` Auto-Configuration Class

### Declaration

```java
public class DiscoveryClientAutoConfiguration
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

### Method Examples

#### `unionDiscoveryClient`

```java
// Activated when microsphere.spring.cloud.client.discovery.mode=union
UnionDiscoveryClient client = applicationContext.getBean(UnionDiscoveryClient.class);
List<String> services = client.getServices();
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
import io.microsphere.spring.cloud.client.discovery.autoconfigure.DiscoveryClientAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `unionDiscoveryClient` | The property prefix of `DiscoveryClient` : "microsphere.spring.cloud.client.discovery." |

### Method Details

#### `unionDiscoveryClient`

```java
public UnionDiscoveryClient unionDiscoveryClient()
```

The property prefix of `DiscoveryClient` : "microsphere.spring.cloud.client.discovery."
/
public static final String DISCOVERY_CLIENT_PROPERTY_PREFIX = MICROSPHERE_SPRING_CLOUD_PROPERTY_NAME_PREFIX + "client.discovery.";

/**
The property name of mode : "mode"
/
public static final String MODE_PROPERTY_NAME = "mode";

/**
The `DiscoveryClient` "mode" for `UnionDiscoveryClient` : "union"
/
public static final String UNION_DISCOVERY_CLIENT_MODE = "union";

/**
The property name of DiscoveryClient mode : "microsphere.spring.cloud.client.discovery.mode"
/

## See Also

- `UnionDiscoveryClient`
- `CommonsClientAutoConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
