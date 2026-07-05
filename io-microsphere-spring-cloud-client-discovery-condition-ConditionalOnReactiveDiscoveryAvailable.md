# ConditionalOnReactiveDiscoveryAvailable

**Type:** `Annotation` | **Module:** `microsphere-spring-cloud-commons` | **Package:** `io.microsphere.spring.cloud.client.discovery.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/discovery/condition/ConditionalOnReactiveDiscoveryAvailable.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-commons/src/main/java/io/microsphere/spring/cloud/client/discovery/condition/ConditionalOnReactiveDiscoveryAvailable.java)

## Overview

`ConditionalOnReactiveDiscoveryEnabled` and `ConditionalOnClass` for Reactive Discovery Client.



This annotation can be used to conditionally enable a bean or configuration only when:

    - The Spring Cloud Discovery is enabled (`ConditionalOnDiscoveryEnabled`).
    - The Reactive Discovery is explicitly enabled (`ConditionalOnReactiveDiscoveryEnabled`).
    - The Reactive Discovery Client class is present on the classpath.


### Example Usage:
<pre>{@code

### Declaration

```java
public @interface ConditionalOnReactiveDiscoveryAvailable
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

```java
@Configuration
public class ReactiveDiscoveryConfig {

    @Bean
    @ConditionalOnReactiveDiscoveryAvailable
    public MyReactiveService myReactiveService(ReactiveDiscoveryClient client) {
        return new MyReactiveService(client);
    }
}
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
import io.microsphere.spring.cloud.client.discovery.condition.ConditionalOnReactiveDiscoveryAvailable;
```

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
