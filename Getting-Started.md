# Getting Started

Quick paths into running and hosting HCDE. For full detail, use the wiki pages linked below.

## Install or build

See [Building](Building) for CMake requirements and Windows/Linux build commands.

Download a release from [GitHub Releases](https://github.com/bokoxthexchocobo/HCDE/releases) if you do not need to compile from source.

## Run a private dedicated server

```powershell
hcdeserv -server 8 -iwad C:\Games\doom2.wad -port 10666 +map MAP01
```

## Join that server

```powershell
hcde -join 127.0.0.1:10666 -dedicatedjoin -iwad C:\Games\doom2.wad
```

## Public listing (optional)

```powershell
hcdeserv -server 8 -iwad C:\Games\doom2.wad -port 10666 -advertise -master hcde.servebeer.com:15000 +map MAP01
```

## Single-player launches via ZDL or other launchers

Single-player and Invasion (`sv_gametype 4`) work the same way. If you launch through ZDL with a large mod stack, HCDE keeps a small "HCDE is loading…" window on screen the entire time the engine is parsing your IWAD/mod list — the window no longer disappears for several minutes during early file scanning. The first interactive frame is owned by the normal HCDE splash once the renderer comes up.

If you ever see a black screen on startup that only clears after pressing a key, your config is asking for the desktop OpenGL backend on Windows. HCDE will warn you in the console and auto-route to the OpenGL ES backend; you can also set it yourself:

```powershell
hcde +set vid_preferbackend 1   # Vulkan (default)
hcde +set vid_preferbackend 2   # OpenGL ES 2.0
```

See [Building → Video backend on Windows](Building#video-backend-on-windows) for details.

## Where to go next

| Topic | Wiki page |
| --- | --- |
| Dedicated launch args, master server, browser protocol | [Launcher Protocol](Launcher-Protocol) |
| Engine netcode lanes, diagnostics, debug traces | [Network Protocol](Network-Protocol) |
| Windows in-launcher updates | [Windows Updater](Windows-Updater) |
| Console variables | [HCDE CVAR Reference](HCDE-CVAR-Reference) |
| Stage 1 cvars/commands added since the snapshot | [Stage 1 CVAR & Command Delta](Stage-1-CVAR-Delta) |
| RCON, Predator, Tactical AI, taunts, framerate presets | [Engine Subsystems](Engine-Subsystems) |

Repository docs under `docs/` (netcode overhaul, stage notes) complement the wiki for contributors.
