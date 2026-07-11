# DecoratedFeignComponent

**Type:** `Class` | **Module:** `microsphere-spring-cloud-openfeign` | **Package:** `io.microsphere.spring.cloud.openfeign.components` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedFeignComponent.java`](https://github.com/microsphere-projects/microsphere-spring-cloud/blob/main/microsphere-spring-cloud-openfeign/src/main/java/io/microsphere/spring/cloud/openfeign/components/DecoratedFeignComponent.java)

## Overview

`DecoratedFeignComponent` is a class in the `io.microsphere.spring.cloud.openfeign.components` package of the `microsphere-spring-cloud-openfeign` module.

### Declaration

```java
public abstract class DecoratedFeignComponent<T> implements Refreshable
```

**Author:** 韩超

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

### Method Examples

#### `delegate`

```java
// Typically invoked via a subclass constructor
super(contextId, contextFactory, clientProperties, delegate);
```

```java
T component = decoratedFeignComponent.delegate();
```

#### `loadInstanceFromContextFactory`

```java
Decoder decoder = decoratedFeignComponent.loadInstanceFromContextFactory("my-client", Decoder.class);
```

#### `contextId`

```java
String id = decoratedFeignComponent.contextId();
```

#### `refresh`

```java
decoratedFeignComponent.refresh();
```

#### `getDefaultConfiguration`

```java
Class<? extends T> type = decoratedFeignComponent.componentType();
```

```java
FeignClientConfiguration defaultConfig = decoratedFeignComponent.getDefaultConfiguration();
```

#### `getCurrentConfiguration`

```java
FeignClientConfiguration currentConfig = decoratedFeignComponent.getCurrentConfiguration();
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
import io.microsphere.spring.cloud.openfeign.components.DecoratedFeignComponent;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `delegate` | Constructs a `DecoratedFeignComponent` wrapping the given delegate. |
| `loadInstanceFromContextFactory` | Loads a component instance of the given type from the `NamedContextFactory`, |
| `contextId` | Returns the Feign client context ID associated with this decorated component. |
| `refresh` | Refreshes this component by clearing the delegate, causing the next call to |
| `getDefaultConfiguration` | Returns the Feign component type class used to resolve the delegate implementation. |
| `getCurrentConfiguration` | Returns the `FeignClientConfiguration` for the current Feign client context ID. |

### Method Details

#### `delegate`

```java
public T delegate()
```

Constructs a `DecoratedFeignComponent` wrapping the given delegate.

### Example Usage
<pre>`// Typically invoked via a subclass constructor
super(contextId, contextFactory, clientProperties, delegate);
`</pre>

#### `loadInstanceFromContextFactory`

```java
public <T> T loadInstanceFromContextFactory(String contextId, Class<T> componentType)
```

Loads a component instance of the given type from the `NamedContextFactory`,
falling back to direct instantiation if the bean is not available.

### Example Usage
<pre>`Decoder decoder = decoratedFeignComponent.loadInstanceFromContextFactory("my-client", Decoder.class);
`</pre>

#### `contextId`

```java
public String contextId()
```

Returns the Feign client context ID associated with this decorated component.

### Example Usage
<pre>`String id = decoratedFeignComponent.contextId();
`</pre>

#### `refresh`

```java
public void refresh()
```

Refreshes this component by clearing the delegate, causing the next call to
`#delegate()` to reload the instance from the context factory.

### Example Usage
<pre>`decoratedFeignComponent.refresh();
`</pre>

#### `getDefaultConfiguration`

```java
public FeignClientConfiguration getDefaultConfiguration()
```

Returns the Feign component type class used to resolve the delegate implementation.
Subclasses must implement this to return the appropriate configuration class.

### Example Usage
<pre>`Class type = decoratedFeignComponent.componentType();
`</pre>

#### `getCurrentConfiguration`

```java
public FeignClientConfiguration getCurrentConfiguration()
```

Returns the `FeignClientConfiguration` for the current Feign client context ID.

### Example Usage
<pre>`FeignClientConfiguration currentConfig = decoratedFeignComponent.getCurrentConfiguration();
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud).*
