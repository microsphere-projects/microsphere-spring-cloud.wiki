# Refreshable

**Type:** `Interface` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.components` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/Refreshable.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/Refreshable.java)

## Overview

A functional interface for components that support refresh/reload operations.



This interface represents objects that can refresh their state or reload their configuration,
commonly used in Feign client components that need to adapt to changing configurations.

### Example Usage
<pre>{@code
// Implement Refreshable for a component that needs refresh capability
public class MyFeignClient implements Refreshable {
    private Object currentConfig;

### Declaration

```java
public interface Refreshable
```

**Author:** 韩超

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

```java
// Implement Refreshable for a component that needs refresh capability
public class MyFeignClient implements Refreshable {
    private Object currentConfig;

    @Override
    public void refresh() {
        // Reload configuration from external source
        this.currentConfig = loadNewConfiguration();
    }
}

// Use refresh on any Refreshable component
MyFeignClient client = new MyFeignClient();
client.refresh(); // Trigger a reload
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
import io.microsphere.spring.cloud.openfeign.components.Refreshable;
```

## See Also

- `DecoratedFeignComponent`

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
