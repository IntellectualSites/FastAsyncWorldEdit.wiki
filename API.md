# JavaDoc

JavaDocs are available via: https://ci.athion.net/job/FastAsyncWorldEdit-1.16/javadoc

# Gradle - FAWE Bukkit
```kotlin
repositories {
    maven { url = uri("https://mvn.intellectualsites.com/content/repositories/releases/") } // FAWE
}

dependencies {
    compileOnly("com.intellectualsites.fawe:FAWE-Bukkit:1.16-637")
}
```

# Gradle - FAWE Bukkit and Core
```kotlin
repositories {
    maven { url = uri("https://mvn.intellectualsites.com/content/repositories/releases/") } // FAWE
}

dependencies {
    compileOnly("com.intellectualsites.fawe:FAWE-Bukkit:1.16-637") { isTransitive = false }
    compileOnly("com.intellectualsites.fawe:FAWE-Core:1.16-637")
}
```

# Maven

```xml
<!-- FAWE -->
<repository>
  <id>IntellectualSites</id>
  <url>https://mvn.intellectualsites.com/content/repositories/releases/</url>
</repository>

<!-- FAWE API -->
<dependency>
  <groupId>com.intellectualsites.fawe</groupId>
  <artifactId>FAWE-Bukkit</artifactId>
  <version>1.16-637</version>
</dependency>
```