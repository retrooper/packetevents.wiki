### PacketEvents 1.2.2 Beta API Examples

Main class example


```java
import me.purplex.packetevents.PacketEvents;
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

public class MainExample extends JavaPlugin {
    @Override
    public void onEnable() {
        /**
         * Should the ServerTickEvent ever get called?
         */
        final boolean serverTickEventEnabled = true;

        /**
         * Starts the servertickevent repeating task (if enabled)
         * and registers onJoin and onQuit events to inject and uninject players.
         * The first argument is an instance to your Main Class,
         * The second argument is a boolean whether the servertickevent should ever get called
         */
        PacketEvents.setup(this, serverTickEventEnabled);


        /**
         * Register TestExample's PacketListener
         */
        PacketEvents.getPacketManager().registerListener(new TestExample());


        /**
         * Register TestExample's bukkit Listener
         */
        Bukkit.getPluginManager().registerEvents(new TestExample(), this);
    }

    @Override
    public void onDisable() {
        /**
         * Stops server tick event task if enabled
         */
        PacketEvents.cleanup(this);
    }

}
```

Custom event example

```java
import me.purplex.packetevents.event.PacketEvent;
import org.bukkit.Location;
import org.bukkit.entity.Player;

/**
 * Example packetevent
 * Make sure to initiate the super timestamp variable,
 * if you want to use the getTimestamp() function
 */
public class CustomMoveEvent extends PacketEvent {
    private final Player player;
    private Location to, from;
    private boolean cancelled;

    public CustomMoveEvent(final Player player, final Location to, final Location from) {
        this.player = player;
        this.to = to;
        this.from = from;
        this.cancelled = false;

        //IMPORTANT to initialize the timestamp variable
        this.timestamp = (System.nanoTime() / 1000000);
    }

    @Override
    public long getTimestamp() {
        return super.getTimestamp();
    }

    public void setCancelled(boolean cancelled) {
        this.cancelled = cancelled;
    }

    public boolean isCancelled() {
        return this.cancelled;
    }

    public Player getPlayer() {
        return player;
    }

    public Location getTo() {
        return to;
    }

    public Location getFrom() {
        return from;
    }

    public void setTo(Location loc) {
        this.to = loc;
    }

    public void setFrom(Location loc) {
        this.from = from;
    }

}
```

PacketListener example

```java
import me.purplex.packetevents.PacketEvents;
import me.purplex.packetevents.enums.EntityUseAction;
import me.purplex.packetevents.enums.PlayerDigType;
import me.purplex.packetevents.event.PacketEvent;
import me.purplex.packetevents.event.impl.PacketReceiveEvent;
import me.purplex.packetevents.event.impl.PacketSendEvent;
import me.purplex.packetevents.event.impl.ServerTickEvent;
import me.purplex.packetevents.event.handler.PacketHandler;
import me.purplex.packetevents.event.listener.PacketListener;
import me.purplex.packetevents.packet.Packet;
import me.purplex.packetevents.packetwrappers.in.*;
import org.bukkit.Location;
import org.bukkit.entity.Entity;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerMoveEvent;

/**
 * Implementing PacketListener to listen to packets and packetevents' custom events.
 * Implementing org.bukkit.event.Listener to listen to bukkit's events
 */
public class TestExample implements PacketListener, Listener {
    /**
     * How to register a packet listener?
     * <p>
     * PacketEvents.getPacketManager().registerListener(new TestExample());
     */

    /**
     * How to unregister a packet listener?
     * PacketEvents.getPacketManager().unregisterListener(new TestExample());
     */

    private int tick;

    /**
     * Only listen to the onPacketReceive
     *
     * @param e
     */
    @PacketHandler
    public void onPacketReceive(PacketReceiveEvent e) {
        final Player p = e.getPlayer();
        final long timestamp = e.getTimestamp();
        //ONLY CLIENT PACKETS ALLOWED HERE!
        switch (e.getPacketName()) {
            case Packet.Client.USE_ENTITY:
                final WrappedPacketPlayInUseEntity useEntity = new WrappedPacketPlayInUseEntity(e.getPacket());
                final Entity entity = useEntity.entity;
                if (useEntity.action == EntityUseAction.ATTACK) {
                    final double dist = entity.getLocation().distanceSquared(p.getLocation());
                    //p.sendMessage("dist: " + dist);
                }
                break;
            case Packet.Client.ABILITIES:
                //1.8 packet style
                final WrappedPacketPlayInAbilities abilities = new WrappedPacketPlayInAbilities(e.getPacket());
                final boolean a = abilities.a;
                final boolean b = abilities.b;
                final boolean c = abilities.c;
                final boolean d = abilities.d;
                final float eFloat = abilities.e;
                final float fFloat = abilities.f;
                break;
            case Packet.Client.BLOCK_DIG:
                //Custom PlayerDigType enum
                final WrappedPacketPlayInBlockDig blockDig = new WrappedPacketPlayInBlockDig(e.getPacket());
                final PlayerDigType type = blockDig.digType;
                break;
            case Packet.Client.FLYING:
                final WrappedPacketPlayInFlying flying = new WrappedPacketPlayInFlying(e.getPacket());
                final float pitch = flying.pitch;
                final float yaw = flying.yaw;
                final boolean hasPos = flying.hasPos;
                final boolean hasLook = flying.hasLook;
                break;
            case Packet.Client.POSITION:
                final WrappedPacketPlayInFlying.WrappedPacketPlayInPosition position =
                        new WrappedPacketPlayInFlying.WrappedPacketPlayInPosition(e.getPacket());
                final boolean isPos = position.hasPos; //true
                break;
            case Packet.Client.POSITION_LOOK:
                final WrappedPacketPlayInFlying.WrappedPacketPlayInPosition_Look position_look =
                        new WrappedPacketPlayInFlying.WrappedPacketPlayInPosition_Look(e.getPacket());
                final boolean isLook = position_look.hasLook; //true
                break;
            case Packet.Client.CHAT:
                final WrappedPacketPlayInChat chat = new WrappedPacketPlayInChat(e.getPacket());
                final String message = chat.message;
                //System.out.println("YOU SAID: " + message);
        }
    }

    @PacketHandler
    public void onPacketSend(PacketSendEvent e) {
        if (e.getPacketName().equals(Packet.Server.KEEP_ALIVE)) {

        }
    }

    @PacketHandler
    public void onCustomMove(CustomMoveEvent e) {
        double distance = e.getTo().distanceSquared(e.getFrom());
    }

    /**
     * Another way to listen to packets
     *
     * @param e
     */
    @PacketHandler
    public void onPacket(PacketEvent e) {
        if (e instanceof PacketSendEvent) {
            final PacketSendEvent p = (PacketSendEvent) e;
            final Player targetPlayer = p.getPlayer();
            final Object rawNMSPacket = p.getPacket();
            final long timestamp = p.getTimestamp();
        } else if (e instanceof CustomMoveEvent) {
            final CustomMoveEvent event = (CustomMoveEvent) e;
            final Player player = event.getPlayer();
            final Location to = event.getTo();
            final Location from = event.getFrom();
        } else if (e instanceof ServerTickEvent) {
            final ServerTickEvent event = (ServerTickEvent) e;
            final int currentTick = event.getCurrentTick();
            //will be true once a second
            if(event.hasOneSecondPassed()) {

            }
        }
    }


    /**
     * Update the CustomMoveEvent event
     *
     * @param e
     */
    @EventHandler
    public void onMove(PlayerMoveEvent e) {
        CustomMoveEvent customMoveEvent = new CustomMoveEvent(e.getPlayer(), e.getTo(), e.getFrom());
        e.setCancelled(customMoveEvent.isCancelled());
        PacketEvents.getPacketManager().callEvent(customMoveEvent);

        if (e.getTo() != customMoveEvent.getTo()) {
            e.setTo(customMoveEvent.getTo());
        }
        if (e.getFrom() != customMoveEvent.getFrom()) {
            e.setFrom(customMoveEvent.getFrom());
        }
    }

    /**
     * Only listen to server tick (if enabled)
     *
     * @param e
     */
    @PacketHandler
    public void onServerTick(ServerTickEvent e) {

    }

}
```