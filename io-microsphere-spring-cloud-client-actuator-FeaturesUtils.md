# FeaturesUtils

**Type:** `Class` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.actuator` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/actuator/FeaturesUtils.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/actuator/FeaturesUtils.java)

## Overview

The `Utils utilities` class for Spring Cloud `HasFeatures features`

### Declaration

```java
public abstract class FeaturesUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.20-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getAbstractFeaturePropertyName`

```java
// For module name "jdbc"
String propertyName = getAbstractFeaturePropertyName("jdbc");
// Result: "microsphere.spring.cloud.features.abstract.jdbc"
```

#### `getNamedFeaturePropertyName`

```java
// For module name "web" and feature name "rest-template"
String propertyName = getNamedFeaturePropertyName("web", "rest-template");
// Result: "microsphere.spring.cloud.features.named.web.rest-template"
```

#### `getHasFeaturesBeanName`

```java
// For module name "jdbc"
String beanName = getHasFeaturesBeanName("jdbc");
// Result: "jdbc.features"
```

#### `getQualifierFeatureName`

```java
// For module name "web" and feature name "rest-template"
String qualifiedName = getQualifierFeatureName("web", "rest-template");
// Result: "microsphere.web.rest-template"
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
import io.microsphere.spring.cloud.client.actuator.FeaturesUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getAbstractFeaturePropertyName` | Gets the configuration property name for abstract features of the specified module. |
| `getNamedFeaturePropertyName` | Gets the configuration property name for a named feature of the specified module. |
| `getHasFeaturesBeanName` | Gets the bean name for `HasFeatures` of the specified module. |
| `getQualifierFeatureName` | Gets the qualified feature name for a named feature of the specified module. |

### Method Details

#### `getAbstractFeaturePropertyName`

```java
public static String getAbstractFeaturePropertyName(String moduleName)
```

Gets the configuration property name for abstract features of the specified module.
### Example Usage
<pre>`// For module name "jdbc"
String propertyName = getAbstractFeaturePropertyName("jdbc");
// Result: "microsphere.spring.cloud.features.abstract.jdbc"
`</pre>

#### `getNamedFeaturePropertyName`

```java
public static String getNamedFeaturePropertyName(String moduleName, String featureName)
```

Gets the configuration property name for a named feature of the specified module.
### Example Usage
<pre>`// For module name "web" and feature name "rest-template"
String propertyName = getNamedFeaturePropertyName("web", "rest-template");
// Result: "microsphere.spring.cloud.features.named.web.rest-template"
`</pre>

#### `getHasFeaturesBeanName`

```java
public static String getHasFeaturesBeanName(String moduleName)
```

Gets the bean name for `HasFeatures` of the specified module.
### Example Usage
<pre>`// For module name "jdbc"
String beanName = getHasFeaturesBeanName("jdbc");
// Result: "jdbc.features"
`</pre>

#### `getQualifierFeatureName`

```java
public static String getQualifierFeatureName(String moduleName, String featureName)
```

Gets the qualified feature name for a named feature of the specified module.
### Example Usage
<pre>`// For module name "web" and feature name "rest-template"
String qualifiedName = getQualifierFeatureName("web", "rest-template");
// Result: "microsphere.web.rest-template"
`</pre>

## See Also

- `HasFeatures`
- `Utils`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
