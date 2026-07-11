# ConditionalOnOpenFeignAvailable

**Type:** `Annotation` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/condition/ConditionalOnOpenFeignAvailable.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/condition/ConditionalOnOpenFeignAvailable.java)

## Overview

`org.springframework.context.annotation.Conditional` that only matches when OpenFeign is enabled
and the Feign classes are available on the classpath.

### Example Usage
#### Example 1: Conditionally enable a configuration class.
<pre>{@code

### Declaration

```java
public @interface ConditionalOnOpenFeignAvailable
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.24-SNAPSHOT`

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
@ConditionalOnOpenFeignAvailable
public class MyOpenFeignConfiguration {
    // Configuration beans
}
```

### Example 2

```java
@Bean
@ConditionalOnOpenFeignAvailable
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
import io.microsphere.spring.cloud.openfeign.condition.ConditionalOnOpenFeignAvailable;
```

## See Also

- `ConditionalOnOpenFeignEnabled`
- `ConditionalOnClass`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
