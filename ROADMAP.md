# Roadmap

Single active roadmap for the Zer0one fork of xrick.

## Goal

The SDL3 standalone build of Rick Dangerous II plays **map 5** (the final level,
"Fat Guy's headquarters") instead of stopping with a red border.

Upstream (`b393513`) stops there on purpose: `rd2_123ca()` in
`xrick/src/rd2/rd2_load.c` calls `rd2_sys_hang_red()` when `d0 == 4`, because the
reconstructed disk loader rejects map 5's demo file descriptor (`$11e5e` = `0013,0002`,
sum `$15`, not accepted at `$11f86` -> red border forever at `$11fb8`). The original
game does not: the original Atari ST and Amiga releases load and play level 5
(verified in Hatari, 2026-12-08: LOADING, the intro screen, then the level). The
loader's file check is decrypted only while it runs, so the reconstruction read it
wrong.

## Decisions

- **Where the data goes** (Andrea): map 5's data goes in the same place upstream keeps
  maps 1-4, embedded in the `xrick/src/rd2/dat_rd2_*.c` files, in the same format and
  the same per-map naming (`*_map5`), with the index tables extended from 4 to 5 entries.
  No run-time loading, no new data files.
- **Data source**: Andrea's original Atari ST disk dump, kept in `.local/` and never
  committed as an image. Only the C arrays generated from it are committed.
- **Reference**: `xrick2-libretro`'s `xrick/src/rd2/rd2_load.c` (and its
  `tools/make_data_zip.py`) already plays map 5 under `__LIBRETRO__`, from `data.zip`.
  It defines what map 5 needs:
  - demo file, 1024 bytes (`RD2_DEMO_BYTES`) -> `$3efc0`; on disk at sector 19, 2 sectors;
  - packed level file (`stage1`), 38400 bytes -> `$65300`; on disk at sector 314, 75 sectors;
  - depacked level image, 73472 bytes (`RD2_LEVELIMG_SIZE`) -> `$53400`, produced by the
    game's depacker (`$1795c`) from the packed file;
  - then `clr.b [$1a4fb]` as for maps 1-4.
  Sizes and CRC-32/SHA-1 of the three files are in `make_data_zip.py` (`MAP5_FILES`,
  `MAP5_LEVELIMG`), usable to check the extraction.

## Tasks

- [x] Put the original ST dump in `.local/` and extract demo, packed level and depacked
      image for map 5; check sizes and checksums against the xrick2-libretro reference.
- [x] `dat_rd2_demo.c` / `include/rd2/dat_rd2_demo.h`: add `rd2_demo_map5`, extend
      `rd2_demo[]` to 5 entries.
- [x] `dat_rd2_levelimg.c` / `include/rd2/dat_rd2_levelimg.h`: add `rd2_levelimg_map5`
      and `rd2_stage1_map5[38400]`, extend `rd2_levelimg[]`, `rd2_stage1[]` and
      `rd2_stage1_size[]` to 5 entries; the header comment notes where map 5 comes from.
- [ ] Add map 5's submap and monster-type counts to that header comment (upstream derives
      them with kb2 tools that are not in this repository; informational only).
- [x] Keep the generated-file headers honest: note that map 5 comes from the original ST
      disk (the upstream generators `kb2/gen_rd2_*.py` are not in this repository);
      add a small script under `tools/` that regenerates the map 5 arrays from the dump.
- [x] `rd2_load.c`: remove the `rd2_sys_hang_red()` call for map 5 and let `d0 == 4`
      take the same path as maps 1-4; update the comment.
- [x] `dat_rd2_script.c` / `rd2_demo.c`: check how `rd2_demo_scripts[]` (4 entries,
      indexed by map - 1) is read at map 5; add a `{ 0, NULL }` entry if it is indexed
      there, so demo mode ends cleanly. Done: `demo_enterSegment()` already ends the demo
      for an index past the table, no change needed.
- [x] Check other per-map tables for a fifth entry (program tables such as `$144cc`
      come from the original program and should already cover map 5; tile attributes
      note a map 5 case in `rd2_tileattr.h`). Done: the engine reads them from the
      original program in emulated RAM and already branches on map 5; no change needed.
- [x] Build the SDL3 standalone (`build.sh` / Makefile) on macOS arm64.
- [x] Launch check: `RD2_FORCE_MAP=5` (attract demo on map 5) loads and draws map 5 and
      the demo plays it (frames dumped with `RD2_SHOT`).
- [ ] Play test: reach map 5 (end of map 4, or a debug start at map 5), confirm intro,
      level graphics, monsters, exit and ending; compare with the original in Hatari.
- [ ] Update README and CHANGELOG with the result.
