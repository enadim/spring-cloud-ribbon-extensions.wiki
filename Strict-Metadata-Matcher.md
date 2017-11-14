# Strict Metadata Matcher

Strict metadata matcher is designed to target servers with a specific set of metadata info. It does a round robin balancing when multiple servers have the desired set of metadata info.

:warning: If no server has the desired metadata info the routing will fail.

## Usage
```java
@RibbonClients(defaultConfiguration = RibbonClientsConfig.class)
@SpringBootApplication
public class Application{
...
}

@Configuration
@EnableRibbonDynamicMatcher
public class RibbonClientsConfig {
}
```

## Configuration

#### Default configuration
```properties
ribbon.extensions.rule.dynamic-matcher.enabled=true
ribbon.extensions.rule.dynamic-matcher.key=dynamic-matcher-key
```

#### Customization for a specific ribbon client
```properties
ribbon.extensions.client.my-client-name.rule.dynamic-matcher.enabled=true
ribbon.extensions.rule.my-client-name.rule.dynamic-matcher.key=my-dynamic-matcher-key
```
Where my-client-name is the ribbon client name

## Illustration

![Illustration](https://github.com/enadim/spring-cloud-ribbon-extensions/blob/master/puml/strict-metadata-matcher.png)

Where current() refers to [ExecutionContextHolder](https://github.com/enadim/spring-cloud-ribbon-extensions/tree/master/src/main/java/com/github/enadim/spring/cloud/ribbon/context/ExecutionContextHolder.java).current()
