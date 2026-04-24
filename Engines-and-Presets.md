# Engines and Presets

## HDiffPatch (default, recommended)

12 presets combining stream block size and compressor. Smaller block size = better compression, slower diffing. The default (`set6_lzma2`) gives the best compression ratio for most games.

| Preset key | Label |
|------------|-------|
| `set1_lzma2` | Set1 \| 64k + LZMA2 |
| `set2_lzma2` | Set2 \| 16k + LZMA2 |
| `set3_lzma2` | Set3 \| 4k + LZMA2 |
| `set4_lzma2` | Set4 \| 1k + LZMA2 |
| `set5_lzma2` | Set5 \| 640b + LZMA2 |
| **`set6_lzma2`** | **Set6 \| 64b + LZMA2 (default)** |
| `set1_bzip2` … `set6_bzip2` | Same sets with PBZIP2 |

Thread count is a separate setting passed as `-p-N` to `hdiffz`. The GUI populates the thread dropdown automatically from the system's CPU core count.

## xdelta3

| Preset key | Description |
|------------|-------------|
| `none` | No encoding, no secondary compression (fastest) |
| **`paul44`** | **DJW Huffman secondary (default)** |
| `lzma_mem` | LZMA secondary + 512 MB source window (smallest patches) |

## JojoDiff

| Preset key | Description |
|------------|-------------|
| `minimal` | `-ff` — skip out-of-buffer compares (fastest) |
| `good` | `-b` — better quality, more memory |
| **`optimal`** | **No extra flags — balanced (default)** |

---

## Engine recommendation

| Scenario | Recommended engine |
|---|---|
| General use (most games) | **HDiffPatch** `set6_lzma2` |
| Games with many small files and no large ones | **JojoDiff** `optimal` |
| Smallest possible patch, long diff time acceptable | HDiffPatch `set6_lzma2` with `max` quality |
| Quick test builds | xdelta3 `paul44` |

xdelta3 is almost always the least efficient choice for binary game data.
