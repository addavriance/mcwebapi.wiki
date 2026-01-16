# Scoreboard

The `Scoreboard` class provides methods for managing scoreboards, including objectives, teams, and scores.

## Getting Started

```python
scoreboard = client.scoreboard
```

## Objectives

### Create/Remove Objectives

```python
# Create objective
await scoreboard.createObjective(
    name="kills",
    criteria_id="playerKillCount",
    display_name="Total Kills"
)

# Remove objective
await scoreboard.removeObjective("kills")
```

**Common Criteria IDs:**
- `dummy` - Manual score tracking
- `playerKillCount` - Player kills
- `deathCount` - Deaths
- `totalKillCount` - Total kills (mobs + players)
- `health` - Current health (0-20)
- `xp` - Experience points
- `level` - Experience level
- `food` - Food level
- `air` - Air level (underwater)
- `armor` - Armor points

### Get Objectives

```python
# Get all objectives
objectives = await scoreboard.getObjectives()
for obj in objectives:
    print(f"{obj.name}: {obj.display_name} ({obj.criteria})")

# Get specific objective
obj = await scoreboard.getObjective("kills")
```

### Display Slots

```python
# Set display slot
await scoreboard.setDisplaySlot("sidebar", "kills")
await scoreboard.setDisplaySlot("belowName", "health")
await scoreboard.setDisplaySlot("list", "deaths")

# Clear display slot
await scoreboard.setDisplaySlot("sidebar", None)

# Get all display slots
slots = await scoreboard.getDisplaySlots()
```

**Display Slots:**
- `sidebar` - Right side of screen
- `list` - Player list (Tab menu)
- `belowName` - Below player names

## Scores

### Get/Set Scores

```python
# Get score
score = await scoreboard.getScore("kills", "Steve")

# Set score
await scoreboard.setScore("kills", "Steve", 10)

# Add to score
await scoreboard.addScore("kills", "Steve", 1)

# Reset score for objective
await scoreboard.resetScore("kills", "Steve")

# Reset all scores for target
await scoreboard.resetAllScores("Steve")
```

### Get Multiple Scores

```python
# Get all scores for a target
scores = await scoreboard.getScores("Steve")
for objective, value in scores.items():
    print(f"{objective}: {value}")

# Get all scores for an objective
scores = await scoreboard.getObjectiveScores("kills")
for target, value in scores.items():
    print(f"{target}: {value}")
```

## Teams

### Create/Remove Teams

```python
# Create team
await scoreboard.createTeam("red_team")

# Remove team
await scoreboard.removeTeam("red_team")
```

### Get Teams

```python
# Get all teams
teams = await scoreboard.getTeams()
for team in teams:
    print(f"{team.name}: {len(team.members)} members")

# Get specific team
team = await scoreboard.getTeam("red_team")
```

### Manage Team Members

```python
# Add player to team
await scoreboard.addPlayerToTeam("red_team", "Steve")

# Remove player from team
await scoreboard.removePlayerFromTeam("Steve")
```

### Team Customization

```python
# Set display name
await scoreboard.setTeamDisplayName("red_team", "§cRed Team")

# Set color
await scoreboard.setTeamColor("red_team", "red")

# Set prefix/suffix
await scoreboard.setTeamPrefix("red_team", "§c[RED] ")
await scoreboard.setTeamSuffix("red_team", " §7[Warrior]")
```

**Valid Colors:**
- `black`, `dark_blue`, `dark_green`, `dark_aqua`
- `dark_red`, `dark_purple`, `gold`, `gray`
- `dark_gray`, `blue`, `green`, `aqua`
- `red`, `light_purple`, `yellow`, `white`

### Team Settings

```python
# Set friendly fire
await scoreboard.setTeamFriendlyFire("red_team", False)

# Set see friendly invisibles
await scoreboard.setTeamSeeFriendlyInvisibles("red_team", True)
```

## Examples

### Kill Counter System

```python
# Create kills objective
await scoreboard.createObjective(
    name="kills",
    criteria_id="playerKillCount",
    display_name="§eKills"
)

# Display on sidebar
await scoreboard.setDisplaySlot("sidebar", "kills")

# Initialize scores for online players
server = client.server
players = await server.getOnlinePlayers()
for player_name in players:
    await scoreboard.setScore("kills", player_name, 0)
```

### Team PvP Setup

```python
# Create teams
teams = [
    ("red", "§cRed Team", "red"),
    ("blue", "§9Blue Team", "blue"),
]

for team_id, display_name, color in teams:
    await scoreboard.createTeam(team_id)
    await scoreboard.setTeamDisplayName(team_id, display_name)
    await scoreboard.setTeamColor(team_id, color)
    await scoreboard.setTeamFriendlyFire(team_id, False)

# Create objectives
await scoreboard.createObjective("kills", "playerKillCount", "Kills")
await scoreboard.createObjective("deaths", "deathCount", "Deaths")

# Display
await scoreboard.setDisplaySlot("sidebar", "kills")
await scoreboard.setDisplaySlot("list", "deaths")
```

### Health Display

```python
# Create health objective
await scoreboard.createObjective(
    name="health",
    criteria_id="health",
    display_name="§c❤"
)

# Display below names
await scoreboard.setDisplaySlot("belowName", "health")
```

### Leaderboard System

```python
# Get top 10 players by kills
scores = await scoreboard.getObjectiveScores("kills")
sorted_scores = sorted(scores.items(), key=lambda x: x[1], reverse=True)[:10]

print("=== Top 10 Kills ===")
for rank, (player, kills) in enumerate(sorted_scores, 1):
    print(f"{rank}. {player}: {kills} kills")
```

## See Also

- [Player Operations](Player-Operations) - Player scores
- [Server Management](Server-Management) - Server-wide operations
- [Examples](Examples) - More code examples
