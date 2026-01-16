# Examples

This page contains practical examples for common MCWebAPI use cases.

## Getting Started

### Basic Connection

```python
import asyncio
from mcwebapi import MinecraftClient

async def main():
    async with MinecraftClient("ws://localhost:8080") as client:
        # Your code here
        info = await client.server.getInfo()
        print(f"Connected to {info.version}")

if __name__ == "__main__":
    asyncio.run(main())
```

## Player Management

### Give Starting Kit

```python
async def give_starting_kit(player_name: str):
    player = client.get_player(player_name)

    # Check if player is online
    if not await player.isOnline():
        print(f"{player_name} is not online")
        return

    # Give items
    items = [
        ("minecraft:stone_sword", 1),
        ("minecraft:stone_pickaxe", 1),
        ("minecraft:stone_axe", 1),
        ("minecraft:stone_shovel", 1),
        ("minecraft:bread", 32),
        ("minecraft:torch", 64),
        ("minecraft:oak_planks", 64),
    ]

    for item_id, count in items:
        await player.giveItem(item_id, count)

    # Set spawn point
    pos = await player.getPosition()
    await player.sendMessage("§aStarting kit received!")

await give_starting_kit("Steve")
```

### Heal and Feed All Players

```python
async def heal_all_players():
    players = await client.server.getOnlinePlayers()

    for player_name in players:
        player = client.get_player(player_name)
        await player.setHealth(20.0)
        await player.setFood(20)
        await player.setSaturation(5.0)
        await player.sendMessage("§aYou have been healed!")

    await client.server.broadcast("§aAll players healed!")
```

### Teleport All Players to Spawn

```python
async def teleport_all_to_spawn():
    players = await client.server.getOnlinePlayers()

    for player_name in players:
        player = client.get_player(player_name)
        await player.teleport(0.0, 64.0, 0.0)

    await client.server.broadcast("§aTeleported to spawn!")
```

## World Management

### Set Perfect Building Conditions

```python
async def set_building_mode():
    level = client.get_level("world")

    # Set time to noon
    await level.setDayTime(6000)

    # Clear weather
    await level.setWeather(raining=False, thundering=False)

    # Set difficulty to peaceful
    await level.setDifficulty("peaceful")

    await level.sendMessageToAll("§aBuilding mode activated!")
```

### Create a Platform

```python
async def create_platform(center_x: int, center_y: int, center_z: int, size: int):
    level = client.get_level("world")

    half_size = size // 2
    for x in range(center_x - half_size, center_x + half_size + 1):
        for z in range(center_z - half_size, center_z + half_size + 1):
            await level.setBlock("minecraft:stone", x, center_y, z)

    print(f"Created {size}x{size} platform at ({center_x}, {center_y}, {center_z})")

await create_platform(0, 64, 0, 10)
```

### Timed Day/Night Cycle

```python
async def custom_day_night_cycle():
    level = client.get_level("world")

    while True:
        # Day for 10 minutes
        await level.setDayTime(0)
        await level.sendMessageToAll("§eDay has started!")
        await asyncio.sleep(600)

        # Night for 5 minutes
        await level.setDayTime(13000)
        await level.sendMessageToAll("§cNight has fallen!")
        await asyncio.sleep(300)
```

## Entity Management

### Spawn Boss Mob

```python
async def spawn_boss_zombie(x: float, y: float, z: float):
    level = client.get_level("world")
    entity = level.entity

    # Spawn zombie
    result = await entity.spawn("minecraft:zombie", x, y, z)
    zombie_uuid = result.uuid

    # Customize
    await entity.setCustomName(zombie_uuid, "§c§lBOSS ZOMBIE")
    await entity.setGlowing(zombie_uuid, True)
    await entity.setInvulnerable(zombie_uuid, True)

    # Broadcast
    level_obj = client.get_level("world")
    await level_obj.sendMessageToAll("§c§lA boss has spawned!")

    return zombie_uuid

boss_uuid = await spawn_boss_zombie(0.0, 64.0, 0.0)
```

### Clear All Hostile Mobs

```python
async def clear_hostile_mobs():
    level = client.get_level("world")
    entity = level.entity

    hostile_mobs = [
        "minecraft:zombie",
        "minecraft:skeleton",
        "minecraft:creeper",
        "minecraft:spider",
        "minecraft:enderman",
        "minecraft:witch",
    ]

    total_removed = 0
    for mob_type in hostile_mobs:
        mobs = await entity.getEntitiesByType(mob_type)
        for mob in mobs:
            await entity.remove(mob.uuid)
            total_removed += 1

    print(f"Removed {total_removed} hostile mobs")
```

### Mob Launcher

```python
async def launch_mob(mob_type: str, x: float, y: float, z: float):
    level = client.get_level("world")
    entity = level.entity

    # Spawn mob
    result = await entity.spawn(mob_type, x, y, z)
    mob_uuid = result.uuid

    # Launch upward and forward
    await entity.setVelocity(mob_uuid, x=1.0, y=2.0, z=0.0)

    return mob_uuid

# Launch a cow
await launch_mob("minecraft:cow", 0.0, 64.0, 0.0)
```

## Scoreboard & Teams

### Setup PvP Game

```python
async def setup_pvp_game():
    scoreboard = client.scoreboard

    # Create teams
    teams = {
        "red": ("§cRed Team", "red"),
        "blue": ("§9Blue Team", "blue"),
    }

    for team_id, (display_name, color) in teams.items():
        await scoreboard.createTeam(team_id)
        await scoreboard.setTeamDisplayName(team_id, display_name)
        await scoreboard.setTeamColor(team_id, color)
        await scoreboard.setTeamFriendlyFire(team_id, False)
        await scoreboard.setTeamPrefix(team_id, f"§{color[0]}[{team_id.upper()}] ")

    # Create objectives
    await scoreboard.createObjective("kills", "playerKillCount", "§eKills")
    await scoreboard.createObjective("deaths", "deathCount", "§cDeaths")

    # Display
    await scoreboard.setDisplaySlot("sidebar", "kills")
    await scoreboard.setDisplaySlot("list", "deaths")

    print("PvP game setup complete!")

await setup_pvp_game()
```

### Leaderboard Display

```python
async def show_leaderboard(objective_name: str, top_n: int = 10):
    scoreboard = client.scoreboard

    # Get all scores
    scores = await scoreboard.getObjectiveScores(objective_name)

    # Sort by score (descending)
    sorted_scores = sorted(scores.items(), key=lambda x: x[1], reverse=True)[:top_n]

    # Display
    print(f"=== Top {top_n} - {objective_name} ===")
    for rank, (player, score) in enumerate(sorted_scores, 1):
        print(f"{rank}. {player}: {score}")

    # Broadcast to server
    level = client.get_level("world")
    await level.sendMessageToAll(f"§e=== Top {top_n} - {objective_name} ===")
    for rank, (player, score) in enumerate(sorted_scores, 1):
        await level.sendMessageToAll(f"§a{rank}. {player}: §f{score}")

await show_leaderboard("kills")
```

## Advanced Examples

### Auto-Restart Timer

```python
async def auto_restart_timer(minutes: int):
    server = client.server

    # Convert to seconds
    total_seconds = minutes * 60

    # Warning intervals (in seconds)
    warnings = [600, 300, 180, 60, 30, 10, 5, 4, 3, 2, 1]

    for warning_time in warnings:
        if warning_time <= total_seconds:
            # Wait until warning time
            wait_time = total_seconds - warning_time
            if wait_time > 0:
                await asyncio.sleep(wait_time)
                total_seconds = warning_time

            # Send warning
            if warning_time >= 60:
                minutes = warning_time // 60
                await server.broadcast(f"§eServer restart in {minutes} minute(s)!")
            else:
                await server.broadcast(f"§cServer restart in {warning_time} seconds!")

    # Save and stop
    await server.broadcast("§c§lRestarting server now!")
    await server.save()
    await asyncio.sleep(1)
    await server.stop()

# Restart in 10 minutes
await auto_restart_timer(10)
```

### Event Loop Monitor

```python
async def event_monitor():
    """Monitor various server events"""
    server = client.server
    level = client.get_level("world")
    entity = level.entity

    previous_players = set()
    previous_entity_count = 0

    while True:
        # Check for player joins/leaves
        current_players = set(await server.getOnlinePlayers())

        # New joins
        joined = current_players - previous_players
        for player_name in joined:
            await server.broadcast(f"§a{player_name} joined the game!")
            player = client.get_player(player_name)
            await player.sendMessage("§eWelcome to the server!")

        # Leaves
        left = previous_players - current_players
        for player_name in left:
            await server.broadcast(f"§c{player_name} left the game!")

        previous_players = current_players

        # Check entity count
        current_entity_count = await entity.getEntityCount()
        if current_entity_count > 500:  # Warning threshold
            await server.broadcast(f"§eWarning: High entity count ({current_entity_count})")

        previous_entity_count = current_entity_count

        # Wait before next check
        await asyncio.sleep(1)

# Run monitor
await event_monitor()
```

### Custom Command System

```python
async def handle_custom_command(player_name: str, command: str, args: list):
    """Handle custom commands"""
    player = client.get_player(player_name)

    if command == "heal":
        await player.setHealth(20.0)
        await player.setFood(20)
        await player.sendMessage("§aYou have been healed!")

    elif command == "fly":
        # Give slow falling effect for 60 seconds
        await player.addEffect("minecraft:slow_falling", 1200, 0)
        await player.sendMessage("§aFly mode activated!")

    elif command == "kit":
        kit_name = args[0] if args else "starter"
        # Give kit based on name
        await give_starting_kit(player_name)

    elif command == "spawn":
        await player.teleport(0.0, 64.0, 0.0)
        await player.sendMessage("§aTeleported to spawn!")

    elif command == "day":
        level = client.get_level("world")
        await level.setDayTime(6000)
        await level.sendMessageToAll(f"§e{player_name} set time to day!")

    else:
        await player.sendMessage(f"§cUnknown command: {command}")

# Example usage
await handle_custom_command("Steve", "heal", [])
```

## See Also

- [API Documentation](Home) - Complete API reference
- [Block Operations](Block-Operations) - Block manipulation
- [Entity Management](Entity-Management) - Entity control
- [Player Operations](Player-Operations) - Player management
- [Level Management](Level-Management) - World settings
- [Scoreboard](Scoreboard) - Scoreboard system
- [Server Management](Server-Management) - Server administration
