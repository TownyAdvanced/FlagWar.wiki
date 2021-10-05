# Adding FlagWar to Your Project

[![](https://jitpack.io/v/TownyAdvanced/FlagWar.svg)](https://jitpack.io/#TownyAdvanced/FlagWar)

FlagWar uses [JitPack][jitpack] for distribution. Adding FlagWar to your project is therefor fairly easy, so long as you are using a build tool like [Apache Maven][maven] or [Gradle][gradle].

Unlike Towny, FlagWar is _not_ distributed over GitHub Packages. If you need an alternative repository, we recommend building directly to your local Maven repository (`~/.m2/repository/`) by cloning with git, then using the `mvn install -P javadocs` command.

## plugin.yml

Remember to add FlagWar to your Plugin's `plugin.yml` file.

```yaml
depend: [otherPlugins, FlagWar]
# or, if FlagWar is not critical for your plugin...
softdepend: [otherPlugins, FlagWar]
```

## Maven

Add the JitPack repository. Maven is not picky on the order.

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Add the FlagWar Dependency (Use the latest supported version, if possible).

```xml
<dependencies>
    <dependency>
        <groupId>com.github.TownyAdvanced</groupId>
        <artifactId>FlagWar</artifactId>
        <version>0.5.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies
```

## Gradle

In your build.gradle, place the JitPack repository **at the end** of your repositories section.
```gradle
allprojects {
    repositories {
    // Other repositories go first
    maven { url 'https://jitpack.io' }
    }
}
```

Then, add the dependency as compileOnly. (This should be equivalent to Maven's 'provided' scope.)
```gradle
dependencies {
    compileOnly 'com.github.TownyAdvanced:FlagWar:0.2.0-devel'
}
```

For further reading, check the [Gradle Java plugin documentation][gradle-java].

[maven]: https://maven.apache.org/ "Apache Maven"
[gradle]: https://gradle.org/ "Gradle Build Tool"
[jitpack]: https://jitpack.io/ "JitPack: The easy-to-use package repository for git"
[gradle-java]: https://docs.gradle.org/current/userguide/java_plugin.html "Gradle Docs: The Java Plugin"