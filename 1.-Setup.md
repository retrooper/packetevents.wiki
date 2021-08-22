# Setup

We have guides for the most common ways people like to use PacketEvents.

# Using Maven 
Add this repository to your pom.xml
```xml
<repository>
    <id>jitpack-repo</id>
    <url>https://jitpack.io/</url>
</repository>
```
Add the packetevents dependency to your pom.xml. Replace **X** with a PacketEvents version.
Versions can be found here: https://jitpack.io/#retrooper/packetevents
```xml
<dependency>
    <groupId>com.github.retrooper</groupId>
    <artifactId>packetevents</artifactId>
    <version>X</version>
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
For shading you can check out the pom.xml and plugin.yml in this example: https://github.com/retrooper/packetevents-example/tree/master/shading-packetevents

# Using Gradle
Add this repository to your build.gradle
```gradle
maven { url 'https://jitpack.io' }
```
Add the packetevents dependency to your build.gradle. Replace **X** with a PacketEvents version.
Versions can be found here: https://jitpack.io/#retrooper/packetevents
```gradle
implementation 'com.github.retrooper:packetevents:X'
```
You need the PacketEvents plugin on your server for your plugin to work.
Add this to your plugin.yml
```yml
load: POSTWORLD
depend:
- packetevents
```
We do not have an example that shows you how to shade the library with Gradle.

# Using a pre-built jar
Download the latest release build on our releases page: https://github.com/retrooper/packetevents/releases \
Build against the library in your IDE.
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
* Java 8
* Gradle

Clone the packetevents repository with this command:
```git
git clone --branch dev https://github.com/retrooper/packetevents.git
```
Load the PacketEvents project as a Gradle Project in your IDE.

# Discord Server
If you need any more support, consider joining the discord server: https://discord.gg/prqzNg9tRU