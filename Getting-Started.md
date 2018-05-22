## Quick Tour

@See the [examples](https://github.com/enadim/spring-cloud-ribbon-extensions/tree/master/src/examples/java/com/github/enadim/spring/cloud/ribbon/examples) and the [integration tests](https://github.com/enadim/spring-cloud-ribbon-extensions/tree/master/src/it/java/com/github/enadim/spring/cloud/ribbon/it)

## Getting Binaries
Binaries and dependency information for Maven, Ivy, Gradle and others can be found at http://search.maven.org.

maven
```xml
<dependency>
  <groupId>com.github.enadim</groupId>
  <artifactId>spring-cloud-ribbon-extensions</artifactId>
  <version>1.4.5</version>
</dependency>
```

gradle
```gradle
dependencies {
    compile 'com.github.enadim:spring-cloud-ribbon-extensions:1.4.5'
}
```

gradle
```ivy
<dependency org="com.github.enadim" name="spring-cloud-ribbon-extensions" rev="1.4.5" />
```

## Building

To checkout the source and build:

```sh
$ git clone https://github.com/enadim/spring-cloud-ribbon-extensions.git
$ cd spring-cloud-ribbon-extensions
$ ./gradlew build
```

To perform a clean build:

```sh
$ ./gradlew clean build
```

To run integration tests:
```sh
$ ./gradlew build -Pit
```

To run ignore test & coverage failures:
```sh
$ ./gradlew build -PignoreFailures
```