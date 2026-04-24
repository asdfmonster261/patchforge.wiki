# PatchForge

A video game binary patch and installer generator that produces self-contained Windows executables. Two modes:

- **Update Patch** — diff an old and new copy of a game directory and produce a standalone patcher `.exe` users double-click to update their install
- **Repack** — compress a complete game directory into a standalone installer `.exe` users double-click to install the game from scratch

---

## Documentation

- [[Features]] — full feature list for both modes
- [[Installation]] — requirements and setup
- [[CLI-Reference]] — all flags for `build` and `repack` commands
- [[Repack-Mode]] — compression, optional components, silent install, project files
- [[Engines-and-Presets]] — engine comparison and preset reference
- [[Output-Formats]] — binary format specification for patch and repack exes
- [[Stub-System]] — pre-built stubs and how to rebuild them from source

---

## Quick start

```bash
# GUI
patchforge

# Update patch (CLI)
patchforge build \
  --source-dir game_v1.0/ \
  --target-dir game_v1.1/ \
  --output-dir dist/ \
  --app-name "My Game" \
  --version 1.1

# Repack installer (CLI)
patchforge repack \
  --game-dir game/ \
  --output-dir dist/ \
  --app-name "My Game" \
  --codec lzma \
  --compression max \
  --threads 8
```
