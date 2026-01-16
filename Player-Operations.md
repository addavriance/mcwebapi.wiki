# Player Operations

The `Player` class provides comprehensive methods for managing players, their inventory, health, position, effects, and more.

## Getting Started

```python
# Get player by name or UUID
player = client.get_player("Steve")
```

## Health & Food

### Health Management

```python
# Get/set health
health = await player.getHealth()
await player.setHealth(20.0)  # Full health

# Get max health
max_health = await player.getMaxHealth()
```

### Food & Saturation

```python
# Get/set food level (0-20)
food = await player.getFood()
await player.setFood(20)  # Full food bar

# Get/set saturation
saturation = await player.getSaturation()
await player.setSaturation(5.0)
```

## Position & Teleportation

### Get Position

```python
# Get full position
pos = await player.getPosition()
print(f"Player at x={pos.x}, y={pos.y}, z={pos.z}")

# Get individual coordinates
x = await player.getX()
y = await player.getY()
z = await player.getZ()
```

### Teleport

```python
# Teleport to coordinates
await player.teleport(x=0.0, y=64.0, z=0.0)

# Teleport to another player
await player.teleportTo("Alex")

# Teleport to dimension
await player.teleportToDimension("minecraft:the_nether", 0.0, 64.0, 0.0)
```

**Dimension IDs:**
- `minecraft:overworld` - The main world
- `minecraft:the_nether` - The Nether
- `minecraft:the_end` - The End

### Rotation & Velocity

```python
# Get/set rotation
rotation = await player.getRotation()
await player.setRotation(yaw=0.0, pitch=0.0)

# Get/set velocity
velocity = await player.getVelocity()
await player.setVelocity(x=0.0, y=1.0, z=0.0)  # Launch upward
```

## Game Mode & Experience

### Game Mode

```python
# Get current game mode
mode = await player.getGameMode()

# Set game mode
await player.setGameMode("creative")
await player.setGameMode("survival")
await player.setGameMode("adventure")
await player.setGameMode("spectator")
```

### Experience

```python
# Get experience
exp = await player.getExperience()
print(f"Level: {exp.level}, Points: {exp.points}")

# Set experience level
await player.setExperience(level=30)
```

## Inventory Management

### Get Inventory

```python
inventory = await player.getInventory()
for item in inventory:
    print(f"Slot {item.slot}: {item.type} x{item.count}")
```

### Give Items

```python
# Give items to player
await player.giveItem("minecraft:diamond", 64)
await player.giveItem("minecraft:golden_apple", 1)
await player.giveItem("minecraft:iron_sword", 1)
```

**Common Item IDs:**

Tools & Weapons:
- `minecraft:diamond_sword`, `minecraft:diamond_pickaxe`
- `minecraft:bow`, `minecraft:arrow`
- `minecraft:trident`

Armor:
- `minecraft:diamond_helmet`, `minecraft:diamond_chestplate`
- `minecraft:diamond_leggings`, `minecraft:diamond_boots`

Resources:
- `minecraft:diamond`, `minecraft:emerald`
- `minecraft:gold_ingot`, `minecraft:iron_ingot`

Food:
- `minecraft:golden_apple`, `minecraft:enchanted_golden_apple`
- `minecraft:cooked_beef`, `minecraft:bread`

Special:
- `minecraft:ender_pearl`, `minecraft:ender_eye`
- `minecraft:totem_of_undying`, `minecraft:elytra`

### Clear Inventory

```python
await player.clearInventory()
```

### Get Armor & Ender Chest

```python
# Get equipped armor
armor = await player.getArmor()

# Get ender chest inventory
ender_chest = await player.getEnderChest()
```

## Potion Effects

### Add Effects

```python
# Add effect: addEffect(effect_id, duration_ticks, amplifier)
await player.addEffect("minecraft:speed", 600, 1)  # Speed II for 30 seconds
await player.addEffect("minecraft:regeneration", 200, 0)  # Regen I for 10 seconds
await player.addEffect("minecraft:night_vision", 6000, 0)  # Night Vision for 5 minutes
```

**Common Effect IDs:**

Positive:
- `minecraft:speed`, `minecraft:strength`, `minecraft:regeneration`
- `minecraft:resistance`, `minecraft:fire_resistance`
- `minecraft:water_breathing`, `minecraft:night_vision`
- `minecraft:invisibility`, `minecraft:jump_boost`
- `minecraft:absorption`, `minecraft:saturation`

Negative:
- `minecraft:slowness`, `minecraft:mining_fatigue`, `minecraft:weakness`
- `minecraft:poison`, `minecraft:wither`, `minecraft:blindness`
- `minecraft:nausea`, `minecraft:hunger`

### Get/Clear Effects

```python
# Get active effects
effects = await player.getEffects()
for effect in effects:
    print(f"{effect.type}: Level {effect.amplifier + 1}, {effect.duration} ticks")

# Clear all effects
await player.clearEffects()
```

## Advancements

### Grant/Revoke Advancements

```python
# Grant advancement
await player.grantAdvancement("minecraft:story/mine_stone")
await player.grantAdvancement("minecraft:story/enter_the_nether")

# Revoke advancement
await player.revokeAdvancement("minecraft:story/mine_diamond")

# Get all advancements
advancements = await player.getAdvancements()
```

**Common Advancement IDs:**
- `minecraft:story/mine_stone` - Stone Age
- `minecraft:story/mine_diamond` - Diamonds!
- `minecraft:story/enter_the_nether` - We Need to Go Deeper
- `minecraft:story/enter_the_end` - The End?
- `minecraft:nether/find_fortress` - A Terrible Fortress

## Scoreboard

```python
# Get/set score for objective
score = await player.getScore("kills")
await player.setScore("kills", 10)
```

## Player Information

### Basic Info

```python
# Get player UUID
uuid = await player.getUUID()

# Check if online
online = await player.isOnline()

# Get ping
ping = await player.getPing()

# Get current world
world = await player.getWorld()

# Get complete player info
info = await player.getPlayerInfo()
```

### Send Message & Kick

```python
# Send message to player
await player.sendMessage("Hello, player!")

# Kick player
await player.kick("Server maintenance")
```

## Examples

### Give Starting Kit

```python
# Give a new player a starting kit
await player.giveItem("minecraft:stone_sword", 1)
await player.giveItem("minecraft:stone_pickaxe", 1)
await player.giveItem("minecraft:bread", 16)
await player.giveItem("minecraft:torch", 64)

await player.sendMessage("Welcome! Here's your starting kit.")
```

### Heal and Feed Player

```python
await player.setHealth(20.0)
await player.setFood(20)
await player.setSaturation(5.0)
await player.sendMessage("You have been healed!")
```

### Apply Buff Effects

```python
# Apply 5-minute buffs
duration = 6000  # 5 minutes in ticks

await player.addEffect("minecraft:speed", duration, 1)  # Speed II
await player.addEffect("minecraft:strength", duration, 1)  # Strength II
await player.addEffect("minecraft:regeneration", duration, 0)  # Regen I
await player.sendMessage("Buffs applied!")
```

### Teleport Party

```python
# Teleport all players to spawn
server = client.server
player_names = await server.getOnlinePlayers()

for name in player_names:
    p = client.get_player(name)
    await p.teleport(0.0, 64.0, 0.0)
```

## See Also

- [Entity Management](Entity-Management) - Entity operations
- [Server Management](Server-Management) - Server-wide player management
- [Examples](Examples) - More code examples
- [ID Reference](ID-Reference) - Complete list of item and effect IDs
