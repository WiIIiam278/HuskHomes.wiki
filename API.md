> ℹ️ View the [HuskHomes API Javadocs](https://javadoc.jitpack.io/com/github/WiIIiam278/HuskHomes2/latest/javadoc/index.html)

This page outlines how to make use of the API provided by HuskHomes to integrate it and some of its' features in with your plugin.

# Adding to your project
## Maven (pom.xml)
This part is for users building using maven.

First, add the repository to your pom.xml build file
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Then, add the dependency in your `<dependencies> </dependencies>` section of the same file
```xml
<dependency>
    <groupId>com.github.WiIIiam278</groupId>
    <artifactId>HuskHomes2</artifactId>
    <version>2.6.2</version>
</dependency>
```

## Gradle (build.gradle)
This part is for users building with gradle.

First, add the repository in your root build.gradle at the end of repositories:
```gradle
allprojects {
	repositories {
		maven { url 'https://jitpack.io' }
	}
}
```

Then, add the dependency in the dependencies section of the same file
```gradle
dependencies {
        implementation 'com.github.WiIIiam278:HuskHomes2:2.6.2'
}
```

# Getting the plugin and using the API
To make use of the HuskHomes API, get the plugin object (making sure HuskHomes is enabled and not null) and use the `HuskHomes.getAPI()` method to fetch the API object. Don't forget to add HuskHomes as a `depend` or `soft-depend` in your `plugin.yml` file.

The [HuskHomes Javadocs](https://javadoc.jitpack.io/com/github/WiIIiam278/HuskHomes2/latest/javadoc/index.html) provide a full list of methods available. Methods and events inside the `me.william278.huskhomes2.API` provide a number of options for integrating HuskHomes with your plugin.

## Code example
```java
HuskHomes huskHomes = (HuskHomes) Bukkit.getPluginManager().getPlugin("HuskHomes");
if (huskHomes != null) {
    if (!huskHomes.isEnabled()) {
        return;
    }
    HuskHomesAPI huskHomesAPI = HuskHomesAPI.getInstance();
    // Do stuff with the API
    // e.g huskHomesAPI.getWarpCount();
}
```

The HuskHomes API also provides events, which are also cancellable. See the [Events API documentation for more on those](https://github.com/WiIIiam278/HuskHomes2/wiki/Events).