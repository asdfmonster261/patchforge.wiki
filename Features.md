# Features

## Update Patch mode

- **Three diff engines** — HDiffPatch 4.12.2, xdelta3 3.0.8, JojoDiff 0.8.1
- **Directory patching** — handles multi-file games; tracks new, modified, and deleted files
- **Engine-specific presets** — named compression presets tuned for each engine
- **Multi-threading** — parallel patch generation for directory mode
- **Source version verification** — checksums of original files are embedded; patcher aborts with a clear message if the user has the wrong game version
- **Post-patch verification** — CRC32C, MD5, or filesize checksums confirm the update applied correctly
- **Change summary** — patcher window shows a _N modified · M added · K removed_ header at launch
- **Target discovery** — end-users can locate their game via manual browse, Windows Registry, or INI file
- **Extra file bundling** — ship additional files (DLC, configs, redistributables) inside the patch exe
- **Run before/after** — execute arbitrary commands before patching starts or after it succeeds
- **Backup** — optionally create a full backup of the game folder before applying the patch

## Repack mode

- **Solid archive** — entire game directory compressed into an XPACK01 blob using XZ/LZMA2 or Zstandard
- **Two codecs** — LZMA (`lzma`) and Zstandard (`zstd`); selectable per project
- **Multi-threaded compression** — MT encoder for both codecs; thread count derived automatically from CPU core count at runtime
- **Optional components** — extra folders offered as checkboxes or radio-button groups during install; each group has an enable/disable toggle; components can declare dependencies on other components (transitive chains supported); per-component download size shown next to each label; a per-component flag shows an antivirus / Smart App Control warning when that component is selected
- **External component sidecars** — per-component toggle to store a component's compressed stream in a separate `.bin` file distributed alongside the installer exe; components sharing the same group are written into the same sidecar
- **Large game support** — archives exceeding 3.5 GB auto-split into a `base_game.bin` sidecar alongside the exe (configurable threshold; also controllable via `--split-bin`); the 4 GB exe size limit is never reached regardless of game size
- **Multi-part bin splitting** — `--max-part-size-mb N` splits `base_game.bin` into `.001`, `.002`, ... parts of size N MB for distribution on file hosts with upload caps; installer seamlessly reads across parts with a single-file experience and CRC32-verifies every part before install to catch corrupted downloads
- **Multi-threaded installation** — LZMA installer uses `lzma_stream_decoder_mt` to decompress across all available cores; respects the "Reduce system load" checkbox
- **Silent install** — `/S` flag runs a completely headless install with no UI; combines with `/D=PATH` to set the install directory from the command line
- **Repair / reinstall detection** — installer detects an existing install and offers a Repair or Reinstall option; repair re-extracts only files that fail CRC verification
- **CRC32 integrity verification** — every file is checksummed at build time and verified on extraction
- **Uninstaller** — optionally embeds a standalone uninstaller and registers the app in Add/Remove Programs
- **Shortcuts** — Desktop and Start Menu shortcuts with configurable target and display name
- **Repack project files** — save and reload all settings as `.xpr` JSON files

## Shared

- **Icon injection** — embed a custom `.ico` into the output executable
- **Backdrop image** — optional PNG/JPEG/BMP background drawn behind the UI; displayed at fixed 616:353 aspect ratio
- **Smart UAC elevation** — automatically relaunches as administrator if write access is denied
- **Metadata fields** — app note, copyright, contact, company info, custom window title, custom output exe name/version
- **Drag-and-drop** — drop folders and files directly onto path fields in the GUI
- **x64 and x86 stubs** — target both 32-bit and 64-bit Windows installs
- **Linux and Windows x64 build hosts** — same code path on both; `sys.platform` selects the right engine binaries at runtime
- **GUI + CLI** — dark-themed PySide6 GUI when run with no arguments; full CLI for both patch and repack modes
- **Keyboard shortcuts** — Ctrl+B build, Ctrl+N new project, Ctrl+O load project, Ctrl+S save project
- **Window state persistence** — window size, splitter ratio, and active mode tab are saved across sessions
- **Build-output log** — colour-coded per-step progress with an in-progress build prompt before window close, a Clear Log button, and consecutive runs preserved with separators between them
- **Scripting friendly** — `--check` validates settings without building, `--json` emits machine-readable results, `--quiet` suppresses progress, distinct exit codes (0/3/4) signal outcome class; see [[CLI-Reference#scripting]]
