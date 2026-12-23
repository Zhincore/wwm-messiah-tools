# HD store (MTable data tables)

`Package/HD/<region>/` holds the game's data tables: `MANIFEST`, `index{n}`, `data{n}`, and
`locale/translate_words_map_<lang>[_diff]`. Reader: `tools/wwm/tables.py` (`wwm-tables`). Verified by decoding all
114,171 tables (10.08 M rows) of a Steam global build.

## Two copies: package and patch directory
Hotfixes write newer copies of some store files to `LocalData/Patch/HD/<region>/`. On a Steam global
build (Nov 2026) these were `MANIFEST`, `index1001`, `index1200`, `data1005`, `data1201`, plus `formula/`
and `locale/`, all larger and newer than the same names in `Package/HD/<region>/`. The game is assumed
to read the patch-directory copy first, as it does for other patched files (not tested for HD).

`wwm-tables` reads one directory. Given `Package/HD/<region>/` alone, it can return rows from before the
latest hotfix. For the current state, read a directory that holds the package files with the patch
directory's files in their place (for example, symlinks). In the one comparison made, `setting_items`
and `gpu_table_data` decoded to the same rows either way.

## Container
All files are `0xDEADBEEF` containers of independently compressed blocks (see `Container` in
`tools/wwm/tables.py`). `end_offsets` are relative to the first block.

```
v1   u32 magic, u32 1, u32 count, u32 reserved, u32 end_offsets[count], blocks
v2   u32 magic, u32 2, u32 flags, [flags & 2: u32 dict_size, dict_size bytes],
     u32 count, u32 reserved, u32 end_offsets[count], blocks
block   u8 type, u32 stored_size, u32 raw_size, zstd frame
```

### Version 2 (Steam global build, 10 Dec 2026)
The store moved to `Package/HD/<region>/v2/` (and `LocalData/Patch/HD/<region>/v2/`) with header
version 2. `flags` (the `mode` field) selects the block codec: `4` = plain zstd, `6` = zstd with an
encrypted per-file dictionary. Seen: `flags` 4 on `MANIFEST` (one block, type 4, still decodes;
127,784 tables), `flags` 6 on the other 56 files (`index*`, `data*`, locale; all blocks type 5).

The block body under the 9-byte header is unchanged from v1, so once a file is decrypted the existing
reader works as-is: block 0 is the index (`u64 total, u64 data_block_count, u32 ids[data_block_count]`),
blocks 1..n are the v1 swiss-table shards, and MANIFEST/row/TLV layouts are identical. The whole v2
gap is the dictionary.

In a `flags` 6 file each frame declares a zstd `dict_id` (one id per file) and needs the file's
dictionary, the `dict_size` bytes after the header (65,536 in most files, 262,144 for the locale maps,
less in small ones). The dictionary is stored **encrypted**: the bytes are a standard zstd dictionary
(`37 a4 30 ec`, then the `dict_id`) XORed with a keystream.

- Evidence: `blob[4:8] ^ dict_id` is `d9 d3 72 38` in every file checked; with the dictionary magic the
  keystream starts `36 89 40 07 d9 d3 72 38`. Bytes at equal offsets of two files' blobs match far more
  often than 1/256 over the whole length (shared keystream, structured plaintext).
- One keystream for every v2 file, CN and global alike (an independent project — see below — reports
  the CN keystream decrypts the global files unchanged). Not periodic (no period ≤ 196 K) and not
  GF(2)-linear, i.e. a real stream cipher, not a repeating XOR pad.
- Not the generator: AES (ECB/CTR/OFB/CFB/CBC), RC4, ChaCha20, Salsa20 with the EZST key or the
  `HEX_` XOR key, common 32-bit LCGs, xorshift32.
- Not statically in the client: the eight known bytes, the dictionary magic and the ChaCha constants
  are all absent from `Engine/Binaries/Win64r/`. `wwm.exe` is packer-protected — its real sections
  (`.text`/`.rdata`/`.data`) have zero file-backed bytes; the code (and the cipher state) only exist in
  memory at runtime. So the key is not recoverable by static analysis of the shipped files.
- **Open:** the keystream. Until it is known, `wwm-tables` and `wwm-data` stop with an error on these
  blocks, and `--patch-field` refuses version 2 files. Statistical many-time-pad recovery across files
  gets most of the dictionary *content* but not the high-entropy entropy-table header zstd needs, so a
  near-miss keystream does not decode — the exact key is required.

### Cross-confirmation (oratakashi/where-winds-meet-indonesian-patch)
That translation project independently decoded the same v2 container (CN since 2026-10, global since
game v2.5) and its `Obsidian-Vault/knowladge/Format-Spec.md` matches the above (header, single
keystream, swiss-table shards unchanged). Two findings we adopt:
- It recovered the full 262,144-byte keystream only by scanning the **running** client's memory for the
  plaintext dictionaries. The keystream is kept private (GPG-encrypted in the repo), so there is no
  published key to reuse; obtaining one needs a runtime dump, which these tools do not do.
- Patching `HD/.../v2` data is futile on the Steam/global client regardless of the key: the launcher
  hash-verifies every `v2/data*`/`index*` before the game starts (`StageLoadMpk:verify_2 res=fail` →
  `clear_local_patchmd5_and_list` → re-download). This is the real reason `--patch-field` refuses v2,
  beyond the key being unknown.

## MANIFEST
Payload header: `u16 v1, u16 v2, u32 unk, u32 n_tables, u32 n_shards, u32 n_extern, u32 n_other`.

1. Three string pools (`u16 len` + bytes, 8-aligned), each sorted: `n_tables` table names,
   `n_extern` names (tables stored outside the store: `translate_words_map_*`, formula data),
   `n_other` names (no records; purpose unknown).
2. `n_tables` records of 8 × u32. Record *i* belongs to table name *i*.

   | field | meaning |
   |---|---|
   | u0 | row count |
   | u1 | shard count |
   | u2 | schema pointer (`0xFFFFFFFF` = none) |
   | u3 | patch schema pointer |
   | u4 | 32-bit hash (function unknown) |
   | u5 | 0 |
   | u6 | first shard index (running sum of u1) |
   | u7 | kind: `0x400` / `0x800`, bit 0 = schemaless |

3. `n_shards` × `(u32 ptr, u32 patch_ptr)`.
4. Index file names, then data file names: `u32 count`, then `u16 len` + bytes each.

Pointer = `(block << 16) | index_file_number`. Patch pointers go to `index1001` / `index1200`.

## Index blocks
- **Schema**: `u16 count`, then `count × (u16 len, name)`. A cell's field id is its position here.
- **Shard**: a swiss-table (abseil-style) hash map.
  `u64 capacity, u64 n, u64 seed`, `capacity` control bytes (`< 0x80` = occupied) plus 16 mirrored
  bytes, pad to 8, then `capacity` slots of 16 bytes:
  `u64 key, u16 data_file, u16 block, u16 offset/8, u16 length/8`.
  A patch-shard slot replaces the base row with the same key; length 0 deletes it.

## Rows
`data{file}`, block `block`, bytes `[offset*8, (offset+length)*8)`:

- Schema tables: `u16 cell_count`, then cells `u8 field_id, u8 type, value`.
  `type = (TLV tag << 2) | f`, where `f` holds bits 8-9 of the field id (tables with more than
  256 columns). The value is the TLV body without its tag byte.
- Schemaless tables (kind bit 0): one bare TLV value.

TLV tags: `01-04` u8/u16/u32/u64, `05` f32, `06` f64, `08` string, `09` list, `0a` dict, `0b` null,
`0c` false, `0d` true. As cell type bytes: `04/08/0c/10`, `14`, `18`, `20`, `24`, `28`, `2c`, `30`, `34`.

Notes:
- A data block holds rows of several tables back to back; it cannot be walked as one table.
- Row keys are not unique: they repeat across shards, and grouped tables keep several rows per key.
- The manifest row count matches decoded rows except for a small share of patched tables.

## Locale
`translate_words_map_<lang>` (plus `_diff`, which overrides it) is the same container. Block 0 is a
directory. Text id `t` lives in block `1 + t % (blocks - 1)`, a hash map of the same shape with
slots `u64 id, u32 offset, u32 length`; the offset is relative to the offset field itself.
64-bit values in name/description cells are these ids.

## In-place field edit
`wwm-tables <hd> --patch-field TABLE --where FIELD=VALUE --field NAME --value STR [--apply]` replaces one
row's string cell inside its data block, keeping the exact byte length (the new string is padded with
spaces) so neighbouring rows and shard offsets do not move, then re-zstd's the block to its exact stored
size (empty-block padding, as for EZST). The original block bytes are journalled; `--revert-patch
JOURNAL` restores them. The replacement must be no longer than the current value, and the edited block
must still fit its stored size (a less-compressible edit can fail). HD files are loose, so this writes
the file directly; close the game first (the tool refuses while `wwm.exe` runs).

Which copy to edit, and whether an edit lasts:
- The tool edits the file in the directory it is given. Editing a package file that also has a
  patch-directory copy is presumably shadowed by that copy (see "Two copies" above).
- The patcher's per-launch essential list (`StageFinish:_collect_essential_files`, `patch/patcher_stage/
  stage_finish.lua`) adds HD candidates at the patch directory root (`HD/MANIFEST`, `HD/data*` /
  `HD/index*`, `HD/formula/*.ft`, `HD/locale/*_diff`) and keeps only those the patchlist lists.
- On a Steam global build (Nov 2026) the resulting `LocalData/Patch/essential.txt` (decode with
  `wwm-decode-text`) held five entries: `LT1.mpk`, `LT1.mpkinfo` and three numeric ids. It had no HD
  file, so neither copy of the store is checked per launch there. A repair or patch rewrites either copy.

## Formula files (`formula/*.ft`)
Not MTable containers; decoded, see `formula-ft.md`.
