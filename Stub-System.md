# Stub System

Pre-built stubs live in `stub/prebuilt/`. They are compiled C programs that provide the UI and apply the embedded data at runtime.

## Update Patch stubs

| File | Description |
|------|-------------|
| `hdiffpatch_x64.exe` / `_x86.exe` | HDiffPatch stub (LZMA2 only) |
| `hdiffpatch_full_x64.exe` / `_x86.exe` | HDiffPatch stub + zlib + bzip2 |
| `xdelta3_x64.exe` / `_x86.exe` | xdelta3 stub (DJW + LZMA secondary) |
| `jojodiff_x64.exe` / `_x86.exe` | JojoDiff stub |

## Repack stubs

| File | Description |
|------|-------------|
| `installer_x64.exe` / `_x86.exe` | XPACK01 installer stub (LZMA2 + Zstandard) |
| `uninstaller_x64.exe` / `_x86.exe` | Standalone uninstaller stub |

## Rebuilding from source

Requires MinGW-w64 cross-compilers.

```bash
cd stub
make                # x64 update-patch stubs (hdiffpatch, xdelta3, jojodiff)
make win32          # x86 update-patch stubs
make installer      # installer stubs (x64 + x86)
make uninstaller    # uninstaller stubs (x64 + x86)
make full           # HDiffPatch full stubs (zlib + bzip2); run `make deps` first
make full32         # HDiffPatch full stubs, x86
make deps           # Cross-compile zlib and bzip2 static libs
make clean          # Remove all prebuilt stubs
```

Full stubs are only needed when using `zip/*` or `bzip/*` compression in HDiffPatch. All other presets work with the standard stubs.

## Directory structure

```
patchforge/
├── pyproject.toml
├── engines/linux-x64/           # Linux diff binaries (hdiffz, xdelta3, jdiff, …)
├── src/
│   ├── cli/main.py              # CLI argument parser & commands
│   └── core/
│       ├── project.py           # ProjectSettings dataclass, save/load (.xpm)
│       ├── patch_builder.py     # Patch build orchestration
│       ├── repack_project.py    # RepackSettings dataclass, save/load (.xpr)
│       ├── repack_builder.py    # Repack build orchestration
│       ├── xpack_archive.py     # XPACK01 solid-archive format + MT compression
│       ├── exe_packager.py      # Appends data + metadata to stub
│       ├── pe_icon.py           # PE icon injection
│       ├── verification.py      # CRC32C / MD5 / filesize
│       └── engines/
│           ├── base.py          # PatchEngine ABC
│           ├── hdiffpatch.py
│           ├── xdelta3.py
│           ├── jojodiff.py
│           └── dir_format.py    # PFMD container (xdelta3 / JojoDiff dir mode)
│   └── gui/
│       ├── main_window.py       # PySide6 GUI (both modes)
│       └── theme.py             # Dark theme QSS
└── stub/
    ├── Makefile
    ├── stub_common.h            # Shared UI, metadata parsing, patch reading
    ├── hdiffpatch_stub.c
    ├── xdelta3_stub.c
    ├── jojodiff_stub.c
    ├── installer_stub.c         # XPACK01 installer stub (LZMA2 + Zstandard)
    ├── uninstaller_stub.c       # Standalone uninstaller stub
    ├── prebuilt/                # Pre-compiled stub EXEs
    └── third_party/             # liblzma, zlib, bzip2, zstd headers + static libs
```
