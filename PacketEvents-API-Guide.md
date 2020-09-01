## PacketEvents Guide for 1.6.2
#### Please note:
* If this guide is outdated, it may not be compatible with the latest versions of PacketEvents.
* PacketEvents API should be forwards and backwards compatible between patch updates (MAJOR, MINOR, PATCH) {1.x.y}
* This guide doesn’t teach you how to install or include the API, a separate guide was made for that: https://github.com/retrooper/packetevents/wiki/PacketEvents-Dependency-Setup-Guide

### Getting started

PacketEvents has no main registered main class.(except JAR built one on SpigotMC)
Therefore you must pass in your main class to PacketEvents so it can register a few Bukkit events and setups a few things.
PacketEvents must also be stopped on reloads/shutdowns/restarts.

##### How do we start and stop PacketEvents?

Starting PacketEvents
```java
PacketEvents.start(JAVAPLUGIN_INSTANCE);
```
Stopping PacketEvents
```java
PacketEvents.stop();
```