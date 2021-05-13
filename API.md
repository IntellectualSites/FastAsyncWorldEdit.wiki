# JavaDoc

JavaDocs are available via: https://ci.athion.net/job/FastAsyncWorldEdit-1.16/javadoc

The WorldEdit documentation widely applies to FAWE too, you can find it here: https://worldedit.enginehub.org/en/latest/api/index.html

# Gradle - FAWE Bukkit
```kotlin
repositories {
    maven { url = uri("https://mvn.intellectualsites.com/content/repositories/releases/") } // FAWE
}

dependencies {
    compileOnly("com.intellectualsites.fawe:FAWE-Bukkit:1.16-682")
}
```

# Gradle - FAWE Bukkit and Core
```kotlin
repositories {
    maven { url = uri("https://mvn.intellectualsites.com/content/repositories/releases/") } // FAWE
}

dependencies {
    compileOnly("com.intellectualsites.fawe:FAWE-Bukkit:1.16-682") { isTransitive = false }
    compileOnly("com.intellectualsites.fawe:FAWE-Core:1.16-682")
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
  <version>1.16-682</version>
</dependency>
```