# Server Management

The `Server` class provides methods for server administration, monitoring, and player management.

## Getting Started

```python
server = client.server
```

## Server Information

### Basic Info

```python
# Get complete server info
info = await server.getInfo()
print(f"Version: {info.version}")
print(f"Online: {info.online}/{info.max_players}")

# Get specific properties
version = await server.getVersion()
brand = await server.getBrand()  # e.g., "Paper", "Spigot", "Vanilla"
motd = await server.getMotd()
```

### Performance Monitoring

```python
# Get TPS (ticks per second)
tps = await server.getTPS()
print(f"TPS: {tps:.2f}")

# Get uptime (in milliseconds)
uptime = await server.getUptime()
uptime_seconds = uptime / 1000

# Get memory usage
memory = await server.getMemoryUsage()
print(f"Used: {memory.used} MB / {memory.max} MB")
print(f"Free: {memory.free} MB")
```

## Player Management

### Get Players

```python
# Get player count
online_count = await server.getOnlinePlayerCount()
max_players = await server.getMaxPlayers()

# Get player names
players = await server.getOnlinePlayers()
for name in players:
    print(f"- {name}")

# Get player UUIDs
uuids = await server.getOnlinePlayerUUIDs()
```

### Broadcasting

```python
# Broadcast message to all players
await server.broadcast("§aServer announcement!")
```

## Server Settings

### Difficulty

```python
# Get difficulty
difficulty = await server.getDifficulty()

# Set difficulty
await server.setDifficulty("peaceful")
await server.setDifficulty("easy")
await server.setDifficulty("normal")
await server.setDifficulty("hard")

# Check if hardcore
is_hardcore = await server.isHardcore()
```

### Game Mode

```python
# Get default game mode
gamemode = await server.getDefaultGameMode()

# Set default game mode
await server.setDefaultGameMode("survival")
await server.setDefaultGameMode("creative")
await server.setDefaultGameMode("adventure")
await server.setDefaultGameMode("spectator")
```

## Command Execution

```python
# Execute server command
result = await server.executeCommand("say Hello, World!")
if result.success:
    print(f"Command output: {result.output}")
```

## Whitelist

```python
# Get whitelist
whitelist = await server.getWhitelist()

# Check if whitelist is enabled
enabled = await server.isWhitelistEnabled()

# Enable/disable whitelist
await server.setWhitelistEnabled(True)
await server.setWhitelistEnabled(False)
```

## Operators & Bans

```python
# Get operators
operators = await server.getOperators()

# Get banned players
banned_players = await server.getBannedPlayers()

# Get banned IPs
banned_ips = await server.getBannedIPs()
```

## Server Control

### Save Worlds

```python
# Save all worlds
await server.save()
print("All worlds saved!")
```

### Stop Server

```python
# Stop the server
await server.stop()
```

## Examples

### Server Status Monitor

```python
import asyncio

async def monitor_server():
    while True:
        # Get server stats
        tps = await server.getTPS()
        memory = await server.getMemoryUsage()
        online = await server.getOnlinePlayerCount()
        max_players = await server.getMaxPlayers()

        # Print status
        print(f"TPS: {tps:.2f} | "
              f"Players: {online}/{max_players} | "
              f"Memory: {memory.used}/{memory.max} MB")

        # Warning if TPS is low
        if tps < 18.0:
            await server.broadcast("§eWarning: Server TPS is low!")

        await asyncio.sleep(30)  # Check every 30 seconds

# Run monitor
await monitor_server()
```

### Welcome Message System

```python
import asyncio

# Track previously seen players
seen_players = set()

async def welcome_new_players():
    while True:
        current_players = set(await server.getOnlinePlayers())

        # Find new players
        new_players = current_players - seen_players

        for player_name in new_players:
            # Send welcome message
            player = client.get_player(player_name)
            await player.sendMessage("§aWelcome to the server!")

            # Broadcast join
            await server.broadcast(f"§e{player_name} joined the server!")

        # Update seen players
        seen_players.update(current_players)

        await asyncio.sleep(1)
```

### Auto-Save System

```python
import asyncio

async def auto_save():
    while True:
        # Wait 5 minutes
        await asyncio.sleep(300)

        # Save worlds
        await server.save()

        # Notify players
        await server.broadcast("§aWorlds saved!")
```

### Performance Warning System

```python
async def performance_monitor():
    while True:
        memory = await server.getMemoryUsage()
        memory_percent = (memory.used / memory.max) * 100

        if memory_percent > 90:
            await server.broadcast("§cWarning: High memory usage!")

        tps = await server.getTPS()
        if tps < 15.0:
            await server.broadcast(f"§cWarning: Low TPS ({tps:.1f})")

        await asyncio.sleep(10)
```

### Scheduled Restart

```python
import asyncio

async def scheduled_restart():
    # Warning countdown
    warnings = [600, 300, 180, 60, 30, 10, 5, 4, 3, 2, 1]

    for seconds in warnings:
        await server.broadcast(f"§eServer restart in {seconds} seconds!")

        if seconds > 1:
            await asyncio.sleep(warnings[warnings.index(seconds) - 1] - seconds
                                if warnings.index(seconds) > 0
                                else 600 - seconds)

    # Save and stop
    await server.save()
    await server.broadcast("§cRestarting server...")
    await asyncio.sleep(1)
    await server.stop()
```

## See Also

- [Player Operations](Player-Operations) - Individual player management
- [Command Execution](Command-Execution) - Running commands
- [Examples](Examples) - More code examples
