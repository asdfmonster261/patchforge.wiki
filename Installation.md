# Installation

## Requirements

- Python 3.10+
- PySide6 ≥ 6.5.0 (GUI only; CLI works without it)
- Linux build host (outputs are Windows executables)
- `xz` CLI (for multi-threaded LZMA repack compression; already present on most Linux distros)
- `zstd` CLI (for Zstandard repack compression)
- MinGW-w64 cross-compiler (only needed to rebuild stubs from source)

## Install

```bash
git clone https://github.com/asdfmonster261/patchforge
cd patchforge
pip install -e .
```

The Linux engine binaries (`engines/linux-x64/`) are included in the repository. They are statically linked against everything except `libc` and run on any x86-64 Linux.

## Verify

```bash
patchforge --help
```
