---
title: インストール
description: Java向けTealiumのインストール方法について説明します。
url: https://docs.tealium.com/ja/platforms/java/install/
---
## 要件

* [Tealium Customer Data Hubアカウント](https://docs.tealium.com/introduction-to-customer-data-hub/)
* EclipseやNetBeansなどのJava IDE
* Java 8以降

## インストール

Maven、Gradle、または手動でJava向けTealiumをインストールします。

### Maven

Mavenを使用してJava向けTealiumライブラリをインストールするには、`pom.xml`ファイルに次の変更を加えます。

1. リポジトリを追加します。
      ```xml
      <repository>    
        <id>maven-tealium</id>
        <url>https://maven.tealiumiq.com/java/releases/</url>
      </repository>
      ```

1. 依存関係を追加します。
      ```xml
      <groupId>com.tealium</groupId>
      <artifactId>java</artifactId>
      <version>1.5.0</version>
      ```

### Gradle

Gradleを使用してJava向けTealiumライブラリをインストールするには、`build.gradle`または`build.gradle.kts`ファイルにリポジトリと依存関係を追加します。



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



### 手動

Java向けTealiumライブラリをソースからビルドして手動でインストールするには、次の手順を実行します。

1. GitHubから[Java向けTealium](https://github.com/tealium/tealium-java)のコードをクローンします。ライブラリをダウンロードするのではなくクローンすることで、今後のリリースへの更新が容易になります。

1. クローンしたディレクトリでライブラリをビルドします。ビルドにはJDK 17以降が必要です。
      ```bash
      ./gradlew build
      ```

1. 次のいずれかの方法で、ライブラリをプロジェクトに追加します。
    * Maven Centralの`jackson-jr-objects`および`jackson-core`とともに、`build/libs/java-<current version>.jar`をクラスパスに追加します。両方に対して、クローンしたディレクトリ内の`build.gradle.kts`ファイルで宣言されているjackson-jrのバージョンを使用します。たとえば、バージョン1.5.0の場合は2.22.4です。同じディレクトリ内の`-sources`または`-javadoc` JARファイルは使用しないでください。
    * `./gradlew publishToMavenLocal`を実行してローカルMavenリポジトリにライブラリをインストールし、`com.tealium:java:<current version>`依存関係をプロジェクトに追加します。その後、MavenとGradleによってjackson-jr依存関係が自動的に追加されます。Gradleプロジェクトでは、`mavenLocal()`リポジトリも必要です。

1. コードに次のimport文を追加します。
      ```java
      import com.tealium.*;
      ```

## 初期化

[`Builder()`](https://docs.tealium.com/platforms/java/api/#builder)メソッドを使用して`Tealium`インスタンスを初期化するには、`main`または`util`クラスに次のコードを追加し、このインスタンスへの呼び出しが行われる前に初期化されるようにします。

```java
Tealium tealium = new Tealium.Builder("ACCOUNT", "PROFILE")
    .setEnvironment("ENVIRONMENT")
    .setDatasource("DATASOURCE")
    .build();
```