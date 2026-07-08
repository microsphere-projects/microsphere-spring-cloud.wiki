# ConfigurationPropertyHasFeaturesAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.actuator.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/actuator/autoconfigure/ConfigurationPropertyHasFeaturesAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/actuator/autoconfigure/ConfigurationPropertyHasFeaturesAutoConfiguration.java)

## Overview

Auto-registrar for Spring Cloud Client Actuator's `HasFeatures` based on configuration properties.



This class scans configuration properties under the prefix `FeaturesConstants#PROPERTY_NAME_PREFIX` to
automatically register `HasFeatures` beans. It supports two types of feature definitions:

    - **Abstract Features:** Defined by listing feature classes directly under a module name.
    - **Named Features:** Defined by mapping a specific feature name to a feature class under a module name.


### Configuration Examples

#### 1. Abstract Features
<pre>`# Defines abstract features for the 'jdbc' module
microsphere.spring.cloud.features.abstract.jdbc=org.springframework.jdbc.core.JdbcTemplate,org.springframework.transaction.PlatformTransactionManager
`</pre>

#### 2. Named Features
<pre>`# Defines a named feature 'rest-template' for the 'web' module
microsphere.spring.cloud.features.named.web.rest-template=org.springframework.web.client.RestTemplate
`</pre>

### Resulting Beans
For each module found in the configuration, a `HasFeatures` bean is registered with the name format:
`HasFeatures.{module-name`} (e.g., `jdbc.features`, `web.features`).

### Declaration

```java
public class ConfigurationPropertyHasFeaturesAutoConfiguration implements BeanFactoryAware, BeanClassLoaderAware, InitializingBean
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

### Example 1

```java
# Defines abstract features for the 'jdbc' module
microsphere.spring.cloud.features.abstract.jdbc=org.springframework.jdbc.core.JdbcTemplate,org.springframework.transaction.PlatformTransactionManager
```

### Example 2

```java
# Defines a named feature 'rest-template' for the 'web' module
microsphere.spring.cloud.features.named.web.rest-template=org.springframework.web.client.RestTemplate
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
import io.microsphere.spring.cloud.client.actuator.autoconfigure.ConfigurationPropertyHasFeaturesAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setBeanClassLoader` |  |
| `setBeanFactory` |  |
| `afterPropertiesSet` |  |

## See Also

- `HasFeatures`
- `NamedFeature`
- `AutoRegistrationBean`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
