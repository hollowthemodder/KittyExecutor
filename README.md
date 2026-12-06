
# Kitty Executor

A fast, customizable Roblox Luau script executor built with **C# / WPF (.NET 11)** — featuring multi-client attach, an in-game ImGui overlay, a full custom CSS theme engine, a built-in command terminal, and a local **MCP (Model Context Protocol) Bridge**.

## Key Features

- **Multi-Client Workbench**: Multi-tab Luau editor with line numbers, minimap, bracket-pair colors, smooth cursor glide, Explorer script browser, and a filterable Workbench Console (**All / Roblox / System / MCP**) with live search.
- **Kitty Engine & Multi-PID Attach**: Attach to specific running Roblox processes, execute inline or directly from `.lua`/`.luau` files, run AutoExec, detach, or terminate clients from the status pill menu or Home quick actions.
- **In-Game ImGui Overlay (`INSERT`)**: Syncs automatically with your active Kitty theme, toggles built-in sections, syncs local scripts, and supports custom info tabs.
- **MCP Bridge**: Exposes 23 MCP tools and 3 resources over local Streamable HTTP (`127.0.0.1:28432/mcp`) for **Claude CLI**, **Codex CLI**, **Antigravity IDE**, and **VS Code**, with granular command allowlist/blocklist permissions in Settings.
- **14 Built-in Themes + Custom CSS Builder**: Includes Catppuccin Mocha, Spooky Kitty, Lucid Dark, Obsidian Minimal, Midnight Purr, Neon Claw, Cyber Yellow, Emerald Matrix, Frostbite, Solar Flare, Rose Dusk, Christmas, Winter (with seasonal snowfall), and EITBON — plus live color/CSS variable editing, custom wallpapers with blur, background audio controls, and Streamer Mode.
- **Built-in Terminal & Script Browser**: Run executor, config, theme, overlay, and Roblox diagnostics commands from the Terminal tab, or browse and open trending scripts from ScriptBlox.
- **Dedicated Installer & Auto-Updater**: Self-contained `KittyInstaller` with theme-matched UI, Start Menu/Windows Search registration, and safe staged auto-updates.
