# Building

### Requirements

- CMake `>= 3.16`
- C++20 compiler
- Python `>= 3.6` (resource/packaging scripts)
- Threads package

The CMake project can use bundled/internal or system variants for some libraries (e.g., bzip2, cppdap), and links engine deps like ZMusic/ZVulkan/ZWidget/webp/lzma/abseil.

### Windows (Visual Studio) quick build

```powershell
cmake -S C:\path\to\HCDE -B C:\path\to\HCDE\build -G "Visual Studio 17 2022" -A x64
cmake --build C:\path\to\HCDE\build --config Release
```

Typical outputs:

- `C:\path\to\HCDE\build\Release\hcde.exe`
- `C:\path\to\HCDE\build\Release\hcdeserv.exe`
- `C:\path\to\HCDE\build\Release\hcdemaster.exe`

### Linux quick build

```bash
cmake -S /path/to/HCDE -B /path/to/HCDE/build -DCMAKE_BUILD_TYPE=Release
cmake --build /path/to/HCDE/build -j
```

### Video backend on Windows

HCDE defaults to Vulkan on Windows (`vid_preferbackend 1`). If a stale config selects desktop OpenGL (`vid_preferbackend 0`), HCDE will print a one-line warning to the console and silently route the request to the OpenGL ES 2.0 renderer. This avoids a known Windows 11 DWM compositor issue where desktop OpenGL would present a black frame after the splash and not recover until the user touched the keyboard or mouse. The remap is tracked in [issue #31](https://github.com/bokoxthexchocobo/HCDE/issues/31); flip the cvar to `1` (Vulkan) or `2` (OpenGL ES) to silence the warning.

To pick a backend explicitly without editing the config:

```powershell
hcde +set vid_preferbackend 1   # Vulkan (recommended, default)
hcde +set vid_preferbackend 2   # OpenGL ES 2.0 (compatibility)
```

### Loading-status window during startup

Single-player launches that pull in large mod stacks (e.g., from ZDL) can take a long time inside the pre-graphics phase: ZDL command-line resolution, IWAD selection, mod scan, compat patching, and WAD/PK3 mounting. HCDE now keeps the small "HCDE is loading…" window visible the entire time and updates its status text as each phase runs, so the window will not appear, vanish, then reappear minutes later. Once the renderer comes up, the loading window is dismissed and the normal HCDE splash takes over.
