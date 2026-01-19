# Level Management

The `Level` class provides methods for managing world/dimension properties including blocks, time, weather, spawn point, and world border.

## Getting Started

```python
# Get level by identifier
level = api.Level("minecraft:overworld")  # or "minecraft:the_nether", "minecraft:the_end"
```

## Block Operations

### Get/Set Blocks

```python
# Get block type
block_type = await level.getBlock(x=10, y=64, z=20)

# Set block
await level.setBlock(block_id="minecraft:diamond_block", x=10, y=64, z=20)

# Get detailed block state
block_state = await level.getBlockState(x=10, y=64, z=20)
print(f"Block: {block_state.type}, Properties: {block_state.properties}")
```

## Time Management

### Day/Night Cycle

```python
# Get current time
time = await level.getDayTime()

# Set time
await level.setDayTime(0)      # Dawn
await level.setDayTime(6000)   # Noon
await level.setDayTime(12000)  # Dusk
await level.setDayTime(18000)  # Midnight

# Check time of day
is_day = await level.isDay()
is_night = await level.isNight()

# Get total world time
total_time = await level.getTotalTime()

# Get moon phase (0-7)
moon_phase = await level.getMoonPhase()
```

## Weather

```python
# Get weather
weather = await level.getWeather()
print(f"Raining: {weather.raining}, Thunder: {weather.thundering}")

# Set weather
await level.setWeather(raining=False, thundering=False)  # Clear
await level.setWeather(raining=True, thundering=False)   # Rain
await level.setWeather(raining=True, thundering=True)    # Storm
```

## World Properties

### Difficulty

```python
# Get difficulty
difficulty = await level.getDifficulty()

# Set difficulty
await level.setDifficulty("peaceful")
await level.setDifficulty("easy")
await level.setDifficulty("normal")
await level.setDifficulty("hard")
```

### Spawn Point

```python
# Get spawn point
spawn = await level.getSpawnPoint()
print(f"Spawn: x={spawn.x}, y={spawn.y}, z={spawn.z}, angle={spawn.angle}")

# Set spawn point
await level.setSpawnPoint(x=0, y=64, z=0, angle=0.0)
```

### World Seed

```python
seed = await level.getSeed()
print(f"World seed: {seed}")
```

## World Border

```python
# Get world border
border = await level.getWorldBorder()
print(f"Center: ({border.center_x}, {border.center_z}), Size: {border.size}")

# Set world border
await level.setWorldBorder(center_x=0.0, center_z=0.0, size=1000.0)
```

## Terrain & Height

### Get Height

```python
# Get height at coordinates
height = await level.getHeight(x=10, z=20, heightmap_type="MOTION_BLOCKING")
```

**Heightmap Types:**
- `MOTION_BLOCKING` - Highest block that blocks motion or contains fluid
- `MOTION_BLOCKING_NO_LEAVES` - Like MOTION_BLOCKING but ignoring leaves
- `OCEAN_FLOOR` - Highest solid block
- `WORLD_SURFACE` - Highest non-air block

### Light Level

```python
light_level = await level.getLightLevel(x=10, y=64, z=20)
print(f"Light level: {light_level}")
```

## Chunks

```python
# Get chunk info
chunk_info = await level.getChunkInfo(chunk_x=0, chunk_z=0)

# Load/unload chunks
await level.loadChunk(chunk_x=5, chunk_z=5)
await level.unloadChunk(chunk_x=5, chunk_z=5)
```

## Players & Entities

```python
# Get players in world
players = await level.getPlayers()
player_count = await level.getPlayerCount()

# Get entities in world
entities = await level.getEntities()
entity_count = await level.getEntityCount()
```

## Other Operations

### Send Message to All

```python
await level.sendMessageToAll("Server announcement!")
```

### Create Explosion

```python
# Create explosion at coordinates
await level.explode(
    x=10.0, y=64.0, z=20.0,
    power=4.0,  # TNT = 4.0, Creeper = 3.0
    fire=False  # Whether to create fire
)
```

### Get Level Info

```python
# Get complete level information
info = await level.getLevelInfo()
print(f"Name: {info.name}, Difficulty: {info.difficulty}")

# Get available levels
levels = await level.getAvailableLevels()
```

## Examples

### Set Up Perfect Building Conditions

```python
# Clear weather
await level.setWeather(raining=False, thundering=False)

# Set to noon
await level.setDayTime(6000)

# Set to peaceful
await level.setDifficulty("peaceful")

print("Perfect building conditions set!")
```

### Create a Timed Event

```python
import asyncio

async def day_night_cycle_event():
    # Wait for night
    while await level.isDay():
        await asyncio.sleep(1)

    await level.sendMessageToAll("Night has fallen! Monsters are spawning!")

    # Wait for day
    while await level.isNight():
        await asyncio.sleep(1)

    await level.sendMessageToAll("The sun has risen! You survived the night!")
```

### Controlled Explosion Show

```python
# Create fireworks-like explosions
import asyncio

for i in range(5):
    await level.explode(
        x=float(i * 10), y=100.0, z=0.0,
        power=2.0,
        fire=False
    )
    await asyncio.sleep(0.5)
```

## See Also

- [Block Operations](Block-Operations) - Detailed block manipulation
- [Entity Management](Entity-Management) - Entity operations in levels
- [Examples](Examples) - More code examples
