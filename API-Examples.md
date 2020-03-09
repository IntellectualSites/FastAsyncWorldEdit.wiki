### Need help?
If you need help coding anything, feel free to hop on [discord](https://discord.gg/KxkjDVg).

Note: Don't expect examples here, FAWE for 1.13+ is still WiP so the API changes very often. Once we released a version, you can check back and might find examples.

# Note: The maven artifacts hosted on the CI are not working for 1.15 builds. You will need to add the Fawe jar locally to your project.

### Dependency
#### Maven:
```xml
<!-- FAWE repository -->
<repository>
    <id>fawe-repo</id>
    <url>https://ci.athion.net/job/FastAsyncWorldEdit-1.15/ws/mvn</url>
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
    maven { url "https://ci.athion.net/job/FastAsyncWorldEdit-1.15/ws/mvn" }
}

// FAWE API
dependencies {
    compile 'com.boydti:fawe-api:latest'
}
```