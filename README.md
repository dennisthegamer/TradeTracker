# TradeTracker

A Minecraft mod for Fabric and NeoForge that automatically tracks and analyzes all Villager and Wandering Trader trades, calculating emerald profit/loss in real-time with a detailed trade history and HUD overlay.

## Features

- Automatic trade detection and recording for Villagers and Wandering Traders
- Real-time emerald profit/loss calculation with 100+ item value mappings
- HUD overlay with full and compact display modes
- Dedicated trade history screen with filtering and sorting
- Session management with start/pause/resume controls
- Optional session persistence across world closes
- Flash effects for profitable and losing trades
- Full in-game config screen (YACL + ModMenu)
- Client-side only - no server required

## Compatibility

There is a separate download for every Minecraft version – pick the file that matches your game version and mod loader.

| Minecraft | Fabric | NeoForge | Java |
|---|:---:|:---:|:---:|
| 26.4 | ✅ | ✅¹ | 25+ |
| 26.3 | ✅ | ✅ | 25+ |
| 26.2 | ✅ | ✅ | 25+ |
| 26.1 – 26.1.2 | ✅ | 26.1.2 only | 25+ |

¹ Requires NeoForge 26.4.0.0-beta or newer.

- **Fabric API** – required on Fabric
- **YACL** (YetAnotherConfigLib) – optional, adds the in-game config screen
- **Mod Menu** – optional, Fabric only: opens the config screen from the mod list
- **Server** – client-side only, not needed on the server

## Download

Download the latest release from [Modrinth](https://modrinth.com/mod/tradetracker) or [GitHub Releases](https://github.com/DennisTheGamer/TradeTracker/releases).

## Installation

1. Install [Fabric Loader](https://fabricmc.net/use/)
2. Download [Fabric API](https://modrinth.com/mod/fabric-api)
3. Download [ModMenu](https://modrinth.com/mod/modmenu) and [YACL](https://modrinth.com/mod/yacl)
4. Download TradeTracker (this mod)
5. Place all JAR files in your `mods` folder
6. Launch Minecraft

## Configuration

Open the config screen via ModMenu. Available settings:

- **General** - Enable/disable mod, session persistence, Wandering Trader tracking
- **HUD** - Freely placeable position (drag editor with presets), opacity (0-100%), scale (50-150%), visibility mode
- **Session** - Session summary display

Keybinds are listed under **Controls > TradeTracker**:
- `T` - Toggle compact HUD mode
- `G` - Open trade history screen
- `J` - Start/pause/resume session

Config file is saved at `config/tradetracker.json`.

## Building from Source

```bash
git clone https://github.com/DennisTheGamer/TradeTracker.git
cd TradeTracker
./gradlew build
```

The compiled JAR will be in `build/libs/`.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Credits

- **Author**: Dennis_thegamer
- **Built with**: Fabric, NeoForge, Fabric API, YACL, ModMenu

## Support

- Report bugs on [GitHub Issues](https://github.com/DennisTheGamer/TradeTracker/issues)
- Visit the [Modrinth page](https://modrinth.com/mod/tradetracker) for more information
