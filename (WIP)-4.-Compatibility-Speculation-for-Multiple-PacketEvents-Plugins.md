# Compatibility Speculation for Multiple PacketEvents Plugins
Ensuring compatibility with multiple plugins shading the PacketEvents API has been a priority for a long time. This page lists requirements your plugin must follow to be compatible with other plugins shading the PacketEvents API.

### Requirements
* Relocate the PacketEvents package to a unique custom package.\
For example:
```java
me.author.pluginname.packetevents
```
WIP 