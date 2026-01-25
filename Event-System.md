# Event System

The Event System allows you to subscribe to Minecraft game events using Python decorators and handle them asynchronously in real-time.

## Overview

MCWebAPI provides a powerful event system that lets you react to in-game events as they happen:
- **Decorator-based** - Simple `@PlayerChatEvent` syntax
- **Type-safe** - Events come with typed dataclasses
- **Async handlers** - Non-blocking event processing
- **Multiple handlers** - Register multiple callbacks per event
- **Error isolation** - Failures in one handler don't affect others

## Quick Start

```python
import asyncio
from mcwebapi import MinecraftAPI
from mcwebapi.events import PlayerChatEvent, PlayerJoinEvent

@PlayerChatEvent
async def on_chat(event):
    print(f"{event.player_name}: {event.message}")

@PlayerJoinEvent
async def on_join(event):
    print(f"Welcome {event.player_name}!")

async def main():
    async with MinecraftAPI() as api:
        events = api.events()
        await events.start()

        # Keep the connection alive
        try:
            while True:
                await asyncio.sleep(1)
        except KeyboardInterrupt:
            print("\nStopping...")

asyncio.run(main())
```

## Available Events

### Player Events

#### Player Join
Triggered when a player joins the server.

```python
from mcwebapi.events import PlayerJoinEvent

@PlayerJoinEvent
async def on_player_join(event):
    print(f"{event.player_name} joined the server")
    print(f"UUID: {event.player_uuid}")
    print(f"Dimension: {event.dimension}")
    print(f"Timestamp: {event.timestamp}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `dimension` (str) - Dimension the player joined in
- `timestamp` (int) - Unix timestamp

#### Player Quit
Triggered when a player leaves the server.

```python
from mcwebapi.events import PlayerQuitEvent

@PlayerQuitEvent
async def on_player_quit(event):
    print(f"{event.player_name} left the server")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `timestamp` (int) - Unix timestamp

#### Player Chat
Triggered when a player sends a chat message.

```python
from mcwebapi.events import PlayerChatEvent

@PlayerChatEvent
async def on_chat(event):
    if "!hello" in event.message:
        player = api.Player(event.player_name)
        await player.sendMessage("Hello back!")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `message` (str) - Chat message content
- `timestamp` (int) - Unix timestamp

#### Player Death
Triggered when a player dies.

```python
from mcwebapi.events import PlayerDeathEvent

@PlayerDeathEvent
async def on_death(event):
    print(f"{event.player_name} died: {event.death_message}")
    print(f"Position: ({event.position.x}, {event.position.y}, {event.position.z})")
    if event.killer:
        print(f"Killed by: {event.killer}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `death_message` (str) - Death message text
- `position` (Position) - Death location with x, y, z coordinates
- `killer` (str | None) - Name of killer, if applicable
- `timestamp` (int) - Unix timestamp

#### Player Damage
Triggered when a player takes damage.

```python
from mcwebapi.events import PlayerDamageEvent

@PlayerDamageEvent
async def on_damage(event):
    print(f"{event.player_name} took {event.damage_amount:.1f} damage from {event.damage_source}")
    if event.attacker:
        print(f"Attacked by: {event.attacker}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `damage_amount` (float) - Amount of damage dealt
- `damage_source` (str) - Source of damage (e.g., "fall", "mob", "fire")
- `attacker` (str | None) - Name of attacker, if applicable
- `position` (Position) - Location where damage occurred
- `dimension` (str) - Dimension where damage occurred
- `timestamp` (int) - Unix timestamp

#### Player Attack Entity
Triggered when a player attacks an entity.

```python
from mcwebapi.events import PlayerAttackEntityEvent

@PlayerAttackEntityEvent
async def on_attack(event):
    entity_name = event.entity_type.split(":")[-1]
    weapon_name = event.weapon.split(":")[-1]
    print(f"{event.player_name} attacked {entity_name} with {weapon_name}")
    print(f"Damage: {event.damage_amount:.1f}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `entity_type` (str) - Type of entity attacked
- `entity_uuid` (str) - Entity's UUID
- `damage_amount` (float) - Damage dealt
- `weapon` (str) - Weapon used (e.g., "minecraft:diamond_sword", "minecraft:hand")
- `position` (Position) - Location of attack
- `dimension` (str) - Dimension where attack occurred
- `timestamp` (int) - Unix timestamp

#### Player Use Item
Triggered when a player finishes using an item (eating food, drinking potions, etc.).

```python
from mcwebapi.events import PlayerUseItemEvent

@PlayerUseItemEvent
async def on_use_item(event):
    item_name = event.item_type.split(":")[-1]
    print(f"{event.player_name} used {item_name}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `item_type` (str) - Type of item used
- `item_count` (int) - Number of items
- `position` (Position) - Location where item was used
- `dimension` (str) - Dimension where item was used
- `timestamp` (int) - Unix timestamp

#### Player Dimension Change
Triggered when a player changes dimensions (Nether portal, End portal, etc.).

```python
from mcwebapi.events import PlayerDimensionChangeEvent

@PlayerDimensionChangeEvent
async def on_dimension_change(event):
    from_dim = event.from_dimension.split(":")[-1]
    to_dim = event.to_dimension.split(":")[-1]
    print(f"{event.player_name} traveled from {from_dim} to {to_dim}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `from_dimension` (str) - Origin dimension
- `to_dimension` (str) - Destination dimension
- `timestamp` (int) - Unix timestamp

#### Player Respawn
Triggered when a player respawns after death.

```python
from mcwebapi.events import PlayerRespawnEvent

@PlayerRespawnEvent
async def on_respawn(event):
    spawn_type = "bed" if event.is_bed_spawn else "world spawn"
    print(f"{event.player_name} respawned at {spawn_type}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `position` (Position) - Respawn location
- `dimension` (str) - Dimension where player respawned
- `is_bed_spawn` (bool) - True if respawned at bed, False if world spawn
- `timestamp` (int) - Unix timestamp

#### Player Item Pickup
Triggered when a player picks up an item from the ground.

```python
from mcwebapi.events import PlayerItemPickupEvent

@PlayerItemPickupEvent
async def on_pickup(event):
    item_name = event.item_type.split(":")[-1]
    print(f"{event.player_name} picked up {event.item_count}x {item_name}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `item_type` (str) - Type of item picked up
- `item_count` (int) - Number of items picked up
- `position` (Position) - Location of pickup
- `dimension` (str) - Dimension where pickup occurred
- `timestamp` (int) - Unix timestamp

#### Player Item Drop
Triggered when a player drops an item.

```python
from mcwebapi.events import PlayerItemDropEvent

@PlayerItemDropEvent
async def on_drop(event):
    item_name = event.item_type.split(":")[-1]
    print(f"{event.player_name} dropped {event.item_count}x {item_name}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `item_type` (str) - Type of item dropped
- `item_count` (int) - Number of items dropped
- `position` (Position) - Location where item was dropped
- `dimension` (str) - Dimension where drop occurred
- `timestamp` (int) - Unix timestamp

#### Player Interact Block
Triggered when a player right-clicks a block.

```python
from mcwebapi.events import PlayerInteractBlockEvent

@PlayerInteractBlockEvent
async def on_interact(event):
    block_name = event.block_type.split(":")[-1]
    print(f"{event.player_name} interacted with {block_name}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `block_type` (str) - Type of block interacted with
- `position` (Position) - Block location
- `hand` (str) - Hand used ("MAIN_HAND" or "OFF_HAND")
- `dimension` (str) - Dimension where interaction occurred
- `timestamp` (int) - Unix timestamp

#### Player Advancement
Triggered when a player earns an advancement/achievement.

```python
from mcwebapi.events import PlayerAdvancementEvent

@PlayerAdvancementEvent
async def on_advancement(event):
    print(f"{event.player_name} earned: {event.advancement_title}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `advancement_id` (str) - Advancement identifier
- `advancement_title` (str) - Display name of advancement
- `dimension` (str) - Dimension where advancement was earned
- `timestamp` (int) - Unix timestamp

### Block Events

#### Block Break
Triggered when a player breaks a block.

```python
from mcwebapi.events import BlockBreakEvent

@BlockBreakEvent
async def on_break(event):
    print(f"{event.player_name} broke {event.block_type}")
    print(f"At: ({event.position.x}, {event.position.y}, {event.position.z})")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `block_type` (str) - Type of block broken (e.g., "minecraft:stone")
- `position` (Position) - Block position
- `dimension` (str) - Dimension where block was broken
- `timestamp` (int) - Unix timestamp

#### Block Place
Triggered when a player places a block.

```python
from mcwebapi.events import BlockPlaceEvent

@BlockPlaceEvent
async def on_place(event):
    print(f"{event.player_name} placed {event.block_type}")
    print(f"Replaced: {event.replaced_block}")
```

**Event Data:**
- `player_name` (str) - Player's username
- `player_uuid` (str) - Player's UUID
- `block_type` (str) - Type of block placed
- `position` (Position) - Block position
- `replaced_block` (str) - Block that was replaced (usually "minecraft:air")
- `dimension` (str) - Dimension where block was placed
- `timestamp` (int) - Unix timestamp

### Entity Events

#### Entity Spawn
Triggered when an entity spawns in the world.

```python
from mcwebapi.events import EntitySpawnEvent

@EntitySpawnEvent
async def on_spawn(event):
    if event.entity_type == "minecraft:creeper":
        print(f"Creeper spawned at ({event.position.x}, {event.position.y}, {event.position.z})")
```

**Event Data:**
- `entity_type` (str) - Type of entity (e.g., "minecraft:zombie")
- `entity_uuid` (str) - Entity's UUID
- `position` (Position) - Spawn position
- `dimension` (str) - Dimension where entity spawned
- `timestamp` (int) - Unix timestamp

**Note:** This event fires for all entities including items, projectiles, and mobs. You may want to filter by `entity_type`.

#### Entity Death
Triggered when an entity dies.

```python
from mcwebapi.events import EntityDeathEvent

@EntityDeathEvent
async def on_entity_death(event):
    print(f"{event.entity_type} died")
    if event.killer:
        print(f"Killed by: {event.killer}")
```

**Event Data:**
- `entity_type` (str) - Type of entity
- `entity_uuid` (str) - Entity's UUID
- `position` (Position) - Death position
- `dimension` (str) - Dimension where entity died
- `killer` (str | None) - Name of killer, if applicable
- `timestamp` (int) - Unix timestamp

**Note:** Player deaths trigger `PlayerDeathEvent`, not this event.

## Advanced Usage

### Multiple Handlers

You can register multiple handlers for the same event:

```python
@PlayerChatEvent
async def log_chat(event):
    # Log all messages
    with open("chat.log", "a") as f:
        f.write(f"{event.player_name}: {event.message}\n")

@PlayerChatEvent
async def handle_commands(event):
    # Handle commands
    if event.message.startswith("!"):
        # Process command
        pass
```

Both handlers will be called for each chat message.

### Accessing API in Handlers

Store a reference to the API to use it in event handlers:

```python
api = None

@PlayerJoinEvent
async def welcome_player(event):
    player = api.Player(event.player_name)
    await player.sendMessage(f"Welcome, {event.player_name}!")
    await player.giveItem("minecraft:diamond", 1)

async def main():
    global api
    async with MinecraftAPI() as api:
        events = api.events()
        await events.start()
        # Keep running
        while True:
            await asyncio.sleep(1)
```

### Low-Level API

For custom or unlisted events, use the low-level `@event` decorator:

```python
from mcwebapi.events import event

@event("custom.my_event")
async def on_custom(event_data):
    # event_data is a raw dictionary
    print(f"Custom event: {event_data}")
```

### Manual Subscription

You can also manually subscribe to events:

```python
async def my_handler(event_data):
    print(f"Player joined: {event_data.player_name}")

async with MinecraftAPI() as api:
    events = api.events()

    # Manual registration
    from mcwebapi.events.types import PlayerJoinEventData
    events.register_handler("player.join", my_handler, PlayerJoinEventData)

    # Manual subscription
    await events.subscribe("player.join")
```

## Error Handling

Errors in event handlers are isolated - if one handler fails, others continue to run:

```python
@PlayerChatEvent
async def risky_handler(event):
    # If this crashes, other handlers still work
    result = some_risky_operation()

@PlayerChatEvent
async def safe_handler(event):
    # This will always run, even if risky_handler fails
    print("This message will appear")
```

Errors are logged but don't stop the event system.

## Position Object

Many events include a `position` field with coordinates:

```python
@PlayerDeathEvent
async def on_death(event):
    x = event.position.x
    y = event.position.y
    z = event.position.z
    print(f"Death at ({x}, {y}, {z})")
```

**Position fields:**
- `x` (float) - X coordinate
- `y` (float) - Y coordinate
- `z` (float) - Z coordinate

## Practical Examples

### Combat Statistics Tracker

Track player combat statistics using damage and attack events:

```python
from collections import defaultdict
from mcwebapi.events import PlayerDamageEvent, PlayerAttackEntityEvent, PlayerDeathEvent

stats = defaultdict(lambda: {"damage_dealt": 0, "damage_taken": 0, "kills": 0})

@PlayerDamageEvent
async def track_damage_taken(event):
    stats[event.player_name]["damage_taken"] += event.damage_amount

@PlayerAttackEntityEvent
async def track_damage_dealt(event):
    stats[event.player_name]["damage_dealt"] += event.damage_amount

@PlayerDeathEvent
async def track_kills(event):
    if event.killer:
        stats[event.killer]["kills"] += 1
```

### Item Economy Monitor

Monitor item flow in your server:

```python
from mcwebapi.events import PlayerItemPickupEvent, PlayerItemDropEvent

item_flow = defaultdict(lambda: {"picked": 0, "dropped": 0})

@PlayerItemPickupEvent
async def on_pickup(event):
    item_flow[event.item_type]["picked"] += event.item_count

@PlayerItemDropEvent
async def on_drop(event):
    item_flow[event.item_type]["dropped"] += event.item_count
```

### Dimension Travel Logger

Log player dimension changes:

```python
from mcwebapi.events import PlayerDimensionChangeEvent

@PlayerDimensionChangeEvent
async def log_travel(event):
    from_dim = event.from_dimension.split(":")[-1]
    to_dim = event.to_dimension.split(":")[-1]
    print(f"[{event.timestamp}] {event.player_name}: {from_dim} -> {to_dim}")
```

## Complete Example: Chat Bot

```python
import asyncio
from mcwebapi import MinecraftAPI
from mcwebapi.events import PlayerJoinEvent, PlayerChatEvent

api = None

@PlayerJoinEvent
async def welcome_player(event):
    player = api.Player(event.player_name)
    await player.sendMessage(f"Welcome {event.player_name}!")
    await player.sendMessage("Type !help for commands")

@PlayerChatEvent
async def handle_commands(event):
    player = api.Player(event.player_name)
    message = event.message.strip()

    if message == "!help":
        await player.sendMessage("Commands: !help, !heal, !day, !tp <x> <y> <z>")

    elif message == "!heal":
        await player.setHealth(20.0)
        await player.sendMessage("You have been healed!")

    elif message == "!day":
        level = api.Level("minecraft:overworld")
        await level.setDayTime(6000)
        await player.sendMessage("Time set to day!")

    elif message.startswith("!tp "):
        try:
            parts = message.split()
            x, y, z = map(float, parts[1:4])
            await player.teleport(x, y, z)
            await player.sendMessage(f"Teleported to {x}, {y}, {z}")
        except:
            await player.sendMessage("Usage: !tp <x> <y> <z>")

async def main():
    global api
    async with MinecraftAPI() as api:
        events = api.events()
        await events.start()

        print("Chat bot is running!")
        try:
            while True:
                await asyncio.sleep(1)
        except KeyboardInterrupt:
            print("\nStopping...")

asyncio.run(main())
```

## Event Types Reference

### Player Events
| Event Decorator | Event Name | Description |
|-----------------|------------|-------------|
| `@PlayerJoinEvent` | `player.join` | Player joins server |
| `@PlayerQuitEvent` | `player.quit` | Player leaves server |
| `@PlayerChatEvent` | `player.chat` | Player sends chat message |
| `@PlayerDeathEvent` | `player.death` | Player dies |
| `@PlayerDamageEvent` | `player.damage` | Player takes damage |
| `@PlayerAttackEntityEvent` | `player.attack_entity` | Player attacks entity |
| `@PlayerUseItemEvent` | `player.use_item` | Player uses item (food, potion, etc.) |
| `@PlayerDimensionChangeEvent` | `player.dimension_change` | Player changes dimensions |
| `@PlayerRespawnEvent` | `player.respawn` | Player respawns |
| `@PlayerItemPickupEvent` | `player.item_pickup` | Player picks up item |
| `@PlayerItemDropEvent` | `player.item_drop` | Player drops item |
| `@PlayerInteractBlockEvent` | `player.interact_block` | Player right-clicks block |
| `@PlayerAdvancementEvent` | `player.advancement` | Player earns advancement |

### Block Events
| Event Decorator | Event Name | Description |
|-----------------|------------|-------------|
| `@BlockBreakEvent` | `player.block_break` | Block is broken |
| `@BlockPlaceEvent` | `player.block_place` | Block is placed |

### Entity Events
| Event Decorator | Event Name | Description |
|-----------------|------------|-------------|
| `@EntitySpawnEvent` | `entity.spawn` | Entity spawns |
| `@EntityDeathEvent` | `entity.death` | Entity dies |

## Tips

- **Performance**: Events are only serialized if there are active subscribers
- **Filtering**: For high-frequency events like entity spawns, filter by type to reduce overhead
- **Async**: All handlers must be async functions (`async def`)
- **Global state**: Use global variables or closures to access the API in handlers
- **Cleanup**: Event subscriptions are automatically cleaned up on disconnect

## See Also

- [Examples](Examples) - More event system examples
- [Player Operations](Player-Operations) - Player API methods
- [Server Management](Server-Management) - Server administration
