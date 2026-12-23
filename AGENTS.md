# wwm-messiah-tools — agent notes

Tools for Where Winds Meet (Messiah engine) asset packs. Format details: `README.md` and `docs/`
(self-contained; record new findings there). Secondary reference: https://github.com/ArArgon/yysls-re (docs/).

## Layout
Python package `wwm` in `tools/wwm/` (`pyproject.toml`, editable install in `.venv`). Tools run as
`.venv/bin/wwm-<name>` or `python -m wwm.<module>`; modules import each other relatively (`from . import vfs`).
- `ids.py` — `file_id()` path hash, `content_hash()` (patch db v3), `signed64()`
- `codecs.py` — EZST/ZSTD encode/decode (exact-size zstd framing), LuaText encode/decode
- `vfs.py` — `collect_entries()` over all index sources, `Entry`, `Pack` (mmap, block-pack walk), `TEX_MAGIC`
- `textures.py` (`wwm-textures`), `texture_index.py` — texture container parse/extract, header census
- `decode_text.py` — HEX_/HEXB_/shift-1/CLv2/LocalDB text decoder; `--patch-hotfix` edits a cached
  LocalDB hotfix code string (XOR+msgpack, journalled, `--revert-hotfix`); game closed, only when asked
- `harvest.py` — path harvest from payloads, csb capture, manifest matching
- `csb.py`, `ui_map.py`, `atlas.py` — Cocos UI: csb decode, UI map, atlas frame cutting
- `lua.py` — LuaText → stock Lua 5.4 bytecode (+ unluac; needs `tools/unluac-messiah.patch`). Its `.luac`
  output uses stock opcode numbering: never feed it back into the game
- `build_luac.py` — lua/luac 5.4 with the game's opcode numbering; its compiler output does not run
  correctly in the game (gaps in the docstring)
- `tables.py` — HD store data tables: `Store.table(name)`, `Locale` text ids; `--list/--table/--dump`;
  `--patch-field` in-place same-length edit of one row's string cell (re-zstd exact size, journalled,
  `--revert-patch`); only when the user asks, game closed. HD files are loose in `Package/HD/<region>/`; hotfixes put
  newer copies of some (MANIFEST, patch index/data) in `LocalData/Patch/HD/<region>/` (`docs/hd-store.md`).
  Since Dec 2026 the store is container version 2 in `<region>/v2/`: header parsed, but index/data blocks need a
  per-file zstd dictionary that is stored encrypted (key unknown) → `EncryptedDictError`; only MANIFEST decodes
- `scripts.py` (`wwm-scripts <game_dir> status|install|uninstall|add|enable|disable|remove`) — script loader
  (`script_loader.lua`) in `LocalData/userscripts/` + boot line prepended to cached hotfixes in `LocalDB/db_mp`
  (journal in `userscripts/journal.json`); writes to the install: only when the user asks, game closed; `docs/scripts.md`
- `data.py` (`wwm-data raw|names|tuning|formulas|flows`) — the one CLI for the read-only table exports below
- `gamedata.py` (`wwm-data names`) — static id→name export per kind from HD tables (English-resolved) + manifest
- `datasets.py` (`wwm-data raw`) — bulk export of HD tables by topic (`DATASETS`: gacha, rewards, gear,
  inner_ways, martial_arts, attributes, guild, arena, items; `--tables REGEX` for anything else); `docs/datasets.md`
- `tuning.py` (`wwm-data tuning`) — static export of the gear roll tables (stat pools, weights, ranges, attunement,
  costs) from HD tables; fields and roll math in `docs/gear-tuning.md`
- `formula.py` (`wwm-data formulas`) — attribute formula files (`formula/*.ft`): `parse`, `text`, `evaluate`,
  `check` (stored values reproduce); `docs/formula-ft.md`. `wwm-data flows` = damage/heal flows from a Lua
  dump as plain Lua; `docs/damage-flows.md`
- `mesh.py` (`wwm-mesh inspect|export`) — `.MESSIAH` mesh geometry (sub-types int `8`, `HRMD`, `SEMC`)
  → Wavefront OBJ; self-describing vertex-stream layouts, planar buffers, u16 indices; `docs/messiah-mesh.md`
- `repository.py` — resource repository: `Repository.records()`, `guid_file_id()`; names for GUID-keyed files
- `files.py` (`wwm-files export|override|revert|revert-all`) — `export` is read-only; the rest write to the install (patch pack + `Patch.mpkdb`
  row); only run when the user asks, game closed
- `mpk/` — Rust: v3 `.mpkinfo` parser (`v3_parser.rs`), legacy v1 reader
- `texture/` — Rust: `ezst`, `container`, `convert` (PNG via texture2ddecoder, DDS DX10); CLI converts payload files
- `resources/` — Rust: legacy Diablo Immortal `.repository` code, untouched

## Rules
- Python: `uv pip install --python .venv/bin/python -e '.[dev]'` (deps in `pyproject.toml`); `cargo build` for Rust.
- Never stat/open per index entry on the game drive: 1.5M entries, slow mount. Resolve containers once per pack.
- Never hardcode pack numbers, file ids or offsets. Resolve through indexes; packs change per build.
- Block packs (start with `EZST`): index offsets are invalid in lite installs, walk blocks. Detection is
  `Pack._index_is_physical` (sampled payload magics), never "starts with EZST" alone: full installs have
  700 MB packs that start with an EZST entry.
- Memory: packs are mmapped, blocks decoded on demand; never `read()` a whole pack or keep decoded blocks.
  Multiprocessing uses `spawn` so workers do not inherit the 2.8M-entry index; worker functions must be
  module-level in the package (spawn pickles them by import path).
- Working outputs (harvests, csb dumps, logs) go to `~/.claude/projects/<slug>/work/`, not `/tmp` (lost on reboot).
- Extraction output is large (~50 GB full). Check `df` before running; write outside the repo.
- Game data, extracted assets, manifests: never commit.
- Tests: `.venv/bin/python -m pytest` (synthetic data, no install needed; dev extra `.[dev]`) after touching
  `tools/wwm`; `cargo test -p messiah-mpk` / `-p messiah-texture` after touching those crates.
- Keep comments to what the code does; no change logs in code.
