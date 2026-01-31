## `pak` - PAK operations

<details open>
  <summary><b>List files in PAK</b></summary>

<div align="center">
    
```bash
maclarian pak list <source> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `source` | Path | Yes | - | PAK file |
| `-f/--filter` | String | No | - | Glob pattern (auto-detects and normalizes UUIDs) |
| `-d/--detailed` | Flag | No | false | Show sizes and compression ratios |
| `-c/--count` | Flag | No | false | Only output count of matching files |

</div>

</details>

<details open>
  <summary><b>Extract files from PAK(s)</b></summary>

<div align="center">
    
```bash
maclarian pak extract <source> <destination> [options]
```

| Argument/Option | Type | Required | Description |
|-----------------|------|----------|-------------|
| `source` | Path(s) | Yes | PAK file(s) or wildcard pattern |
| `destination` | Path | Yes | Output directory |
| `-f/--filter` | String | No | Glob pattern (e.g., `*.lsf`) |
| `--file` | String | No | Extract specific file(s) by path (comma-separated) |

</div>

- Supports wildcards for batch extraction: `maclarian pak extract *.pak ./output`
- Warns if `destination` is within BG3 install path

</details>
<details open>
  <summary><b>Create PAK file(s) from directory(ies)</b></summary>

<div align="center">
    
```bash
maclarian pak create <source> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `source` | Path(s) | Yes | - | Directory(ies) to pack (use wildcards for batch creation) |
| `destination` | Path | Yes | - | Output PAK file (single) or directory (batch) |
| `-c/--compression` | String | No | `lz4` | Compression: `lz4`, `zlib`, or `none` |
| `-q/--quiet` | Flag | No | - | Suppress progress |
| `-h/--help` | Flag | No | - | Print help |

</div>

- Single source → `destination` is PAK filename
- Multiple sources → `destination` is directory, PAK names derived from folder names
- Warn if `destination` is within BG3 install path

</details>

## `convert` - File conversions

<details open>
  <summary><b>Convert between LSF ↔ LSX ↔ LSJ, LOCA ↔ XML, DDS ↔ PNG, or GR2 ↔ glTF/GLB</b></summary>

<div align="center">
    
```bash
maclarian convert <source> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `source` | Path(s) | Yes | - | Input file(s) or wildcard pattern |
| `destination` | Path | Yes | - | Output file (single) or directory (batch) |
| `-o/--output-format` | String | No | Auto | Override output format |
| `--texture-format` | String | No | `bc3` | DDS compression: `bc1`, `bc2`, `bc3`, `rgba` |

</div>

- Supports wildcards for batch conversion: `maclarian convert *.lsf ./output`

</details>

## `gr2` - GR2 model operations

<details open>
  <summary><b>Convert GR2 to glTF/GLB</b></summary>

<div align="center">

```bash
maclarian gr2 from-gr2 <source> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `source` | Path(s) | Yes | - | Input GR2 file(s) or wildcard pattern |
| `destination` | Path | Yes | - | Output file/directory |
| `-f/--format` | String | No | `glb` | Output format: `glb` or `gltf` |
| `--textures` | String | No | - | Texture handling: `extract` or `embedded` |
| `--bg3-path` | Path | Conditional | Auto-detect | BG3 install path (required for `--textures` if not auto-detected) |
| `-q/--quiet` | Flag | No | - | Suppress progress |
| `-h/--help` | Flag | No | - | Print help |

</div>

**Assumes BG3 install paths:**
- macOS: `~/Library/Application Support/Steam/steamapps/common/Baldurs Gate 3/Baldur's Gate 3.app/Contents/Data`
- Windows: `C:\Program Files (x86)\Steam\steamapps\common\Baldurs Gate 3\Data`
- Linux: `~/.steam/steam/steamapps/common/Baldurs Gate 3/Data`
- If BG3 is installed in a different location, use `--bg3-path`

**Notes:**
- GLB and glTF are the same format, but glTF exports .gltf + .bin while GLB exports a combined .glb
- `--textures` is an optional field that auto-retrieves the materials file(s) for that GR2 file
  - The DDS materials files are also converted to PNG, with both DDS and PNG exported to the same folder as the GLB.
- `--textures extract` → GLB or glTF + separate texture files
- `--textures embedded` → single GLB with textures baked in (only valid with `--format glb`)
- No `--textures` → GLB or glTF only (same as `maclarian convert`)

</details>

<details open>
  <summary><b>Convert glTF/GLB to GR2</b></summary>

<div align="center">

```bash
maclarian gr2 to-gr2 <source> <destination> [options]
```

| Argument/Option | Type | Required | Description |
|-----------------|------|----------|-------------|
| `source` | Path(s) | Yes | Input GLB/glTF file(s) or wildcard pattern |
| `destination` | Path | Yes | Output GR2 file/directory |

</div>
</details>

## `vt` - Virtual texture (GTS/GTP) operations

<details open>
  <summary><b>List metadata from GTS file</b></summary>

<div align="center">

```bash
maclarian vt list <source> [options]
```

| Argument/Option | Type | Required | Description |
|-----------------|------|----------|-------------|
| `source` | Path | Yes | GTS file |
| `-d/--detailed` | Flag | No | Show full page file list (summary only by default) |
| `-o/--output` | Path | No | Output to JSON file |
| `-h/--help` | Flag | No | Print help |

</div>
</details>

<details open>
  <summary><b>Extract textures from GTS/GTP files to DDS</b></summary>

<div align="center">

```bash
maclarian vt extract <source...> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `source` | Path(s) | Yes | - | GTS/GTP file(s) or wildcard pattern |
| `destination` | Path | Yes | - | Output directory |
| `-t/--gtex` | String | No | - | Extract only this texture by name |
| `-l/--layer` | LayerArg | No | All | Layer filter (repeatable/comma-separated) |

</div>

**Notes:**
- Extracts all layers by default
- `--layer` limits to specific layers
  - `--layer 0` or `--layer basemap` or `--layer bm` or `--layer base`
  - `--layer 1` or `--layer normalmap` or `--layer nm` or `--layer normal`
  - `--layer 2` or `--layer physical map` or `--layer pm` or `--layer physical`
- Output layer DDS suffixes: `_BaseMap`, `_NormalMap`, `_PhysicalMap`

</details>

<details open>
  <summary><b>Create virtual texture set (GTS + GTP(s)) from DDS textures</b></summary>

<div align="center">

```bash
maclarian vt create <source> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `source` | Path | Yes | - | Source directory containing DDS files |
| `destination` | Path | Yes | - | Output directory (for .gts and .gtp files) |
| `-t/--gtex` | String | No | GTP filename(s) | Output texture name(s), comma-separated |
| `--base` | Path | No | Auto-detect | Base map DDS (if not auto-detected) |
| `--normal` | Path | No | Auto-detect | Normal map DDS (if not auto-detected) |
| `--physical` | Path | No | Auto-detect | Physical map DDS (if not auto-detected) |
| `-c/--compression` | String | No | `fastlz` | Compression: `raw` or `fastlz` |
| `--no-embed-mip` | Flag | No | false | Disable mip level embedding |

</div>

**Auto-detects layer suffixes** (case-insensitive):
- BaseMap: `_0`, `_basemap`, `_bm`, `_base`, `_BaseMap`
- NormalMap: `_1`, `_normalmap`, `_nm`, `_normal`, `_NormalMap`
- PhysicalMap: `_2`, `_physicalmap`, `_pm`, `_physical`, `_PhysicalMap`

</details>

> [!CAUTION]
> Creating custom virtual textures (.gts/.gtp files) is not recommended for macOS because they need to be injected into the game using the [BG3 Script Extender](https://github.com/Norbyte/bg3se/blob/main/Docs/VirtualTextures.md), which is Windows-only. [BG3SE-macOS](https://github.com/tdimino/bg3se-macos) is a macOS port of the original Windows version, but it's in active development and custom virtual textures may not be fully supported yet.

## `loca search` - Localization file search

<details open>
  <summary><b>Search within a LOCA file</b></summary>

<div align="center">
    
```bash
maclarian loca search <path> <query> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `path` | Path | Yes | - | LOCA file |
| `query` | String | Yes | - | Search term |
| `--handle` | Flag | No | false | Search handles instead of text |
| `-l/--limit` | usize | No | 50 | Maximum results |

</div>
</details>

## `mods` - Mod creation helpers

*Coming soon*
