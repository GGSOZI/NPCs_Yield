# NPCs_Yield

🤖 NPC Admin Panel by DuaKNo

An Infinite Yield-inspired Admin Panel for Roblox NPCs

<p align="center">
  <strong>Control. Customize. Manage.</strong>
  <br>
  A powerful NPC management tool featuring an extensive command system, advanced targeting, AI behavior controls, movement manipulation, appearance customization, and much more.
</p>---

<p align="center">
  ![Lua](https://img.shields.io/badge/Language-Lua-blue?style=for-the-badge&logo=lua)
  ![Roblox](https://img.shields.io/badge/Platform-Roblox-red?style=for-the-badge&logo=roblox)
  ![Client](https://img.shields.io/badge/Execution-Client--Side-purple?style=for-the-badge)
  ![UI](https://img.shields.io/badge/Interface-Infinite%20Yield%20Style-8A2BE2?style=for-the-badge)
</p>📖 Overview

NPC Admin Panel is an advanced Roblox NPC administration tool inspired by the interface and command experience of Infinite Yield.

Designed to provide extensive control over NPCs, the panel combines an interactive graphical interface with a powerful command execution system. It allows users to detect NPCs, select individual or multiple targets, modify properties, control movement, customize appearances, manage AI behaviors, and execute commands through a centralized interface.

Whether you're experimenting with NPC behavior, managing characters in a game environment, or testing different NPC configurations, this panel brings a wide range of tools together in one place.

Unlike a basic NPC control script, NPC Admin includes a dedicated NPC registry, targeting engine, behavior system, command autocomplete, settings menu, and built-in documentation.

✨ Features

🤖 NPC Detection & Registry

- Automatically scans Workspace for NPCs.
- Detects Humanoid models.
- Automatically registers newly added NPCs.
- Removes NPCs from the registry when they disappear.
- Tracks NPC health, distance, position, and rig type.
- Supports automatic registry refreshing.
- Excludes actual player characters from NPC detection.

🎯 Advanced Targeting System

Choose exactly which NPCs your commands should affect.

Supported targeting methods:

- "Nearest" – Targets the closest NPC.
- "Random" – Selects a random NPC.
- "All" – Targets every detected NPC.
- "Selected" – Targets manually selected NPCs.
- "Name" – Finds NPCs using their names.
- "Name All" – Targets every NPC matching a name.
- "Me" – Targets your own character where supported.

The targeting system also supports partial name matching, case-insensitive searches, and automatic nearest-match prioritization.

🧠 AI & Behavior Engine

Control NPC behavior using a collection of built-in AI modes.

Available behavior systems include:

- Follow
- Chase
- Attack
- Guard
- Patrol
- Aggressive
- Passive
- Neutral
- Wander
- Flee
- Custom target behavior

Additional behavior controls include detection range, target assignment, team settings, movement speed, and behavior copying.

🏃 Movement Controls

Manage NPC positioning and movement with dedicated commands.

- Teleport NPCs to specific coordinates.
- Bring NPCs to your location.
- Make NPCs follow players or other NPCs.
- Set custom positions and rotations.
- Move NPCs using coordinate offsets.
- Make NPCs walk to specific locations.
- Create patrol routes.
- Return NPCs to their original positions.
- Stop active movement behaviors.
- Control jumping, sitting, and standing.

⚙️ NPC Control & Management

A collection of commands for managing NPC properties and states.

- Freeze and unfreeze NPCs.
- Anchor and unanchor NPCs.
- Enable or disable collisions.
- Enable or disable accessible NPC scripts.
- Enable or disable movement.
- Lock and unlock NPCs.
- Reset NPC properties.
- Restore original movement settings.
- Heal and respawn NPCs.
- Clone NPCs locally.
- Remove NPCs locally.

⚔️ Combat & Health

Includes commands for modifying NPC health and controlling combat-related behavior.

- Kill
- Heal
- Damage
- Set custom health
- Attack
- Stop attack
- Knockback
- Fling

🎨 Appearance Customization

Customize the visual appearance of NPCs through multiple property controls.

- Change NPC colors.
- Apply different materials.
- Modify transparency.
- Resize NPC models.
- Change NPC names.
- Modify body parts.
- Manage accessories and clothing where supported.
- Apply animations.
- Restore original appearance settings.

Supports named colors, hexadecimal colors, and RGB values.

🖥️ Graphical User Interface

The interface follows an Infinite Yield-inspired layout, providing a familiar and organized command experience.

GUI features include:

- Interactive command bar.
- Command list.
- NPC Browser.
- Command autocomplete.
- NPC name suggestions.
- Command descriptions.
- Command history.
- Draggable interface.
- Minimize and maximize controls.
- Notification system.
- Tooltips.
- Built-in reference documentation.
- Adjustable interface scaling.
- Theme customization.

🔧 Settings & Customization

Customize the panel according to your preferences.

- Change command prefixes.
- Adjust GUI scale.
- Enable or disable animations.
- Toggle NPC selection highlights.
- Configure default targeting.
- Create custom keybinds.
- Create command aliases.
- Change GUI themes.
- Keep the command bar open.
- Configure autocomplete suggestions.

Settings can be saved locally when the execution environment supports file access.

⌨️ Command System

NPC Admin uses a prefix-based command system inspired by Infinite Yield.

Prefix| Function
"/command"| Executes a command on yourself where supported
";command"| Executes a command on NPCs
No prefix in command bar| Targets NPCs

Example Commands

;Select All
;Info Nearest
;Bring All
;Follow Zombie
;Freeze All
;Unfreeze All
;Heal All
;CSpeed Zombie 30
;CJump Zombie 100
;Patrol Zombie 0 0 50
;Return All

Commands support aliases, arguments, multiple targeting methods, and name matching.

📚 Built-in Documentation

The panel includes its own reference window containing information about:

- General usage.
- Targeting methods.
- Command arguments.
- Advanced commands.
- Client-side limitations.
- Command examples.
- Troubleshooting.

The command list also includes descriptions and autocomplete suggestions to make command execution easier.

📱 Compatibility

- Roblox client-side execution.
- Touch-enabled interface scaling.
- Keyboard and command-bar interaction.
- Supports NPCs with Humanoid objects and recognized root parts.
- R6 and R15 support where compatible with individual commands.

⚠️ Important Information

NPC Admin runs entirely on the client.

This means that not every modification will replicate to other players.

Client-side limitations:

- Many property changes are visible only to the local user.
- NPC movement and physics replication depend on network ownership.
- Some games restrict client-side NPC manipulation.
- Disabling NPC scripts locally does not guarantee that server-controlled AI will stop.
- Cloning and deleting NPCs are local operations.
- Some appearance and animation operations require additional executor functionality.

This project does not provide universal server-side administrative permissions.

🚀 Installation & Usage

1. Open the Lua script.
2. Copy the script contents.
3. Execute it in a compatible environment.
4. Wait for the interface to initialize.
5. Open the command bar using "/".
6. Enter a command and press Enter.
7. Browse the NPCs tab to inspect and select available NPCs.

Use the built-in reference window for additional commands and instructions.

🧹 Cleanup

The panel includes a cleanup system that removes its interface, connections, highlights, and active loops when the exit command is used.

Running the script again also triggers cleanup of the previous instance before initializing a new one.

🛠️ Technologies

- Lua – Main scripting language.
- Roblox API – NPC detection, movement, character properties, and interface creation.
- RunService – Runtime updates and behavior processing.
- TweenService – Interface animations.
- UserInputService – Keyboard and touch input.
- HttpService – Local settings serialization.

📌 Credits

- Inspired by the Infinite Yield admin interface.
- Developed for NPC management and experimentation.
- Built with a custom NPC registry, targeting engine, behavior engine, and command framework.

---

<p align="center">
  **NPC ADMIN PANEL**
  <br>
  <i>One panel. Multiple NPCs. Extensive control.</i>
</p>
