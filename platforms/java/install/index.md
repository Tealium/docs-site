---
title: Install
description: Learn to install Tealium for Java.
url: https://docs.tealium.com/platforms/java/install/
---
## Requirements

* [Tealium Customer Data Hub account](https://docs.tealium.com/introduction-to-customer-data-hub/)
* Java IDE such as Eclipse or NetBeans
* Java 8 or later

## Install

Install Tealium for Java with Maven, with Gradle, or manually.

### Maven

To install the Tealium library for Java with Maven, make the following changes to your `pom.xml` file:

1. Add the repository:
      ```xml
      <repository>    
        <id>maven-tealium</id>
        <url>https://maven.tealiumiq.com/java/releases/</url>
      </repository>
      ```

1. Add the dependency:
      ```xml
      <groupId>com.tealium</groupId>
      <artifactId>java</artifactId>
      <version>1.5.0</version>
      ```

### Gradle

To install the Tealium library for Java with Gradle, add the repository and the dependency to your `build.gradle` or `build.gradle.kts` file:



```groovy
repositories {
    mavenCentral()
    maven {
        url = "https://maven.tealiumiq.com/java/releases/"
    }
}

dependencies {
    implementation "com.tealium:java:1.5.0"
}
```


```kotlin
repositories {
    mavenCentral()
    maven {
        url = uri("https://maven.tealiumiq.com/java/releases/")
    }
}

dependencies {
    implementation("com.tealium:java:1.5.0")
}
```



### Manual

To build the Tealium library for Java from source and install it manually:

1. Clone the [Tealium for Java](https://github.com/tealium/tealium-java) code from GitHub. Cloning the library, rather than downloading, makes it easier to update to future releases.

1. In the cloned directory, build the library. The build requires JDK 17 or later.
      ```bash
      ./gradlew build
      ```

1. Add the library to your project in one of the following ways:
    * Add `build/libs/java-<current version>.jar` to your classpath, together with `jackson-jr-objects` and `jackson-core` from Maven Central. Use the jackson-jr version that the `build.gradle.kts` file in the cloned directory declares for both, for example 2.22.4 for version 1.5.0. Don't use the `-sources` or `-javadoc` JAR files in the same directory.
    * Run `./gradlew publishToMavenLocal` to install the library in your local Maven repository, then add the `com.tealium:java:<current version>` dependency to your project. Maven and Gradle then add the jackson-jr dependency automatically. Gradle projects also need the `mavenLocal()` repository.

1. Add the following import statement in your code:
      ```java
      import com.tealium.*;
      ```

## Initialize

To initialize the `Tealium` instance with the [`Builder()`](https://docs.tealium.com/platforms/java/api/#builder) method, add the following code to your `main` or `util` class and ensure that it initializes before any calls to it are made:

```java
Tealium tealium = new Tealium.Builder("ACCOUNT", "PROFILE")
    .setEnvironment("ENVIRONMENT")
    .setDatasource("DATASOURCE")
    .build();
```
