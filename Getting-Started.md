## Quick Tour

@See the [examples](https://github.com/enadim/spring-cloud-ribbon-extensions/tree/master/src/examples/java/com/github/enadim/spring/cloud/ribbon/examples) and the [integration tests](https://github.com/enadim/spring-cloud-ribbon-extensions/tree/master/src/it/java/com/github/enadim/spring/cloud/ribbon/it)

## Getting Binaries
Binaries and dependency information for Maven, Ivy, Gradle and others can be found at http://search.maven.org.

maven
```xml
<dependency>
  <groupId>com.github.enadim</groupId>
  <artifactId>spring-cloud-ribbon-extensions</artifactId>
  <version>1.4.1-SNAPSHOT</version>
</dependency>
```

gradle
```gradle
dependencies {
    compile 'com.github.enadim:spring-cloud-ribbon-extensions:1.4.1'
}
```

gradle
```ivy
<dependency org="com.github.enadim" name="spring-cloud-ribbon-extensions" rev="1.4.1" />
```

## Building

To checkout the source and build:

```sh
$ git clone https://github.com/enadim/spring-cloud-ribbon-extensions.git
$ cd spring-cloud-ribbon-extensions
$ ./gradlew build
```

To do a clean build:

```sh
$ ./gradlew clean build
```

To run integration tests:
```sh
$ ./gradlew build -Pit
```