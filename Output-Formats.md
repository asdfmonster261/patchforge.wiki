# Output Formats

## Update Patch exe

```
[ stub EXE bytes                ]
[ patch data                    ]
[ extra file 0 bytes            ]  \
[ extra file 1 bytes            ]   > zero or more bundled files
[ ...                           ]  /
[ backdrop image bytes          ]  (zero bytes if none)
[ JSON metadata (UTF-8)         ]
[ metadata length   4 bytes LE  ]
[ magic "XPATCH01"  8 bytes     ]  ← end of file
```

---

## Repack (XPACK01) exe

```
[ installer_stub EXE bytes      ]
[ XPACK01 blob                  ]  ← see format below (absent if split-bin)
[ backdrop image bytes          ]  (zero bytes if none)
[ JSON metadata (UTF-8)         ]
[ metadata length   4 bytes LE  ]
[ magic "XPACK01\0" 8 bytes     ]  ← end of file
```

When the base game archive exceeds 3.5 GB (or `--split-bin` is set), the XPACK01 blob is written to `<name>_base_game.bin` instead of being embedded in the exe. External component sidecars are always separate files named after the component group or label (e.g. `Crack.bin`). All sidecar files must be distributed alongside the exe.

### XPACK01 blob layout

```
[ 4B LE: num_files              ]
  Per file:
    [ 2B LE: path_len           ]
    [ path_len bytes: UTF-8 path (forward slashes) ]
    [ 8B LE: offset within stream ]
    [ 8B LE: uncompressed size  ]
    [ 4B LE: component_index    ]  0 = base game; 1..N = optional components
    [ 4B LE: CRC32              ]  IEEE 802.3 checksum of uncompressed file data
[ 4B LE: num_streams            ]
  Per stream:
    [ 4B LE: component_index    ]
    [ 8B LE: compressed size    ]  0 = stream is in an external sidecar .bin file
    [ N bytes: XZ/LZMA2 or Zstandard stream  ]  (omitted when csize = 0)
```

Each optional component has its own compressed stream. The installer decompresses only the streams corresponding to the user's selections. File offsets are relative to the start of their own stream's decompressed data. The codec (`lzma` or `zstd`) is recorded in the JSON metadata, along with `external_components`, `external_offsets`, and `external_csizes` maps for any sidecar streams.

The stub reads backwards from the end of its own file to locate and parse the embedded data. End-users just double-click the `.exe` — no installer or runtime required.
