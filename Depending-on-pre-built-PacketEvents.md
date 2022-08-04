# How to depend on a pre-built PacketEvents jar

# Step 1 - Download PacketEvents from our official Jenkins
Download the latest build on our Jenkins: https://ci.codemc.io/job/retrooper/job/packetevents/
\
PacketEvents 2.0.0 is currently a snapshot version, so make sure to frequently update it to catch up with our bug fixes.

# Step 2 - Get the Maven/Gradle dependency

### Using Maven 
Add this repository to your pom.xml
```xml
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
    <groupId>com.github.retrooper.packetevents</groupId>
    <artifactId>PLATFORM</artifactId>
    <version>2.0.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

### Using Gradle
Add this repository to your build.gradle
```gradle
maven { url 'https://repo.codemc.io/repository/maven-snapshots/' }
```
Add the packetevents dependency to your build.gradle 
\
Replace **PLATFORM** with the platform you are developing for. (For example **spigot** or **bungeecord**)

```gradle 
compileOnly 'com.github.retrooper.packetevents:PLATFORM:2.0.0-SNAPSHOT'
```

# Step 3 - Depend on PacketEvents in your plugin.yml (Only applies to Spigot module)
```yml
load: POSTWORLD
depend:
- packetevents
```
