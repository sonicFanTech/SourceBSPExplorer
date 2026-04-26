# Source BSP Explorer

**Source BSP Explorer** is a Windows tool for opening and inspecting Source Engine `.bsp` map files.

This repository currently contains the early **PROTOTYPE v0.2** build of the new C++ rewrite. The older Python prototype had more experimental features, but this C++ version is being restarted from the ground up so the project can become faster, cleaner, and easier to expand later.

> **Important:** v0.2 is an early prototype. It is mainly a BSP inspection test build, not the full final Source BSP Explorer feature set yet.

---

## Current Version

**Latest uploaded build:** `PROTOTYPE v0.2`

This build is the first public C++ prototype uploaded to GitHub. It is meant to prove that the new native version can load Source BSP files and show basic map information in a simple GUI.

---

## What Works in v0.2

PROTOTYPE v0.2 currently supports:

- Opening Source Engine `.bsp` files
- Checking the VBSP file header
- Reading the BSP version
- Reading the map revision
- Reading all 64 BSP lump headers
- Showing a lump table
- Reading and parsing the entity lump
- Showing an entity preview/browser
- Reading the embedded pakfile lump
- Showing embedded pakfile entries when available
- Basic GUI window
- File menu with BSP open support
- Tabs for overview, lumps, entities, and pakfile data

This is the foundation for the bigger C++ rewrite.

---

## What Does Not Work Yet in v0.2

The v0.2 build does **not** include the full feature set from the old Python prototype yet.

Not included yet:

- 3D map rendering
- OpenGL render tab
- Texture rendering
- VTF decoding
- VMT parsing
- VPK asset lookup
- Displacement rendering
- Entity overlay rendering
- OBJ export
- PlayTest launcher
- Source game launch options
- Real model rendering
- Advanced material tools

These features are planned for later builds as the new C++ version develops.

---

## Project Status

Source BSP Explorer is currently being rebuilt in C++.

The older Python prototype proved that the idea could work, but the new version is being rewritten with a cleaner layout, better performance, and a split architecture so larger features can eventually live in their own DLL files.

Planned direction:

```txt
SBSPE.exe                  Main GUI application
SBSPECore.dll              BSP loading and parsing
SBSPE_Renderer_GL.dll      Future OpenGL renderer
SBSPE_SourceAssets.dll     Future VPK/VMT/VTF asset system
SBSPE_Displacements.dll    Future displacement mesh builder
SBSPE_Exporter.dll         Future OBJ/MTL export support
SBSPE_PlayTest.dll         Future Source game launch/playtest support
```

v0.2 is only the beginning of this rewrite.

---

## System Requirements

For the pre-compiled v0.2 build:

- Windows 10 or newer recommended
- 64-bit Windows
- No Python required
- No Source SDK required
- A Source Engine `.bsp` file to inspect

For building from source:

- Visual Studio 2022 or newer recommended
- Visual Studio 2026 / MSVC also works if available
- Windows SDK
- C++20 enabled

No Qt, OpenGL, GLAD, GLM, or other third-party libraries are required for this early v0.2 build.

---

## How to Use v0.2

1. Download the v0.2 build from the GitHub Releases page.
2. Extract the `.7z` or `.zip` file.
3. Run the Source BSP Explorer executable.
4. Use **File > Open BSP**.
5. Select a Source Engine `.bsp` map file.
6. View the loaded map information in the available tabs.

Example BSP locations may look like:

```txt
C:\Program Files (x86)\Steam\steamapps\common\Portal 2\portal2\maps\
D:\SteamLibrary\steamapps\common\Half-Life 2\hl2\maps\
```

The exact path depends on where Steam and the game are installed.

---

## Repository / Release Notes

This repository currently only has the early **PROTOTYPE v0.2** release uploaded.

As newer builds are uploaded, this README will be updated to match the latest available version.

Expected future README updates:

- v0.3 GUI inspector details
- v0.4 geometry inspector details
- v0.5 OpenGL render details
- v0.8 displacement render details
- v0.10 texture system details
- v0.11 OBJ export and PlayTest details
- v1.0 public release notes

---

## Development Roadmap

The rough development plan for the C++ rewrite is:

### Phase 1 — BSP Inspector

- Load `.bsp` files
- Read header/version/revision
- Read lump table
- Parse entities
- List pakfile entries
- Build basic GUI

### Phase 2 — Geometry

- Parse vertices, edges, surfedges, and faces
- Build basic triangle mesh data
- Show geometry statistics

### Phase 3 — Rendering

- Add OpenGL renderer
- Add orbit/fly cameras
- Add wireframe and solid rendering
- Add render overlays

### Phase 4 — Source Assets

- Add VPK lookup
- Parse VMT files
- Decode VTF textures
- Render textured map geometry

### Phase 5 — Export / PlayTest

- Export OBJ/MTL files
- Add Source game PlayTest launcher
- Add launch options and debug commands

---

## Notes About Source Engine Files

Source BSP Explorer is intended for inspecting and working with Source Engine map files.

This tool is not made by Valve and is not affiliated with Valve.

Source Engine, Portal, Half-Life, Team Fortress, Counter-Strike, and related names belong to Valve.

Use this tool only with legally obtained game files and maps.

---

## Credits

Created by **sonic Fan Tech**.

Made for Source Engine map inspection, modding, testing, and archival workflows.

---

## License

A license has not been finalized yet.

Until a license is added, please treat the project as source-available but not freely reusable without permission.
