# This page is WIP
-----
### Need help?
If you need help coding anything, feel free to hop on [discord](https://discord.gg/ngZCzbU).

### Dependency
#### Maven:
```xml
<!-- FAWE repository -->
<repository>
    <id>fawe-repo</id>
    <url>https://ci.athion.net/job/FastAsyncWorldEdit-Breaking/ws/mvn</url>
</repository>

<!-- FAWE API -->
<dependency>
    <groupId>com.boydti</groupId>
    <artifactId>fawe-api</artifactId>
    <version>latest</version>
</dependency>
```

#### Gradle:
```gradle
// FAWE repository
repositories {
    maven { url "https://ci.athion.net/job/FastAsyncWorldEdit-Breaking/ws/mvn" }
}

// FAWE API
dependencies {
    compile 'com.boydti:fawe-api:latest'
}
```