# Setup

Beginners can get stuck while setting this library up. This guide is here to help you.

# Using Maven 
Add this repository to your pom.xml
```xml
<repository>
    <id>jitpack-repo</id>
    <url>https://jitpack.io/</url>
</repository>
```
Add the packetevents dependency to your pom.xml. 
\
Replace **PLATFORM** with the platform you are developing for. (For example **spigot** or **bungeecord**)
\
Replace **VERSION** with a PacketEvents version. (For example 2.0-SNAPSHOT to always be on the latest commit)
Versions can be found here: https://jitpack.io/#retrooper/packetevents
```xml
<dependency>
    <groupId>com.github.retrooper.packetevents</groupId>
    <artifactId>PLATFORM</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>
```
You need the PacketEvents plugin on your server for your plugin to work.
Add this to your plugin.yml
```yml
load: POSTWORLD
depend:
- packetevents
```
If you do not want to require your users to download and install the plugin on their server, you can shade(build) the library into your build.
For shading you can check out the pom.xml and plugin.yml in this example: https://github.com/retrooper/packetevents-example/tree/2.0/shading-packetevents

# Using Gradle
Add this repository to your build.gradle
```gradle
maven { url 'https://jitpack.io' }
```
Add the packetevents dependency to your build.gradle 
\
Replace **PLATFORM** with the platform you are developing for. (For example **spigot** or **bungeecord**)
\
Replace **VERSION** with a PacketEvents version. (For example 2.0-SNAPSHOT to always be on the latest commit)
Versions can be found here: https://jitpack.io/#retrooper/packetevents

```gradle
implementation 'com.github.retrooper.packetevents:PLATFORM:VERSION'
```
You need the PacketEvents plugin on your server for your plugin to work.
Add this to your plugin.yml
```yml
load: POSTWORLD
depend:
- packetevents
```
*We currently do not have an example that shows you how to shade the library with Gradle.*

# Using a pre-built jar
*Since 2.0 is not officially released yet, you're going to have to use GitHub actions to get builds of packetevents. Note that each platform has its own build. The packetevents spigot jar is named "spigot.jar", the bungeecord one is named "bungeecord.jar". GitHub actions packs our jars into a zip.*
\
https://github.com/retrooper/packetevents/actions
\
Link against the library using your IDE.
Add this to your plugin.yml
```yml
load: POSTWORLD
depend:
- packetevents
```
Install the jar on your server.

# Building PacketEvents yourself
Make sure you have installed all of these:
* Git
* Java 8+
* Gradle

Clone the packetevents repository with this command:
```git
git clone --branch 2.0 https://github.com/retrooper/packetevents.git
```
Load the PacketEvents project as a Gradle Project in your IDE.
\
\
Build with this command:
```gradle
gradlew shadowJar
```

# Discord Server
If you need any more support, consider joining the discord server: https://discord.gg/prqzNg9tRU