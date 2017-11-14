The favorite zone predicate is a composite predicate evaluated as follow:
1. Matches the favorite zone key against the target server zone using the    [dynamic zone matcher](https://github.com/enadim/spring-cloud-ribbon-extensions/tree/master/src/main/java/com/github/enadim/spring/cloud/ribbon/predicate/DynamicZoneMatcher.java)
1. Matches the current service zone against the target server zone using the [zone affinity matcher](https://github.com/enadim/spring-cloud-ribbon-extensions/tree/master/src/main/java/com/github/enadim/spring/cloud/ribbon/predicate/ZoneAffinityMatcher.java)
1. Matches the upstream zone key against the target server zone using the    [dynamic zone matcher](https://github.com/enadim/spring-cloud-ribbon-extensions/tree/master/src/main/java/com/github/enadim/spring/cloud/ribbon/predicate/DynamicZoneMatcher.java)
1. Applies the default ribbon zone avoidance predicate along with the availability predicate
1. Matches any server

## Usage
```java
@RibbonClients(defaultConfiguration = RibbonClientsConfig.class)
@SpringBootApplication
public class Application{
...
}

@Configuration
@EnableRibbonFavoriteZone
public class RibbonClientsConfig {
}
```

## Configuration

#### Default configuration
```properties
ribbon.extensions.rule.favorite-zone.enabled=true
ribbon.extensions.rule.favorite-zone.key=favorite-zone
ribbon.extensions.propagation.upStreamZone.key=upstream-zone
```

#### Customization for a specific ribbon client
```properties
ribbon.extensions.client.my-client-name.rule.favorite-zone.enabled=true
ribbon.extensions.rule.my-client-name.rule.favorite-zone.key=my-favorite-zone
```
Where my-client-name is the ribbon client name

## Illustration

![Illustration](https://github.com/enadim/spring-cloud-ribbon-extensions/blob/master/puml/favorite-zone.png)

Where current() refers to [ExecutionContextHolder](https://github.com/enadim/spring-cloud-ribbon-extensions/tree/master/src/main/java/com/github/enadim/spring/cloud/ribbon/context/ExecutionContextHolder.java).current()
