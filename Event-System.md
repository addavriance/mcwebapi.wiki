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

| Event Decorator | Event Name | Description |
|-----------------|------------|-------------|
| `@PlayerJoinEvent` | `player.join` | Player joins server |
| `@PlayerQuitEvent` | `player.quit` | Player leaves server |
| `@PlayerChatEvent` | `player.chat` | Player sends chat message |
| `@PlayerDeathEvent` | `player.death` | Player dies |
| `@BlockBreakEvent` | `player.block_break` | Block is broken |
| `@BlockPlaceEvent` | `player.block_place` | Block is placed |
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
