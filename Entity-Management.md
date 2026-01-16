# Entity Management

The `Entity` class provides methods for spawning, controlling, and managing entities in the Minecraft world.

## Getting Started

```python
# Get entity API for a specific level
level = client.get_level("world")
entity = level.entity
```

## Methods

### spawn

Spawn an entity at specific coordinates.

```python
result = await entity.spawn(
    entity_type_id="minecraft:zombie",
    x=10.5, y=64.0, z=20.5
)
print(f"Spawned entity UUID: {result.uuid}")
```

**Parameters:**
- `entity_type_id` (str): Namespaced ID of the entity type
- `x` (float): X coordinate
- `y` (float): Y coordinate
- `z` (float): Z coordinate

**Common Entity Type IDs:**

Hostile Mobs:
- `minecraft:zombie` - Zombie
- `minecraft:skeleton` - Skeleton
- `minecraft:creeper` - Creeper
- `minecraft:spider` - Spider
- `minecraft:enderman` - Enderman
- `minecraft:witch` - Witch

Passive Mobs:
- `minecraft:cow` - Cow
- `minecraft:pig` - Pig
- `minecraft:sheep` - Sheep
- `minecraft:chicken` - Chicken
- `minecraft:villager` - Villager
- `minecraft:horse` - Horse

Boss Mobs:
- `minecraft:ender_dragon` - Ender Dragon
- `minecraft:wither` - Wither

Other Entities:
- `minecraft:item` - Dropped item
- `minecraft:arrow` - Arrow
- `minecraft:boat` - Boat
- `minecraft:minecart` - Minecart
- `minecraft:armor_stand` - Armor stand

**Returns:** `EntitySpawnResult` with UUID

---

### remove

Remove an entity without triggering death effects.

```python
await entity.remove(entity_uuid="550e8400-e29b-41d4-a716-446655440000")
```

**Parameters:**
- `entity_uuid` (str): UUID of the entity

**Returns:** `bool` - True if successful

---

### kill

Kill an entity, triggering death effects and item drops.

```python
await entity.kill(entity_uuid="550e8400-e29b-41d4-a716-446655440000")
```

**Parameters:**
- `entity_uuid` (str): UUID of the entity

**Returns:** `bool` - True if successful

---

### getInfo

Get detailed information about an entity.

```python
info = await entity.getInfo(entity_uuid="550e8400-e29b-41d4-a716-446655440000")
print(f"Type: {info.type}, Health: {info.health}")
```

**Parameters:**
- `entity_uuid` (str): UUID of the entity

**Returns:** `EntityInfo` object

---

### getPosition

Get the current position of an entity.

```python
pos = await entity.getPosition(entity_uuid="550e8400-e29b-41d4-a716-446655440000")
print(f"Position: x={pos.x}, y={pos.y}, z={pos.z}")
```

**Parameters:**
- `entity_uuid` (str): UUID of the entity

**Returns:** `Position` object with x, y, z coordinates

---

### teleport

Teleport an entity to specific coordinates.

```python
await entity.teleport(
    entity_uuid="550e8400-e29b-41d4-a716-446655440000",
    x=0.0, y=64.0, z=0.0
)
```

**Parameters:**
- `entity_uuid` (str): UUID of the entity
- `x` (float): Target X coordinate
- `y` (float): Target Y coordinate
- `z` (float): Target Z coordinate

**Returns:** `bool` - True if successful

---

### setVelocity

Set the velocity of an entity.

```python
# Launch entity upward
await entity.setVelocity(
    entity_uuid="550e8400-e29b-41d4-a716-446655440000",
    x=0.0, y=1.0, z=0.0
)
```

**Parameters:**
- `entity_uuid` (str): UUID of the entity
- `x` (float): X velocity
- `y` (float): Y velocity (positive = upward)
- `z` (float): Z velocity

**Returns:** `bool` - True if successful

---

### getCustomName / setCustomName

Get or set an entity's custom name.

```python
# Set custom name
await entity.setCustomName(
    entity_uuid="550e8400-e29b-41d4-a716-446655440000",
    name="Boss Zombie"
)

# Get custom name
name = await entity.getCustomName(entity_uuid="550e8400-e29b-41d4-a716-446655440000")
```

**Returns:**
- `setCustomName`: `bool` - True if successful
- `getCustomName`: `str` - Custom name or empty string

---

### setGlowing

Make an entity glow with an outline.

```python
# Enable glow
await entity.setGlowing(
    entity_uuid="550e8400-e29b-41d4-a716-446655440000",
    glowing=True
)
```

**Parameters:**
- `entity_uuid` (str): UUID of the entity
- `glowing` (bool): True to enable, False to disable

**Returns:** `bool` - True if successful

---

### setInvulnerable

Make an entity invulnerable to damage.

```python
await entity.setInvulnerable(
    entity_uuid="550e8400-e29b-41d4-a716-446655440000",
    invulnerable=True
)
```

**Parameters:**
- `entity_uuid` (str): UUID of the entity
- `invulnerable` (bool): True to make invulnerable

**Returns:** `bool` - True if successful

---

### setFireTicks

Set how long an entity will be on fire.

```python
# Set entity on fire for 10 seconds (200 ticks)
await entity.setFireTicks(
    entity_uuid="550e8400-e29b-41d4-a716-446655440000",
    ticks=200
)

# Extinguish fire
await entity.setFireTicks(
    entity_uuid="550e8400-e29b-41d4-a716-446655440000",
    ticks=0
)
```

**Parameters:**
- `entity_uuid` (str): UUID of the entity
- `ticks` (int): Fire duration in ticks (20 ticks = 1 second, 0 = extinguish)

**Returns:** `bool` - True if successful

---

### getEntitiesInRadius

Get all entities within a radius from a point.

```python
entities = await entity.getEntitiesInRadius(
    x=0.0, y=64.0, z=0.0,
    radius=10.0
)
for ent in entities:
    print(f"Found {ent.type} at {ent.uuid}")
```

**Parameters:**
- `x` (float): Center X coordinate
- `y` (float): Center Y coordinate
- `z` (float): Center Z coordinate
- `radius` (float): Search radius in blocks

**Returns:** List of `EntitySummary` objects

---

### getEntitiesByType

Get all entities of a specific type.

```python
zombies = await entity.getEntitiesByType("minecraft:zombie")
print(f"Found {len(zombies)} zombies")
```

**Parameters:**
- `entity_type_id` (str): Namespaced ID of the entity type

**Returns:** List of `EntitySummary` objects

---

### getAllEntities

Get all entities in the level.

```python
all_entities = await entity.getAllEntities()
print(f"Total entities: {len(all_entities)}")
```

**Returns:** List of `EntitySummary` objects

---

### getEntityCount / getEntityCountByType

Get entity counts.

```python
# Total count
total = await entity.getEntityCount()

# Count by type
zombie_count = await entity.getEntityCountByType("minecraft:zombie")
```

**Returns:** `int` - Entity count

---

## Examples

### Spawning a Named Boss Mob

```python
# Spawn a zombie
result = await entity.spawn("minecraft:zombie", 0.0, 64.0, 0.0)
zombie_uuid = result.uuid

# Customize it
await entity.setCustomName(zombie_uuid, "§cBoss Zombie")
await entity.setGlowing(zombie_uuid, True)
await entity.setInvulnerable(zombie_uuid, True)
```

### Finding and Removing All Zombies

```python
zombies = await entity.getEntitiesByType("minecraft:zombie")
for zombie in zombies:
    await entity.remove(zombie.uuid)
print(f"Removed {len(zombies)} zombies")
```

### Creating a Mob Launcher

```python
# Spawn a creeper
result = await entity.spawn("minecraft:creeper", 0.0, 64.0, 0.0)
creeper_uuid = result.uuid

# Launch it into the air
await entity.setVelocity(creeper_uuid, x=1.0, y=2.0, z=0.0)
```

### Cleaning Up Entities in Radius

```python
# Find all entities near spawn
entities = await entity.getEntitiesInRadius(
    x=0.0, y=64.0, z=0.0,
    radius=50.0
)

# Remove items and hostile mobs
for ent in entities:
    if ent.type in ["minecraft:item", "minecraft:zombie", "minecraft:skeleton"]:
        await entity.remove(ent.uuid)
```

## See Also

- [Player Operations](Player-Operations) - Player-specific entity operations
- [Examples](Examples) - More code examples
- [ID Reference](ID-Reference) - Complete list of entity type IDs
