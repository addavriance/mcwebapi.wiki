# MCWebAPI Documentation

Welcome to the MCWebAPI documentation! This is an asynchronous Python API for interacting with Minecraft servers via WebSocket.

## Overview

MCWebAPI provides a comprehensive, async-first Python interface for controlling Minecraft servers through WebSocket connections. It allows you to manage players, entities, blocks, worlds, scoreboards, and server settings programmatically.

## Features

- **Asynchronous API** - Built with `asyncio` for efficient, non-blocking operations
- **Event System** - Subscribe to game events with decorators (`@PlayerChatEvent`, `@PlayerJoinEvent`, etc.)
- **WebSocket Communication** - Real-time bidirectional communication with Minecraft servers
- **Comprehensive Coverage** - Control all aspects of your Minecraft server:
  - Player management (inventory, health, position, effects)
  - Entity spawning and manipulation
  - Block placement and modification
  - World/Level settings (time, weather, difficulty)
  - Scoreboard operations (objectives, teams, scores)
  - Server administration (commands, settings, monitoring)
- **Type Hints** - Full type annotations for better IDE support
- **Easy to Use** - Intuitive object-oriented interface

## Quick Start

### Installation

```bash
pip install mcwebapi
```

### Basic Example

```python
import asyncio
from mcwebapi import MinecraftClient

async def main():
    # Connect to the Minecraft server
    async with MinecraftClient("ws://localhost:8080") as client:
        # Get server information
        server = client.server
        info = await server.getInfo()
        print(f"Server: {info.version}, Players: {info.online}/{info.max_players}")

        # Give items to a player
        player = client.get_player("Steve")
        await player.giveItem("minecraft:diamond", 64)
        await player.sendMessage("You received 64 diamonds!")

        # Spawn an entity
        level = client.get_level("world")
        entity = level.entity
        result = await entity.spawn("minecraft:zombie", 0.0, 64.0, 0.0)
        print(f"Spawned entity: {result.uuid}")

if __name__ == "__main__":
    asyncio.run(main())
```

## Documentation Sections

### API Reference
- **[Event System](Event-System)** - Subscribe to game events with decorators
- **[Player Operations](Player-Operations)** - Managing players, inventory, and effects
- **[Block Operations](Block-Operations)** - Working with blocks and inventories
- **[Entity Management](Entity-Management)** - Spawning and controlling entities
- **[Level Management](Level-Management)** - Controlling world settings
- **[Scoreboard](Scoreboard)** - Managing objectives, teams, and scores
- **[Server Management](Server-Management)** - Server administration and monitoring
- **[Command Execution](Command-Execution)** - Executing server commands

### Guides
- **[Examples](Examples)** - Common use cases and code examples
- **[ID Reference](ID-Reference)** - List of common item, block, entity, and effect IDs

## Requirements

- Python 3.8+
- Minecraft Server with WebSocket API support
- `websockets` library (installed automatically)

## Support

For issues, questions, or contributions, please visit our [GitHub repository](https://github.com/addavriance/mcwebapi).

## License

This project is licensed under the MIT License - see the LICENSE file for details.
