# Microsphere Spring Boot - API Documentation

Welcome to the **Microsphere Spring Boot** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.32-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot)

## Modules

### microsphere-spring-boot-actuator

**`io.microsphere.spring.boot.actuate`**

- 📦 [MonitoredThreadPoolTaskScheduler](io-microsphere-spring-boot-actuate-MonitoredThreadPoolTaskScheduler) - Class - Since 1.0.0

**`io.microsphere.spring.boot.actuate.autoconfigure`**

- 📦 [ActuatorAutoConfiguration](io-microsphere-spring-boot-actuate-autoconfigure-ActuatorAutoConfiguration) - Class - Since 1.0.0
- 📦 [ActuatorEndpointsAutoConfiguration](io-microsphere-spring-boot-actuate-autoconfigure-ActuatorEndpointsAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.boot.actuate.condition`**

- 🏷️ [ConditionalOnActuatorEndpointPresent](io-microsphere-spring-boot-actuate-condition-ConditionalOnActuatorEndpointPresent) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnConfigurationProcessorPresent](io-microsphere-spring-boot-actuate-condition-ConditionalOnConfigurationProcessorPresent) - Annotation - Since 1.0.0

**`io.microsphere.spring.boot.actuate.constants`**

- 🔌 [PropertyConstants](io-microsphere-spring-boot-actuate-constants-PropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.boot.actuate.endpoint`**

- 📦 [ArtifactsEndpoint](io-microsphere-spring-boot-actuate-endpoint-ArtifactsEndpoint) - Class - Since 1.0.0
- 📦 [ConfigurationMetadataEndpoint](io-microsphere-spring-boot-actuate-endpoint-ConfigurationMetadataEndpoint) - Class - Since 1.0.0
- 📦 [ConfigurationPropertiesEndpoint](io-microsphere-spring-boot-actuate-endpoint-ConfigurationPropertiesEndpoint) - Class - Since 1.0.0
- 📦 [WebEndpoints](io-microsphere-spring-boot-actuate-endpoint-WebEndpoints) - Class - Since 1.0.0

### microsphere-spring-boot-compatible

**`org.springframework.boot`**

- 🔌 [BootstrapContext](org-springframework-boot-BootstrapContext) - Interface - Since 2.4.0
- 📦 [BootstrapContextClosedEvent](org-springframework-boot-BootstrapContextClosedEvent) - Class - Since 2.4.0
- 🔌 [BootstrapRegistry](org-springframework-boot-BootstrapRegistry) - Interface - Since 2.4.0
- 🔌 [ConfigurableBootstrapContext](org-springframework-boot-ConfigurableBootstrapContext) - Interface - Since 2.4.0
- 📦 [DefaultBootstrapContext](org-springframework-boot-DefaultBootstrapContext) - Class - Since 2.4.0

**`org.springframework.boot.autoconfigure.jackson`**

- 📦 [JacksonProperties](org-springframework-boot-autoconfigure-jackson-JacksonProperties) - Class - Since 1.2.0

**`org.springframework.boot.autoconfigure.web`**

- 📦 [ServerProperties](org-springframework-boot-autoconfigure-web-ServerProperties) - Class - Since 1.0.0

**`org.springframework.boot.autoconfigure.web.servlet`**

- 📦 [MultipartProperties](org-springframework-boot-autoconfigure-web-servlet-MultipartProperties) - Class - Since 2.0.0

**`org.springframework.boot.web.servlet`**

- 📦 [MultipartConfigFactory](org-springframework-boot-web-servlet-MultipartConfigFactory) - Class - Since 1.4.0

### microsphere-spring-boot-core

**`io.microsphere.spring.boot`**

- 🔢 [SpringBootVersion](io-microsphere-spring-boot-SpringBootVersion) - Enum - Since 1.0.0

**`io.microsphere.spring.boot.autoconfigure`**

- 📦 [ConfigurableAutoConfigurationImportFilter](io-microsphere-spring-boot-autoconfigure-ConfigurableAutoConfigurationImportFilter) - Class - Since 1.0.0

**`io.microsphere.spring.boot.classloading`**

- 📦 [BannedArtifactClassLoadingListener](io-microsphere-spring-boot-classloading-BannedArtifactClassLoadingListener) - Class - Since 1.0.0

**`io.microsphere.spring.boot.condition`**

- 🏷️ [ConditionalOnPropertyPrefix](io-microsphere-spring-boot-condition-ConditionalOnPropertyPrefix) - Annotation - Since 1.0.0
- 📦 [OnPropertyPrefixCondition](io-microsphere-spring-boot-condition-OnPropertyPrefixCondition) - Class - Since 1.0.0

**`io.microsphere.spring.boot.constants`**

- 🔌 [PropertyConstants](io-microsphere-spring-boot-constants-PropertyConstants) - Interface - Since 1.0.0
- 🔌 [SpringBootPropertyConstants](io-microsphere-spring-boot-constants-SpringBootPropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.boot.context`**

- 📦 [LoggingOnceApplicationPreparedEventListener](io-microsphere-spring-boot-context-LoggingOnceApplicationPreparedEventListener) - Class - Since 1.0.0
- 📦 [LoggingOnceMainApplicationPreparedEventListener](io-microsphere-spring-boot-context-LoggingOnceMainApplicationPreparedEventListener) - Class - Since 1.0.0
- 📦 [OnceApplicationPreparedEventListener](io-microsphere-spring-boot-context-OnceApplicationPreparedEventListener) - Class - Since 1.0.0
- 📦 [OnceMainApplicationPreparedEventListener](io-microsphere-spring-boot-context-OnceMainApplicationPreparedEventListener) - Class - Since 1.0.0

**`io.microsphere.spring.boot.context.autoconfigure`**

- 📦 [ConfigurationPropertiesAutoConfiguration](io-microsphere-spring-boot-context-autoconfigure-ConfigurationPropertiesAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.boot.context.config`**

- 📦 [BindableConfigurationBeanBinder](io-microsphere-spring-boot-context-config-BindableConfigurationBeanBinder) - Class - Since 1.0.0

**`io.microsphere.spring.boot.context.properties`**

- 📦 [ConfigurationPropertiesBeanInfo](io-microsphere-spring-boot-context-properties-ConfigurationPropertiesBeanInfo) - Class - Since 1.0.0
- 📦 [ListenableConfigurationPropertiesBindHandlerAdvisor](io-microsphere-spring-boot-context-properties-ListenableConfigurationPropertiesBindHandlerAdvisor) - Class - Since 1.0.0

**`io.microsphere.spring.boot.context.properties.annotation`**

- 🏷️ [EnableConfigurationPropertiesExtension](io-microsphere-spring-boot-context-properties-annotation-EnableConfigurationPropertiesExtension) - Annotation - Since 1.0.0
- 📦 [EnableConfigurationPropertiesExtensionRegistrar](io-microsphere-spring-boot-context-properties-annotation-EnableConfigurationPropertiesExtensionRegistrar) - Class - Since 1.0.0

**`io.microsphere.spring.boot.context.properties.bind`**

- 🔌 [BindListener](io-microsphere-spring-boot-context-properties-bind-BindListener) - Interface - Since 1.0.0
- 📦 [BindListeners](io-microsphere-spring-boot-context-properties-bind-BindListeners) - Class - Since 1.0.0
- 📦 [ConfigurationPropertiesBeanContext](io-microsphere-spring-boot-context-properties-bind-ConfigurationPropertiesBeanContext) - Class - Since 1.0.0
- 📦 [ConfigurationPropertiesBeanProperty](io-microsphere-spring-boot-context-properties-bind-ConfigurationPropertiesBeanProperty) - Class - Since 1.0.0
- 📦 [ConfigurationPropertiesBeanPropertyChangedEvent](io-microsphere-spring-boot-context-properties-bind-ConfigurationPropertiesBeanPropertyChangedEvent) - Class - Since 1.0.0
- 📦 [EventPublishingConfigurationPropertiesBeanPropertyChangedListener](io-microsphere-spring-boot-context-properties-bind-EventPublishingConfigurationPropertiesBeanPropertyChangedListener) - Class - Since 1.0.0
- 📦 [ListenableBindHandlerAdapter](io-microsphere-spring-boot-context-properties-bind-ListenableBindHandlerAdapter) - Class - Since 1.0.0

**`io.microsphere.spring.boot.context.properties.bind.util`**

- 📦 [BindHandlerUtils](io-microsphere-spring-boot-context-properties-bind-util-BindHandlerUtils) - Class - Since 1.0.0
- 📦 [BindUtils](io-microsphere-spring-boot-context-properties-bind-util-BindUtils) - Class - Since 1.0.0

**`io.microsphere.spring.boot.context.properties.metadata`**

- 📦 [ConfigurationMetadataReader](io-microsphere-spring-boot-context-properties-metadata-ConfigurationMetadataReader) - Class - Since 1.0.0

**`io.microsphere.spring.boot.context.properties.source.util`**

- 📦 [ConfigurationPropertyUtils](io-microsphere-spring-boot-context-properties-source-util-ConfigurationPropertyUtils) - Class - Since 1.0.0

**`io.microsphere.spring.boot.context.properties.util`**

- 📦 [ConfigurationPropertiesUtils](io-microsphere-spring-boot-context-properties-util-ConfigurationPropertiesUtils) - Class - Since 1.0.0

**`io.microsphere.spring.boot.diagnostics`**

- 📦 [ArtifactsCollisionDiagnosisListener](io-microsphere-spring-boot-diagnostics-ArtifactsCollisionDiagnosisListener) - Class - Since 1.0.0
- 📦 [ArtifactsCollisionException](io-microsphere-spring-boot-diagnostics-ArtifactsCollisionException) - Class - Since 1.0.0
- 📦 [ArtifactsCollisionFailureAnalyzer](io-microsphere-spring-boot-diagnostics-ArtifactsCollisionFailureAnalyzer) - Class - Since 1.0.0

**`io.microsphere.spring.boot.env`**

- 📦 [DefaultPropertiesApplicationListener](io-microsphere-spring-boot-env-DefaultPropertiesApplicationListener) - Class - Since 1.0.0
- 🔌 [DefaultPropertiesPostProcessor](io-microsphere-spring-boot-env-DefaultPropertiesPostProcessor) - Interface - Since 1.0.0
- 📦 [PropertySourceLoaders](io-microsphere-spring-boot-env-PropertySourceLoaders) - Class - Since 1.0.0
- 📦 [SpringApplicationDefaultPropertiesPostProcessor](io-microsphere-spring-boot-env-SpringApplicationDefaultPropertiesPostProcessor) - Class - Since 1.0.0

**`io.microsphere.spring.boot.env.config`**

- 📦 [OriginTrackedConfigurationPropertyInitializer](io-microsphere-spring-boot-env-config-OriginTrackedConfigurationPropertyInitializer) - Class - Since ApplicationContextInitializer

**`io.microsphere.spring.boot.env.config.metadata`**

- 📦 [ConfigurationMetadataRepository](io-microsphere-spring-boot-env-config-metadata-ConfigurationMetadataRepository) - Class - Since 1.0.0

**`io.microsphere.spring.boot.listener`**

- 📦 [FailureReportSpringApplicationRunListener](io-microsphere-spring-boot-listener-FailureReportSpringApplicationRunListener) - Class - Since 1.0.0
- 📦 [LoggingSpringApplicationRunListener](io-microsphere-spring-boot-listener-LoggingSpringApplicationRunListener) - Class - Since 1.0.0
- 📦 [SpringApplicationRunListenerAdapter](io-microsphere-spring-boot-listener-SpringApplicationRunListenerAdapter) - Class - Since 1.0.0

**`io.microsphere.spring.boot.report`**

- 📦 [ConditionEvaluationReportBuilder](io-microsphere-spring-boot-report-ConditionEvaluationReportBuilder) - Class - Since 1.0.0
- 📦 [ConditionEvaluationReportInitializer](io-microsphere-spring-boot-report-ConditionEvaluationReportInitializer) - Class - Since 1.0.0
- 📦 [ConditionEvaluationReportListener](io-microsphere-spring-boot-report-ConditionEvaluationReportListener) - Class - Since 1.0.0
- 📦 [ConditionEvaluationSpringBootExceptionReporter](io-microsphere-spring-boot-report-ConditionEvaluationSpringBootExceptionReporter) - Class - Since 1.0.0
- 📦 [ConditionsReportMessageBuilder](io-microsphere-spring-boot-report-ConditionsReportMessageBuilder) - Class - Since 1.0.0

**`io.microsphere.spring.boot.util`**

- 📦 [SpringApplicationUtils](io-microsphere-spring-boot-util-SpringApplicationUtils) - Class - Since 1.0.0

### microsphere-spring-boot-test

**`io.microsphere.spring.boot.test`**

- 📦 [AbstractAutoConfigurationTest](io-microsphere-spring-boot-test-AbstractAutoConfigurationTest) - Class - Since 1.0.0
- 📦 [AutoConfigurationTest](io-microsphere-spring-boot-test-AutoConfigurationTest) - Class - Since 1.0.0
- 📦 [ReactiveWebAutoConfigurationTest](io-microsphere-spring-boot-test-ReactiveWebAutoConfigurationTest) - Class - Since 1.0.0
- 📦 [WebAutoConfigurationTest](io-microsphere-spring-boot-test-WebAutoConfigurationTest) - Class - Since 1.0.0

### microsphere-spring-boot-webflux

**`io.microsphere.spring.boot.webflux.autoconfigure`**

- 📦 [WebFluxAutoConfiguration](io-microsphere-spring-boot-webflux-autoconfigure-WebFluxAutoConfiguration) - Class

**`io.microsphere.spring.boot.webflux.autoconfigure.condition`**

- 🏷️ [ConditionalOnWebFluxAvailable](io-microsphere-spring-boot-webflux-autoconfigure-condition-ConditionalOnWebFluxAvailable) - Annotation - Since 1.0.0

**`io.microsphere.spring.boot.webflux.constants`**

- 🔌 [PropertyConstants](io-microsphere-spring-boot-webflux-constants-PropertyConstants) - Interface - Since 1.0.0

### microsphere-spring-boot-webmvc

**`io.microsphere.spring.boot.webmvc.autoconfigure`**

- 📦 [WebMvcAutoConfiguration](io-microsphere-spring-boot-webmvc-autoconfigure-WebMvcAutoConfiguration) - Class

**`io.microsphere.spring.boot.webmvc.autoconfigure.condition`**

- 🏷️ [ConditionalOnWebMvcAvailable](io-microsphere-spring-boot-webmvc-autoconfigure-condition-ConditionalOnWebMvcAvailable) - Annotation - Since 1.0.0

**`io.microsphere.spring.boot.webmvc.constants`**

- 🔌 [PropertyConstants](io-microsphere-spring-boot-webmvc-constants-PropertyConstants) - Interface - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-spring-boot#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-spring-boot#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-spring-boot#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-spring-boot](https://github.com/microsphere-projects/microsphere-spring-boot). To update, trigger the `wiki-publish` workflow.*
