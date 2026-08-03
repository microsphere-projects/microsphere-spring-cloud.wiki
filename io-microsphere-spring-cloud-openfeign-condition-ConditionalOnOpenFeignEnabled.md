# ConditionalOnOpenFeignEnabled

**Type:** `Annotation` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.condition`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/condition/ConditionalOnOpenFeignEnabled.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/condition/ConditionalOnOpenFeignEnabled.java)

## Overview

Indicates that a component is eligible for registration when OpenFeign is enabled.



This is a composed annotation that acts as a shortcut for
`@ConditionalOnProperty(name = "microsphere.spring.cloud.openfeign.enabled", matchIfMissing = true)`.

### Example Usage

#### Example 1: Conditionally enable a configuration class.
<pre>{@code

### Declaration

```java
public @interface ConditionalOnOpenFeignEnabled
```

## Version Information

- **Introduced in:** `0.2.25-SNAPSHOT` (current)
- **Current Project Version:** `0.2.25-SNAPSHOT`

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
@Configuration
@ConditionalOnOpenFeignEnabled
public class MyOpenFeignConfiguration {
    // Configuration beans
}
```

### Example 2

```java
@Bean
@ConditionalOnOpenFeignEnabled
public MyService myService() {
    return new MyService();
}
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
import io.microsphere.spring.cloud.openfeign.condition.ConditionalOnOpenFeignEnabled;
```

## See Also

- `ConditionalOnProperty`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
