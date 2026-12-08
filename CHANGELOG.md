# Changelog

All notable changes to this fork are documented here.

## [Unreleased]

### Added
- Fork setup: Zer0one fork of [zpqrtbnk/xrick](https://github.com/zpqrtbnk/xrick),
  based on upstream `master` at `b39351355ac7b6d3de7879460ef5c22242fb53dd`.
- `ROADMAP.md`: plan to make the standalone RD2 build play map 5 (the final level).
- `CLAUDE.md` (points to `AGENTS.md`), `.local/` ignored for private notes and dumps.
- RD2 map 5 (the final level): demo, packed level and depacked level image embedded in
  `dat_rd2_demo.c` / `dat_rd2_levelimg.c` as `*_map5`, the index tables extended to 5 entries.
- `tools/gen_rd2_map5.py`: generates the map 5 arrays from an original Atari ST disk image,
  checking them against known checksums and maps 1-4 against upstream's arrays.

### Changed
- `rd2_load.c`: map 5 is loaded like maps 1-4 instead of stopping with a red border.
