<details open>
  <summary><h2><code>pak</code> - PAK operations</h2></summary>

### List files in PAK

<div align="center">
    
```bash
maclarian pak list <source> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `<source>` | Path | Yes | - | PAK file |
| `-f/--filter` | String | No | - | Glob pattern (auto-detects and normalizes UUIDs) |
| `-d/--detailed` | Flag | No | false | Show sizes and compression ratios |
| `-c/--count` | Flag | No | false | Only output count of matching files |

</div>

### Extract files from PAK(s)

<div align="center">
    
```bash
maclarian pak extract <source> <destination> [options]
```

| Argument/Option | Type | Required | Description |
|-----------------|------|----------|-------------|
| `<source>` | Path(s) | Yes | PAK file(s) or wildcard pattern |
| `destination` | Path | Yes | Output directory |
| `-f/--filter` | String | No | Glob pattern (e.g., `*.lsf`) |
| `--file` | String | No | Extract specific file(s) by path (comma-separated) |

</div>

- Supports wildcards for batch extraction: `maclarian pak extract *.pak ./output`
- Warns if `destination` is within BG3 install path

### Create PAK(s) from directory(ies)

<div align="center">
    
```bash
maclarian pak create <source> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `<source>` | Path(s) | Yes | - | Directory(ies) to pack (use wildcards for batch creation) |
| `<destination>` | Path | Yes | - | Output PAK file (single) or directory (batch) |
| `-c/--compression` | String | No | `lz4` | Compression: `lz4`, `zlib`, or `none` |
| `-q/--quiet` | Flag | No | - | Suppress progress |
| `-h/--help` | Flag | No | - | Print help |

</div>

- Single source → `destination` is PAK filename
- Multiple sources → `destination` is directory, PAK names derived from folder names
- Warn if `destination` is within BG3 install path

</details>

---

<details open>
  <summary><h2><code>convert</code> - File conversions</h2></summary>

### Convert between LSF ↔ LSX ↔ LSJ, LOCA ↔ XML, DDS ↔ PNG, or GR2 ↔ glTF/GLB

<div align="center">
    
```bash
maclarian convert <source> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `<source>` | Path(s) | Yes | - | Input file(s) or wildcard pattern |
| `<destination>` | Path | Yes | - | Output file (single) or directory (batch) |
| `-o/--output-format` | String | No | Auto | Override output format |
| `--texture-format` | String | No | `bc3` | DDS compression: `bc1`, `bc2`, `bc3`, `rgba` |

</div>

- Supports wildcards for batch conversion: `maclarian convert *.lsf ./output`

</details>

---

<details open>
  <summary><h2><code>gr2</code> - GR2 model operations</h2></summary>

### Convert GR2 to glTF/GLB (with/without textures)

<div align="center">

```bash
maclarian gr2 from-gr2 <source> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `<source>` | Path(s) | Yes | - | Input GR2 file(s) or wildcard pattern |
| `<destination>` | Path | Yes | - | Output file/directory |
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

### Convert glTF/GLB to GR2

<div align="center">

```bash
maclarian gr2 to-gr2 <source> <destination> [options]
```

| Argument/Option | Type | Required | Description |
|-----------------|------|----------|-------------|
| `<source>` | Path(s) | Yes | Input GLB/glTF file(s) or wildcard pattern |
| `<destination>` | Path | Yes | Output GR2 file/directory |

</div>
</details>

---

<details open>
  <summary><h2><code>vt</code> - Virtual texture (GTS/GTP) operations</h2></summary>

### List metadata from GTS file

<div align="center">

```bash
maclarian vt list <source> [options]
```

| Argument/Option | Type | Required | Description |
|-----------------|------|----------|-------------|
| `<source>` | Path | Yes | GTS file |
| `-d/--detailed` | Flag | No | Show full page file list (summary only by default) |
| `-o/--output` | Path | No | Output to JSON file |

</div>

### Extract textures from GTS/GTP files to DDS

<div align="center">

```bash
maclarian vt extract <source...> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `<source>` | Path(s) | Yes | - | GTS/GTP file(s) or wildcard pattern |
| `<destination>` | Path | Yes | - | Output directory |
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

### Create virtual texture set (GTS + GTP(s)) from DDS textures</h3></summary>

<div align="center">

```bash
maclarian vt create <source> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `<source>` | Path | Yes | - | Source directory containing DDS files |
| `<destination>` | Path | Yes | - | Output directory (for .gts and .gtp files) |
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

---

<details open>
  <summary><h2><code>loca</code> - Localization (LOCA) file operations</h2></summary>

### Search within a .loca file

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

---

<details open>
  <summary><h2><code>mods</code> - Custom mod helpers </h2></summary>

### Generate meta.lsx

<div align="center">
    
```bash
maclarian mods meta <source> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `<source>` | Path | Yes | - | Path to mod directory |
| `-n/--name` | String | Yes | - | Name of mod (ex: "Shadowheart's Hair")
| `-a/--author` | String | Yes | - | Mod author's name (ex: "CyberDeco")
| `-d/--description` | String | No | "" | Mod description (ex: "Changes Shadowheart's hair to not have bangs") |
| `-f/--folder` | String | No | Sanitized from name | Mod subfolder name (ex: Shadowhearts_Hair)
| `-u/--uuid` | String | No | Auto-generated | Unique [UUID](https://guidgenerator.com/online-guid-generator.aspx) |
| `-v/--version` | String | No | 1.0.0.0 | Mod version number |

</div>

**Notes:**
  - Creates `<source>/Mods/<Folder>/meta.lsx` with all required fields for [BaldursModManager](https://github.com/revblaze/BaldursModManager)
  - Auto-generates a UUID if not provided
  - Sanitizes folder names (ex: "Shadowheart's Hair" becomes `Shadowhearts_Hair`)
    - Name of mod is unaffected (ex: "Shadowheart's Hair" stays "Shadowheart's Hair")
  - Defaults to version 1.0.0.0, which is auto-converted to [Version64 int64 format](https://bg3.wiki/wiki/Modding:Creating_meta.lsx)

### Package a mod for importing into [BaldursModManager](https://github.com/revblaze/BaldursModManager)

<div align="center">
    
```bash
maclarian mods package <source> <destination> [options]
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `<source>` | Path | Yes | - | Path to .pak file or mod directory |
| `<destination>` | Path | Yes | - | Output directory (creates `<destination>/ModName/ModName.pak` + `info.json`) |
| `-c/--compress` | String | No | none | Compress output: `zip` or `7z` |

</div>

**Notes:**
  - Requires meta.lsx to be in <source>/Mods/ModName/meta.lsx
    - If meta.lsx doesn't exist, run `maclarian mods meta` first to generate one
  - <source> is a .pak file: Reads meta.lsx from within, calculates MD5, copies .pak         
  - <source> is a mod directory: Finds .pak file and `meta.lsx`, copies .pak                                                          
  - Output structure: `<destination>/ModName/ModName.pak` + `info.json `                                                     
  - With -c zip: Creates `<destination>/ModName.zip` containing the above                                             
  - With -c 7z: Creates `<destination>/ModName.7z`
    
### Validate mod structure                                                                                                                                                                   
                                                                                                                                                                                               
<div align="center">                                                                                                                                                                         
                                                                                                                                                                                               
```bash                                                                                                                                                                                      
maclarian mods validate <source>  
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `<source>` | Path | Yes | - | Path to .pak file or mod directory |

</div>

### Searches for custom virtual textures within mod directories or mod .paks
                                                                                                                                                                                               
<div align="center">                                                                                                                                                                         
                                                                                                                                                                                               
```bash                                                                                                                                                                                      
maclarian mods vtex <source>  
```

| Argument/Option | Type | Required | Default | Description |
|-----------------|------|----------|---------|-------------|
| `<source>` | Path | Yes | - | Mod directory(ies) or .pak file(s) to scan |

</div>

</details>