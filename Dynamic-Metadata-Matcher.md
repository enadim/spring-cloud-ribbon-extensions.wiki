Dynamic metadata matcher is designed to target servers with a specific metadata info. It does a round robin balancing when multiple servers have the desired metadata info.

:warning: If no server has the desired metadata info the routing will fail when matchIfMissing is set to false.

## Usage
```java
@RibbonClients(defaultConfiguration = RibbonClientsConfig.class)
@SpringBootApplication
public class Application{
...
}

@Configuration
@EnableRibbonStrictMetadataMatcher
public class RibbonClientsConfig {
}
```

## Configuration

#### Default configuration
```properties
ribbon.extensions.rule.strict-metadata-matcher.enabled=true
ribbon.extensions.rule.strict-metadata-matcher.matchIfMissing=true
```

#### Customization for a specific ribbon client
```properties
ribbon.extensions.client.my-client-name.rule.strict-metadata-matcher.enabled=true
ribbon.extensions.client.my-client-name.rule.strict-metadata-matcher.matchIfMissing=true
```
Where my-client-name is the ribbon client name

## Illustration

![Illustration](./images/dynamic-metadata-matcher-true.png)

![Illustration](./images/dynamic-metadata-matcher-false.png)

Where current() refers to [ExecutionContextHolder](https://github.com/enadim/spring-cloud-ribbon-extensions/tree/master/src/main/java/com/github/enadim/spring/cloud/ribbon/context/ExecutionContextHolder.java).current()
