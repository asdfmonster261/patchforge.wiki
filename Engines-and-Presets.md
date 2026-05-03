# Engines and Presets

PatchForge's update-patch mode supports two diff engines.  HDiffPatch is the default and the right choice for almost everything; JojoDiff is the simpler alternative when HDiffPatch's licensing or the suffix-array build phase becomes a problem.

## HDiffPatch (default, recommended)

12 presets combining stream block size and compressor.  Smaller block size = better compression, slower diffing.  The default (`set6_lzma2`) gives the best compression ratio for most games.

| Preset key | Label |
|------------|-------|
| `set1_lzma2` | Set1 \| 64k + LZMA2 |
| `set2_lzma2` | Set2 \| 16k + LZMA2 |
| `set3_lzma2` | Set3 \| 4k + LZMA2 |
| `set4_lzma2` | Set4 \| 1k + LZMA2 |
| `set5_lzma2` | Set5 \| 640b + LZMA2 |
| **`set6_lzma2`** | **Set6 \| 64b + LZMA2 (default)** |
| `set1_bzip2` … `set6_bzip2` | Same sets with PBZIP2 |

Thread count is a separate setting passed as `-p-N` to `hdiffz`.  The GUI populates the thread dropdown automatically from the system's CPU core count.

The bzip2 presets need the **full** stub variant (`hdiffpatch_full_x64.exe` / `_x86.exe`) — `exe_packager` selects it automatically when the chosen preset's suffix is `_bzip2`.  All `_lzma2` presets use the BASIC stub.

## JojoDiff

| Preset key | Description |
|------------|-------------|
| `minimal` | `-ff` — skip out-of-buffer compares (fastest) |
| `good` | `-b` — better quality, more memory |
| **`optimal`** | **No extra flags — balanced (default)** |

JojoDiff uses a 64-bit-offset hash-table-over-the-whole-source matcher with no architectural file-size cap; multi-GB Unreal pak / ucas files patch cleanly with bounded memory.

---

## Engine recommendation

| Scenario | Recommended engine |
|---|---|
| General use (most games) | **HDiffPatch** `set6_lzma2` |
| Multi-GB single-file paks (Unreal `.ucas`, Unity `.obb`) | **HDiffPatch** `set6_lzma2` or **JojoDiff** `optimal` |
| Smallest possible patch, long diff time acceptable | HDiffPatch `set6_lzma2` with `max` quality |

xdelta3 was previously a third option but was removed in 2026-05 — its 32-bit hash-address design caps the source window at 2 GiB, and the encoder bails with `XD3_TOOFARBACK` on multi-GB game data.  Both remaining engines scale cleanly to whatever sources you throw at them.
