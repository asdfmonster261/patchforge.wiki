# Installation

## Requirements

- Python 3.10+
- PySide6 ≥ 6.5.0 (GUI only; CLI works without it)
- Linux **or** Windows x64 build host (outputs are Windows executables either way)
- On Linux: `xz` and `zstd` CLIs (for repack compression; already present on most distros)
- On Windows: nothing extra — `xz.exe` and `zstd.exe` are bundled in `engines/win-x64/`
- MinGW-w64 cross-compiler (only needed to rebuild stubs or engines from source)

## Install

```bash
git clone https://github.com/asdfmonster261/patchforge
cd patchforge
pip install -e .
```

The repository ships with prebuilt engine binaries for both platforms:

- `engines/linux-x64/{hdiffz, hpatchz, jdiff, jptch, xdelta3}` — statically linked, run on any x86-64 Linux.
- `engines/win-x64/{hdiffz.exe, hpatchz.exe, jdiff.exe, jptch.exe, xdelta3.exe}` — built with MinGW-w64, depend only on `KERNEL32.dll` and `msvcrt.dll`.
- `engines/win-x64/{xz.exe, liblzma.dll, zstd.exe}` — vendored from the official tukaani-project/xz and facebook/zstd Windows releases so repack mode works on Windows without any system-level install.

PatchForge picks the right subdirectory at runtime via `sys.platform`, so no manual configuration is required when switching hosts.

## Verify

```bash
patchforge --help
```

## Rebuilding engine binaries

The prebuilt binaries above are sufficient for normal use. If you need to rebuild them (e.g., after updating an engine's upstream source):

- **Linux:** rebuild each engine from `source_code/` using its native Makefile, drop the result into `engines/linux-x64/`.
- **Windows binaries (cross-compiled from Linux):** run `engines/build_win.sh`. The script clones sisong's forks of HDiffPatch's seven sibling deps into `engines/_build/`, invokes the upstream Makefiles with MinGW-w64, strips, and stages outputs into `engines/win-x64/`. Requires `mingw-w64` and `git`.
