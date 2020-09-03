## PacketEvents Guide for 1.6.2
#### Please note:
* If this guide is outdated, it may not be compatible with the latest versions of PacketEvents.
* PacketEvents API should be forwards and backwards compatible between patch updates (MAJOR, MINOR, PATCH) {1.x.y}
* This guide doesn’t teach you how to install or include the API, a separate guide was made for that: https://github.com/retrooper/packetevents/wiki/PacketEvents-Dependency-Setup-Guide

## Getting started

PacketEvents has no registered main class.(except build on SpigotMC)
Therefore you must pass in your main class to PacketEvents so it can register a few Bukkit events and sets up a few things.
PacketEvents must also be stopped on reloads/shutdowns/restarts.

### Initializing and stopping PacketEvents

How to initialize PacketEvents
```java
PacketEvents.start(JAVAPLUGIN_INSTANCE);
```
How to stop PacketEvents
```java
PacketEvents.stop();
```

When initializing PacketEvents, PacketEvents needs to do some loading.
Calling the start function does load automatically for you if you haven’t, but I recommend doing it yourself.

```java
PacketEvents.load();
```

You may be wondering where these functions are supposed to be called? 

It is recommended to call the load function when your plugin starts to load.
Call the start function when your plugin enables.
Call the stop function when your plugin disables.

Example:
```java
public class Main extends JavaPlugin 
{
    public void onLoad() {
        PacketEvents.load();
    }

    public void onEnable() {
        PacketEvents.start(this);
    }

    public void onDisable() {
        PacketEvents.stop();
    }
}
```

### Configuring PacketEvents’ settings

PacketEvents is not a plugin, it is an API mainly intended to be shaded in your plugin.
PacketEvents lets you configure some settings inside the API, we don’t have a config, we store your settings in memory.
You therefore need to specify your settings before initializing PacketEvents.(each time plugin enables)

Current Settings:
* Async player injection(default=false, recommended=true)
* Async player uninjection(default=false, recommended=true)
* Default server version(default=1.7.10,recommended=1.7.10)
* Auto resolve client protocol version(default=false, recommended=true)

**What is the async player injection setting?**

The async player injection setting declares if players should be injected synchronously or asynchronously.
Having this setting on will also allow the player to intercept their packets on a separate single thread.
Having this on can improve performance, when lots of players try joining your server at once, and fixes some issues with your server where players will be experiencing higher ping than usual.

`Why is it set to false by default?`

Having this setting on does sacrifice RELOAD support, reloading could flood your console with errors.

**What is the async player uninjection setting?**

The async player uninjection setting declares if players should be uninjected synchronously or asynchronously.
Having this off might cause performance issues at ~50 players or more.

`Why is it set to false by default?` 

Having this setting on does sacrifice RELOAD support, reloading could flood your console with errors.

**What is the default version setting?**

The default version setting is needed if PacketEvents fails to detect your server version.
PacketEvents will set the server version to the version you pass in ONLY if it fails to detect the server version.

`Why is it set to 1.7.10 by default?`

Most 1.7.10 spigot forks don’t let PacketEvents even detect the server version.
This issue mostly occurs on 1.7.10 spigot forks.
This doesn’t mean we support all these 1.7.10 spigot forks, but this feature could help us to support a few more spigot forks.

**What is the auto resolve client protocol version setting?**

The auto resolve client protocol version setting is only useful if you are trying to detect client versions.
At the moment, PacketEvents can only detect your client version if you have ProtocolLib, ViaVersion, or ProtocolSupport available.
If none of these are available, PacketEvents will fail to detect your client’s client version.
So you can use this setting to let PacketEvents assume the client version is the same as the server version.

`Why is this set to false by default?`

Because not all people supporting multiple client versions use either ViaVersion or ProtocolSupport.
This would cause issues if someone had a custom made plugin to support multiple client versions.

### PacketEvents example with settings

```java
public class Main extends JavaPlugin 
{
    public void onLoad() {
        PacketEvents.load();
    }

    public void onEnable() {
        PacketEvents.getSettings().setInjectAsync(true);
        PacketEvents.getSettings().setUninjectAsync(true);

        PacketEvents.getSettings().setDefaultServerVersion(ServerVersion.v_1_7_10);

        PacketEvents.getSettings(). setDoAutoResolveClientProtocolVersion(true);

        PacketEvents.start(this);
    }

    public void onDisable() {
        PacketEvents.stop();
    }
}
```

### How to listen to packets

To listen to packets you need to implement the PacketListener interface in your planned packet listener.
Then we need to register this packet listener.

Here is how to implement a PacketListener.

```java
public class PacketProcessor implements PacketListener
{

}
```

Here is how to register the packet listener.

```java
public class Main extends JavaPlugin
{
    public void onLoad() {
        PacketEvents.load();
    }

    public void onEnable() {
        PacketEvents.start(this);

        PacketEvents.getAPI().getEventManager().registerListener(new PacketProcessor());
    }

    public void onDisable() {
        PacketEvents.stop();
    }
}
```

PacketEvents’ event system is very similar to Bukkit’s event system.
You need to make a method, in this method you need to pass in the event you want to listen to into the argument parameters.
Make sure that you also annotate the method with the ‘PacketHandler’ annotation.

```java
public class PacketProcessor implements PacketListener
{
    @PacketHandler
    public void onPacketReceive(PacketReceiveEvent event) {
        
    }
}
```

Now the onReceive method will be called each time the server receives a packet from the client.

PacketEvents has an efficient system of determining what exact packet was sent.
A few other APIs might use string name comparison, PacketEvents does support that, although it isn’t recommended as PacketEvents has a Packet ID system.
The PacketReceiveEvent has a byte ID that you can access.
PacketEvents has some static constant byte IDs.
It is extremely easy to find the packet you want as the name of the constant bytes are usually very close to the packet name.

Here is how to determine if a ‘Use Entity’ packet was sent.

```java
public class PacketProcessor implements PacketListener
{
    public void onReceive(PacketReceiveEvent event) {
        if(event.getPacketId() == PacketType.Client.USE_ENTITY) {
            //It is a use entity packet
        }
    }

}
```

Now that we have determined what exact packet was sent, what do we do now?
PacketEvents has packet wrappers.
Packet wrappers help us access data from these packets.
PacketEvents does all the dirty work to support all the supported versions and all you need to do is use our wrappers.
Our wrappers are fast and easy to use, and fully documented, have a look at the JavaDoc.
As PacketEvents is relatively new, we don’t every single wrapper, but we but we have wrappers for the most commonly used packets.

```java
public class PacketProcessor implements PacketListener
{
    public void onReceive(PacketReceiveEvent event) {
        if(event.getPacketId() == PacketType.Client.USE_ENTITY) {
            WrappedPacketInUseEntity useEntityPacket = new WrappedPacketInUseEntity(event.getNMSPacket());
            Entity entity = useEntityPacket.getEntity();
            EntityUseAction action = useEntityPacket.getAction();
        }
    }

}
```


PacketEvents has a few other inbuilt packets.
In-built  packets:

* **PacketReceiveEvent** Each time the server receives a packet from the client.

* **PacketSendEvent** Each time the server sends a packet to the client.

* **PlayerInjectEvent** Each time the server injects a client.

* **PlayerUninjectEvent**
Each time the server ejects(“uninjects”) a client.

PacketReceive and PacketSend event are always called async by PacketEvents.

PlayerInjectEvent and PlayerUninjectEvent can be called sync or async.
They therefore have a function called #isAsync(), PacketEvents passes whether the event is being called sync or async in the constructor.

PacketEvents lets you also create your own events, it is real simple.
Just have a look at the PacketReceiveEvent and you should know how to do it.

