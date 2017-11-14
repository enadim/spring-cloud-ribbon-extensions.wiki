The zone affinity routes exclusively to servers that are in the same zone using a round robin load balancing.

:warning: If there is no server in the same zone the routing will fail.

## Usage
```java
@RibbonClients(defaultConfiguration = RibbonClientsConfig.class)
@SpringBootApplication
public class Application{
...
}

@Configuration
@EnableRibbonZoneAffinity
public class RibbonClientsConfig {
}
```

## Configuration

#### Default configuration
```properties
ribbon.extensions.rule.zone-affinity.enabled=true
```

#### Customization for a specific ribbon client
```properties
ribbon.extensions.client.my-client-name.rule.zone-affinity.enabled=true
```
Where my-client-name is the ribbon client name

## Illustration

![Illustration](https://github.com/enadim/spring-cloud-ribbon-extensions/blob/master/puml/zone-affinity.png)
