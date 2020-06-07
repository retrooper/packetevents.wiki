### Learning PacketEvents API (1.2.8 version)

(Unfinished docs)

Let us start with the basics.

First we need to register our plugin to be able to use PacketEvents.

```java
PacketEvents.setup(INSTANCE, false);
```
In the first argument of the setup function we pass in the bukkit main plugin instance.
And in the second argument we are passing in whether we want to start the server timer tick task.
If we pass in false, we won't be able to use the ServerTickEvent.

It is recommended to call this in your onEnable function.

```java
@Override
public void onEnable() {
    PacketEvents.setup(INSTANCE, false);
}
```

