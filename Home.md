# NexusCore  
### <sub><gradient style>Core framework plugin powering your Minecraft network</sub>

> **NexusCore** is the central foundation plugin for your server ecosystem — managing admin utilities, update checks, GUI menus, help overrides, and modular command registration with style.

---

## Features

**Core Framework**
- Centralized `/nexus` command hub with GUI access  
- Dynamic command registry system (no manual plugin.yml clutter)  
- Modular package structure for scalability

**Smart Help System**
- Overrides `/help NexusCore` and `/? NexusCore`  
- Interactive Help Book UI and in-game GuideBook  
- Rich MiniMessage formatting with gradients  

**Admin Utilities**
- `/nexus reload` – reload configuration files  
- `/nexus version` – show plugin + build information  
- Integrated update checker (Spigot + BuiltByBit)

**Polished UX**
- Gradient-styled console + chat messages  
- Animated GUI menus (`SettingsMenu`, `CommandsMenu`, etc.)  
- Clickable reopen prompts and book-style UIs  

**Built-in Essentials Commands**
- `/feed`, `/heal`, `/fly`, `/jump`, `/rtp`, and more  
- Modular structure ready for extension via submodules  

---

## Commands

| Command | Aliases | Description |
|----------|----------|-------------|
| `/nexus` | `/nc`, `/ncore`, `/nexuscore` | Opens the main NexusCore GUI |
| `/nexus reload` | — | Reloads configuration and messages |
| `/nexus version` | — | Shows version and resource info |
| `/feed`, `/heal`, `/fly`, `/jump` | — | Core utility commands |

## Permissions
| Permission | Default | Description |
|-------------|----------|-------------|
| `nexuscore.use` | true | Allows `/nexus` in-game |
| `nexuscore.reload` | op | Allows `/nexus reload` |
| `nexuscore.version` | true | Allows `/nexus version` |

---

## Installation

1. **Download** the latest build from [SpigotMC](https://www.spigotmc.org/resources/129669/) or [BuiltByBit](https://builtbybit.com/resources/80896/).  
2. Place `NexusCore.jar` in your `/plugins` folder.  
3. Restart the server.  
4. Check setup with: `/nexus version`
5. (Optional) Configure messages & settings under `/plugins/NexusCore/config.yml`.

---

## Configuration

```yaml
settings:
  prefix: "<gradient:#3498DB:#9B59B6><bold>NexusCore</bold></gradient> <gray>»</gray> "
  check-updates: true
  show-join-banner: true
  guidebook-on-join: true
```

> 💡 NexusCore auto-checks for updates and displays version notices in console and in-game.

---

## Links

* 🔗 SpigotMC: https://spigotmc.org/resources/129669
* 🔗 BuiltByBit: https://builtbybit.com/resources/80896
* 💬 Discord: https://discord.gg/sergeantfuzzy
* 💻 Website: https://sergeantfuzzy.dev

---

## 🧾 License

This project is provided under the terms outlined in the [LICENSE](https://github.com/SergeantFuzzy/NexusCore/blob/main/LICENSE.txt) file.  
© 2025 **NexusCore** by Sergeant Fuzzy — all rights reserved.