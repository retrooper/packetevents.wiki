# How to depend on a pre-built PacketEvents jar

# Step 1 - Download PacketEvents
**Option 1:** Download the **latest release** on [Modrinth](https://modrinth.com/plugin/packetevents)\
**Option 2:** Download our **development builds** on [Jenkins](https://ci.codemc.io/job/retrooper/job/packetevents)

# Step 2 - Get the Maven/Gradle dependency

### Using Maven 
Add this repository to your pom.xml
```xml
<repository>
    <id>codemc-releases</id>
    <url>https://repo.codemc.io/repository/maven-releases/</url>
</repository>
<repository>
    <id>codemc-snapshots</id>
    <url>https://repo.codemc.io/repository/maven-snapshots/</url>
</repository>
```
Add the packetevents dependency to your pom.xml. 
\
Replace **PLATFORM** with the platform you are developing for. (For example **spigot** or **bungeecord**)
```xml
<dependency>
    <groupId>com.github.retrooper</groupId>
    <artifactId>packetevents-PLATFORM</artifactId>
    <version>2.10.1</version>
    <scope>provided</scope>
</dependency>
```

### Using Gradle
Add this repository to your build.gradle
```gradle
maven { url = uri("https://repo.codemc.io/repository/maven-releases/") }
maven { url = uri("https://repo.codemc.io/repository/maven-snapshots/") }
```
Add the packetevents dependency to your build.gradle 
\
Replace **PLATFORM** with the platform you are developing for. (For example **spigot** or **bungeecord**)

```gradle 
compileOnly 'com.github.retrooper:packetevents-PLATFORM:2.10.1'
```

# Step 3 - Depend on PacketEvents in your plugin.yml
```yml
depend:
- packetevents
```