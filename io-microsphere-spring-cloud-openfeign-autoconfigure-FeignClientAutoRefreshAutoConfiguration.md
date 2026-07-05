# FeignClientAutoRefreshAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.autoconfigure` | **Since:** `0.0.1`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autoconfigure/FeignClientAutoRefreshAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/autoconfigure/FeignClientAutoRefreshAutoConfiguration.java)

## Overview

The Auto-Configuration class for `EnableFeignAutoRefresh`

### Declaration

```java
public class FeignClientAutoRefreshAutoConfiguration
```

**Author:** 韩超

## Version Information

- **Introduced in:** `0.0.1`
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

#### `onApplicationReadyEvent`

```java
// Invoked automatically by the Spring event system on application ready
onApplicationReadyEvent(applicationReadyEvent);
```

#### `feignClientRegistry`

```java
// Automatically registered as a Spring bean
FeignComponentRegistry registry = feignClientRegistry(clientProperties, beanFactory);
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-cloud-openfeign</artifactId>
    <version>${microsphere-spring-cloud.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-cloud-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring-cloud#getting-started) guide.

### Import

```java
import io.microsphere.spring.cloud.openfeign.autoconfigure.FeignClientAutoRefreshAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onApplicationReadyEvent` | Handles the `ApplicationReadyEvent` to register the |
| `feignClientRegistry` | Make sure the FeignClientConfigurationChangedListener is registered after the ConfigurationPropertiesRebinder |

### Method Details

#### `onApplicationReadyEvent`

```java
public void onApplicationReadyEvent(ApplicationReadyEvent event)
```

Handles the `ApplicationReadyEvent` to register the
`FeignClientConfigurationChangedListener` after the application is fully initialized.

### Example Usage
<pre>`// Invoked automatically by the Spring event system on application ready
onApplicationReadyEvent(applicationReadyEvent);
`</pre>

#### `feignClientRegistry`

```java
public FeignComponentRegistry feignClientRegistry(FeignClientProperties clientProperties, BeanFactory beanFactory)
```

Make sure the FeignClientConfigurationChangedListener is registered after the ConfigurationPropertiesRebinder
/
registerFeignClientConfigurationChangedListener(event);
}

/**
Creates the `FeignComponentRegistry` bean that tracks decorated Feign components
and supports auto-refresh when configuration properties change.

### Example Usage
<pre>`// Automatically registered as a Spring bean
FeignComponentRegistry registry = feignClientRegistry(clientProperties, beanFactory);
`</pre>

## See Also

- `EnableFeignAutoRefresh`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
