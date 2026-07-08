# Microsphere Spring Cloud - API Documentation

Welcome to the **Microsphere Spring Cloud** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.22-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud)

## Modules

### microsphere-spring-cloud-commons

**`io.microsphere.spring.cloud.client.actuator`**

- 📦 [FeaturesProperties](io-microsphere-spring-cloud-client-actuator-FeaturesProperties) - Class - Since 1.0.0
- 📦 [FeaturesUtils](io-microsphere-spring-cloud-client-actuator-FeaturesUtils) - Class - Since 1.0.0
- 📦 [NamedFeatureComparator](io-microsphere-spring-cloud-client-actuator-NamedFeatureComparator) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.actuator.autoconfigure`**

- 📦 [ConfigurationPropertyHasFeaturesAutoConfiguration](io-microsphere-spring-cloud-client-actuator-autoconfigure-ConfigurationPropertyHasFeaturesAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.actuator.constants`**

- 🔌 [FeaturesConstants](io-microsphere-spring-cloud-client-actuator-constants-FeaturesConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.cloud.client.condition`**

- 🏷️ [ConditionalOnFeaturesAvailable](io-microsphere-spring-cloud-client-condition-ConditionalOnFeaturesAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnFeaturesEnabled](io-microsphere-spring-cloud-client-condition-ConditionalOnFeaturesEnabled) - Annotation - Since 1.0.0

**`io.microsphere.spring.cloud.client.discovery`**

- 📦 [ReactiveDiscoveryClientAdapter](io-microsphere-spring-cloud-client-discovery-ReactiveDiscoveryClientAdapter) - Class - Since 1.0.0
- 📦 [UnionDiscoveryClient](io-microsphere-spring-cloud-client-discovery-UnionDiscoveryClient) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.discovery.autoconfigure`**

- 📦 [DiscoveryClientAutoConfiguration](io-microsphere-spring-cloud-client-discovery-autoconfigure-DiscoveryClientAutoConfiguration) - Class - Since 1.0.0
- 📦 [ReactiveDiscoveryClientAutoConfiguration](io-microsphere-spring-cloud-client-discovery-autoconfigure-ReactiveDiscoveryClientAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.discovery.condition`**

- 🏷️ [ConditionalOnBlockingDiscoveryAvailable](io-microsphere-spring-cloud-client-discovery-condition-ConditionalOnBlockingDiscoveryAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnReactiveDiscoveryAvailable](io-microsphere-spring-cloud-client-discovery-condition-ConditionalOnReactiveDiscoveryAvailable) - Annotation - Since 1.0.0

**`io.microsphere.spring.cloud.client.discovery.constants`**

- 🔌 [DiscoveryClientConstants](io-microsphere-spring-cloud-client-discovery-constants-DiscoveryClientConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.cloud.client.discovery.util`**

- 📦 [DiscoveryUtils](io-microsphere-spring-cloud-client-discovery-util-DiscoveryUtils) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.event`**

- 📦 [ServiceInstancesChangedEvent](io-microsphere-spring-cloud-client-event-ServiceInstancesChangedEvent) - Class

**`io.microsphere.spring.cloud.client.service.registry`**

- 📦 [DefaultRegistration](io-microsphere-spring-cloud-client-service-registry-DefaultRegistration) - Class - Since 1.0.0
- 📦 [InMemoryServiceRegistry](io-microsphere-spring-cloud-client-service-registry-InMemoryServiceRegistry) - Class - Since 1.0.0
- 📦 [MultipleAutoServiceRegistration](io-microsphere-spring-cloud-client-service-registry-MultipleAutoServiceRegistration) - Class - Since 1.0.0
- 📦 [MultipleRegistration](io-microsphere-spring-cloud-client-service-registry-MultipleRegistration) - Class - Since 1.0.0
- 📦 [MultipleServiceRegistry](io-microsphere-spring-cloud-client-service-registry-MultipleServiceRegistry) - Class - Since 1.0.0
- 🔌 [RegistrationCustomizer](io-microsphere-spring-cloud-client-service-registry-RegistrationCustomizer) - Interface - Since 1.0.0
- 📦 [RegistrationMetaData](io-microsphere-spring-cloud-client-service-registry-RegistrationMetaData) - Class - Since 1.0.0
- 📦 [SimpleAutoServiceRegistration](io-microsphere-spring-cloud-client-service-registry-SimpleAutoServiceRegistration) - Class - Since 1.0.0
- 📦 [SimpleServiceRegistry](io-microsphere-spring-cloud-client-service-registry-SimpleServiceRegistry) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.service.registry.actuate.autoconfigure`**

- 📦 [ServiceRegistrationEndpointAutoConfiguration](io-microsphere-spring-cloud-client-service-registry-actuate-autoconfigure-ServiceRegistrationEndpointAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.service.registry.aspect`**

- 📦 [EventPublishingRegistrationAspect](io-microsphere-spring-cloud-client-service-registry-aspect-EventPublishingRegistrationAspect) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.service.registry.autoconfigure`**

- 📦 [ServiceRegistryAutoConfiguration](io-microsphere-spring-cloud-client-service-registry-autoconfigure-ServiceRegistryAutoConfiguration) - Class - Since 1.0.0
- 📦 [SimpleAutoServiceRegistrationAutoConfiguration](io-microsphere-spring-cloud-client-service-registry-autoconfigure-SimpleAutoServiceRegistrationAutoConfiguration) - Class - Since 1.0.0
- 📦 [WebFluxServiceRegistryAutoConfiguration](io-microsphere-spring-cloud-client-service-registry-autoconfigure-WebFluxServiceRegistryAutoConfiguration) - Class - Since 1.0.0
- 📦 [WebMvcServiceRegistryAutoConfiguration](io-microsphere-spring-cloud-client-service-registry-autoconfigure-WebMvcServiceRegistryAutoConfiguration) - Class - Since 1.0.0
- 📦 [WebServiceRegistryAutoConfiguration](io-microsphere-spring-cloud-client-service-registry-autoconfigure-WebServiceRegistryAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.service.registry.condition`**

- 🏷️ [ConditionalOnAutoServiceRegistrationAvailable](io-microsphere-spring-cloud-client-service-registry-condition-ConditionalOnAutoServiceRegistrationAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnAutoServiceRegistrationEnabled](io-microsphere-spring-cloud-client-service-registry-condition-ConditionalOnAutoServiceRegistrationEnabled) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnMultipleRegistrationEnabled](io-microsphere-spring-cloud-client-service-registry-condition-ConditionalOnMultipleRegistrationEnabled) - Annotation - Since 1.0

**`io.microsphere.spring.cloud.client.service.registry.constants`**

- 🔌 [InstanceConstants](io-microsphere-spring-cloud-client-service-registry-constants-InstanceConstants) - Interface - Since 1.0.0
- 🔌 [ServiceRegistryConstants](io-microsphere-spring-cloud-client-service-registry-constants-ServiceRegistryConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.cloud.client.service.registry.endpoint`**

- 📦 [AbstractServiceRegistrationEndpoint](io-microsphere-spring-cloud-client-service-registry-endpoint-AbstractServiceRegistrationEndpoint) - Class - Since 1.0.0
- 📦 [ServiceDeregistrationEndpoint](io-microsphere-spring-cloud-client-service-registry-endpoint-ServiceDeregistrationEndpoint) - Class - Since 1.0.0
- 📦 [ServiceRegistrationEndpoint](io-microsphere-spring-cloud-client-service-registry-endpoint-ServiceRegistrationEndpoint) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.service.registry.event`**

- 📦 [RegistrationDeregisteredEvent](io-microsphere-spring-cloud-client-service-registry-event-RegistrationDeregisteredEvent) - Class - Since 1.0.0
- 📦 [RegistrationEvent](io-microsphere-spring-cloud-client-service-registry-event-RegistrationEvent) - Class - Since 1.0.0
- 📦 [RegistrationPreDeregisteredEvent](io-microsphere-spring-cloud-client-service-registry-event-RegistrationPreDeregisteredEvent) - Class - Since 1.0.0
- 📦 [RegistrationPreRegisteredEvent](io-microsphere-spring-cloud-client-service-registry-event-RegistrationPreRegisteredEvent) - Class - Since 1.0.0
- 📦 [RegistrationRegisteredEvent](io-microsphere-spring-cloud-client-service-registry-event-RegistrationRegisteredEvent) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.client.service.util`**

- 📦 [ServiceInstanceUtils](io-microsphere-spring-cloud-client-service-util-ServiceInstanceUtils) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.commons.condition`**

- 🏷️ [ConditionalOnUtilEnabled](io-microsphere-spring-cloud-commons-condition-ConditionalOnUtilEnabled) - Annotation - Since 1.0.0

**`io.microsphere.spring.cloud.commons.constants`**

- 🔌 [CommonsPropertyConstants](io-microsphere-spring-cloud-commons-constants-CommonsPropertyConstants) - Interface - Since 1.0.0
- 🔌 [SpringCloudPropertyConstants](io-microsphere-spring-cloud-commons-constants-SpringCloudPropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.cloud.context.named`**

- 🔌 [SpecificationCustomizer](io-microsphere-spring-cloud-context-named-SpecificationCustomizer) - Interface - Since 1.0.0

**`io.microsphere.spring.cloud.context.named.autoconfigure`**

- 📦 [SpecificationAutoConfiguration](io-microsphere-spring-cloud-context-named-autoconfigure-SpecificationAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.context.named.config`**

- 📦 [SpecificationBeanPostProcessor](io-microsphere-spring-cloud-context-named-config-SpecificationBeanPostProcessor) - Class - Since 0.0.1

**`io.microsphere.spring.cloud.fault.tolerance.constants`**

- 🔌 [FaultTolerancePropertyConstants](io-microsphere-spring-cloud-fault-tolerance-constants-FaultTolerancePropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.cloud.fault.tolerance.loadbalancer`**

- 📦 [WeightedRoundRobin](io-microsphere-spring-cloud-fault-tolerance-loadbalancer-WeightedRoundRobin) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.fault.tolerance.loadbalancer.util`**

- 📦 [LoadBalancerUtils](io-microsphere-spring-cloud-fault-tolerance-loadbalancer-util-LoadBalancerUtils) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.fault.tolerance.tomcat.autoconfigure`**

- 📦 [TomcatFaultToleranceAutoConfiguration](io-microsphere-spring-cloud-fault-tolerance-tomcat-autoconfigure-TomcatFaultToleranceAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.fault.tolerance.tomcat.event`**

- 📦 [TomcatDynamicConfigurationListener](io-microsphere-spring-cloud-fault-tolerance-tomcat-event-TomcatDynamicConfigurationListener) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.loadbalancer.condition`**

- 🏷️ [ConditionalOnLoadBalancerEnabled](io-microsphere-spring-cloud-loadbalancer-condition-ConditionalOnLoadBalancerEnabled) - Annotation - Since 1.0.0

### microsphere-spring-cloud-openfeign

**`io.microsphere.spring.cloud.openfeign.autoconfigure`**

- 📦 [FeignAutoConfiguration](io-microsphere-spring-cloud-openfeign-autoconfigure-FeignAutoConfiguration) - Class
- 📦 [FeignClientAutoRefreshAutoConfiguration](io-microsphere-spring-cloud-openfeign-autoconfigure-FeignClientAutoRefreshAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.openfeign.autorefresh`**

- 📦 [AutoRefreshCapability](io-microsphere-spring-cloud-openfeign-autorefresh-AutoRefreshCapability) - Class - Since 1.0.0
- 📦 [AutoRefreshCapabilityCustomizer](io-microsphere-spring-cloud-openfeign-autorefresh-AutoRefreshCapabilityCustomizer) - Class - Since 1.0.0
- 🏷️ [EnableFeignAutoRefresh](io-microsphere-spring-cloud-openfeign-autorefresh-EnableFeignAutoRefresh) - Annotation - Since 1.0.0
- 📦 [FeignClientConfigurationChangedListener](io-microsphere-spring-cloud-openfeign-autorefresh-FeignClientConfigurationChangedListener) - Class - Since 1.0.0
- 📦 [FeignComponentRegistry](io-microsphere-spring-cloud-openfeign-autorefresh-FeignComponentRegistry) - Class - Since 1.0.0

**`io.microsphere.spring.cloud.openfeign.components`**

- 📦 [CompositedRequestInterceptor](io-microsphere-spring-cloud-openfeign-components-CompositedRequestInterceptor) - Class - Since 1.0.0
- 📦 [DecoratedContract](io-microsphere-spring-cloud-openfeign-components-DecoratedContract) - Class - Since 1.0.0
- 📦 [DecoratedDecoder](io-microsphere-spring-cloud-openfeign-components-DecoratedDecoder) - Class - Since 1.0.0
- 📦 [DecoratedEncoder](io-microsphere-spring-cloud-openfeign-components-DecoratedEncoder) - Class - Since 1.0.0
- 📦 [DecoratedErrorDecoder](io-microsphere-spring-cloud-openfeign-components-DecoratedErrorDecoder) - Class - Since 1.0.0
- 📦 [DecoratedFeignComponent](io-microsphere-spring-cloud-openfeign-components-DecoratedFeignComponent) - Class - Since 1.0.0
- 📦 [DecoratedQueryMapEncoder](io-microsphere-spring-cloud-openfeign-components-DecoratedQueryMapEncoder) - Class - Since 1.0.0
- 📦 [DecoratedRetryer](io-microsphere-spring-cloud-openfeign-components-DecoratedRetryer) - Class - Since 1.0.0
- 📦 [NoOpRequestInterceptor](io-microsphere-spring-cloud-openfeign-components-NoOpRequestInterceptor) - Class - Since 1.0.0
- 🔌 [Refreshable](io-microsphere-spring-cloud-openfeign-components-Refreshable) - Interface - Since 1.0.0

**`io.microsphere.spring.cloud.openfeign.condition`**

- 🏷️ [ConditionalOnOpenFeignAvailable](io-microsphere-spring-cloud-openfeign-condition-ConditionalOnOpenFeignAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnOpenFeignEnabled](io-microsphere-spring-cloud-openfeign-condition-ConditionalOnOpenFeignEnabled) - Annotation

**`io.microsphere.spring.cloud.openfeign.constants`**

- 🔌 [FeignConstants](io-microsphere-spring-cloud-openfeign-constants-FeignConstants) - Interface - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-spring-cloud#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-spring-cloud#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-spring-cloud#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-spring-cloud](https://github.com/microsphere-projects/microsphere-spring-cloud). To update, trigger the `wiki-publish` workflow.*
