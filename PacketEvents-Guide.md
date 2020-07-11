### Learning PacketEvents API Guide (1.5.3 version)

Guide started by [@GladUrBad](https://github.com/gladurbad), maintained and updated by [@retrooper](https://github.com/retrooper)

Check out an [Example Project using PacketEvents with *Maven*](https://github.com/retrooper/packetevents-example)

### Learn PacketEvents' basics

**--Loading, Starting and Stopping PacketEvents in your Main class--**

The packetevents API needs to be loaded, then started when your plugin enables, then should be stopped when you plugin disables.


Example:
```java
public class Main extends JavaPlugin {
```
Once you are in your main class, you need to add some code into your onEnable method, which looks like this:
```java
@Override
public void onEnable() {
     //we will add some code in here
}
```

Add these lines of code.
```java
PacketEvents.load();
PacketEvents.start(this);
```
What this will do is load and then start PacketEvents on your plugin.

PacketEvents can also be loaded in Bukkit’s onLoad() function in your main class, it is actually recommended to rather use that for loading, and use the onEnable function for starting packetevents.

```java
@Override
public void onLoad() {
   PacketEvents.load();
}

@Override
public void onEnable() {
    PacketEvents.start(this);
}
```
In your onDisable method, add this line of code.
```java
PacketEvents.stop();
```

**--Creating PacketListener with PacketEvents--**

When you want to listen to packets, you will need to do the following:

First, make your class you want to listen to packets from. 
```java
public class MyPacketHandler {
```
Next, implement PacketListener.
```java
public class MyPacketHandler implements PacketListener {
```
You need to register your PacketListener to let PacketEvents know, that your listener exists.
To register a packet listener, use this line of code.
```java
PacketEvents.getAPI().getEventManager().registerListener(LISTENER);
```
Replace LISTENER with an instance to your packet listener.
Listening to packets won’t work if you don’t register!

Great, you almost know how to listen to incoming/outgoing packets! Now, let’s make methods to listen to incoming packets, and another method to listen to outgoing packets. 
Create a method for receiving packets named whatever you want in the following fashion. 

The method in this example will be called "onPacketReceive".
```java
@PacketHandler
public void onPacketReceive(PacketReceiveEvent event) { /
     //listen to incoming packets here
}
```
Next, create another method to listen to outgoing packets.
```java
@PacketHandler
public void onPacketSend(PacketSendEvent event) {
   //listen to outgoing packets here
}
```

You can also listen to both, including incoming/outgoing in one method if you'd like.
```java
@PacketHandler
public void onPacket(PacketEvent event) {
   if(event instanceof PacketReceiveEvent) {
        //incoming packets here
   } else if(event instanceof PacketSendEvent) {
        //outgoing packets here
   }
   else if(event instanceof PlayerInjectEvent) {
        /**
        custom event called when the player is injected
       */
   }
}
```
Great, you are now listening to all incoming/outgoing packets! But what if we only want to listen to a certain packet?

**--Listening to specific packets--**

In our methods we made earlier in our Packet Listening class, we can listen to all incoming and outgoing packets. What if you want to listen to specific packets? Here's how:

In your onPacketReceive method, you can check if the packet from the PacketReceiveEvent is a specific packet, by adding the following if statement:
```java
if(e.getPacketId() == PacketType.Client./** packet here/ ) {
}
```

In your onPacketSend method, you can check if the packet from the PacketSendEvent is a specific packet, by adding the following if statement:
```java
if(e.getPacketId() == PacketType.Server./** packet here*/ ) {
}
```

ALL incoming packets will stem from PacketType.Client.NAME

All outgoing packets will stem from Packet.Server.NAME

Great, now you can listen to specific packets! But what if you want to get the information from those packets? Wrappers!

**--Using Packet Wrappers to obtain information--**

Going back to our Packet Listening class, we made the methods to listen to incoming/outgoing packets, and even specific ones. But we need to obtain information from them too sometimes. You can use the packet wrappers to save you the inconvenience of having to use reflection for each packet. PacketEvents saves you the time by having convenient packet wrappers.

But how do we use them?
First, choose a packet you want to get information from. For this example, we will listen to the Packet.Client.USE_ENTITY.
This packet is sent when the player interacts with an entity.

First, make sure you are listening in the right method. As you can see, the use entity packet is sent from the client, not the server. That is why it starts with Packet.Client.. Therefore, we will have to put it in our onPacketReceive method.
```java
@PacketHandler
public void onPacketReceive(PacketReceiveEvent event) {
    if(event.getPacketId() == PacketType.Client.USE_ENTITY) { /** check if the packet from the event is the packet you want to listen to.*/
      WrappedPacketInUseEntity packet = new WrappedPacketInUseEntity(e.getNMSPacket()); //creating the wrapper
      Entity entity = packet.getEntity(); //getting data from packet
      int entityID = packet.getEntityId();
      EntityUseAction action = packet.getAction();
      if(action == EntityUseAction.ATTACK) {
         //do something
      }
    }
}  
```
Great! Now you know how to retrieve information safely and conveniently using PacketEvents' packet wrappers. You can apply this same concept to the server packets. But what if you want to send packets to a player? PacketEvents makes it easy.

**--Sending Packets to players--**

You can choose to send packets to players whenever you please. You can call it in any method, you don't need to use the methods for listening to packets. Here is how to do that. Let's say that I want to make the players arm swing.

First, you want to make a packet wrapper for the packet you would like to send. Since I want to make the players arm swing, I have to send the WrappedPacketOutAnimation packet. I have to make it like so:
```java
WrappedPacketOutAnimation packet = new WrappedPacketOutAnimation(PLAYER, EntityAnimationType.SWING_MAIN_ARM);
```
The packet wrapper needs to know the player you are going to send the packet to. For WrappedPacketOutAnimation, it also needs to know what EntityAnimationType you want to send, so I am sending EntityAnimationType.SWING_MAIN_ARM. What this code does essentially, is make the specified player swing their main arm.

You can also send Abilities packets.
```java
WrappedPacketOutAbilities abilities = new WrappedPacketOutAbilities(IS_VULNERABLE, IS_FLYING, ALLOW_FLIGHT, CAN_BUILD_INSTANTLY, FLY_SPEED, WALK_SPEED);
```

You can also send update health packets.
```java
WrappedPacketOutUpdateHealth updateHealth = new WrappedPacketOutUpdateHealth(HEALTH, FOOD, FOOD_SATURATION);
```
Next, we can send the packet.
```java
PacketEvents.getAPI().getPlayerUtils().sendPacket(PLAYER, SENDABLE_WRAPPER); /** must be a server side wrapper */
```


Great! You now know how to send packets to players!













