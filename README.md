# Melta KiCad Library

Custom KiCad 9 component library for Melta's electronics projects.

## Contents

| Type | Location |
|------|----------|
| Symbols | `Melta.kicad_sym` |
| Footprints | `Melta.pretty/` |
| 3D Models | `Melta.3dshapes/` |

## Setup in KiCad

### 1. Add Path Variable

**Preferences → Configure Paths → +**

| Name | Path |
|------|------|
| `MELTA_LIB` | `C:\Users\msk\Documents\Repos\KiCad_MeltaLib` |

### 2. Register Libraries

**Symbol library** — Preferences → Manage Symbol Libraries → +
- Path: `${MELTA_LIB}/Melta.kicad_sym`
- Nickname: `Melta`

**Footprint library** — Preferences → Manage Footprint Libraries → +
- Path: `${MELTA_LIB}/Melta.pretty`
- Nickname: `Melta`

## Adding New Components

### Symbol

1. Open **Symbol Editor** (Tools → Symbol Editor)
2. In the left panel, select the **Melta** library
3. **File → Import Symbol** → select the `.kicad_sym` file
4. Choose the symbols to import → click **Import**
5. **File → Save** to write into `Melta.kicad_sym`

### Footprint

1. Open **Footprint Editor** (Tools → Footprint Editor)
2. In the left panel, select the **Melta** library
3. **File → Import Footprint** → select the `.kicad_mod` file
4. **File → Save to Active Library**

### 3D Model

1. Copy the `.step` file into `Melta.3dshapes/`
2. In Footprint Editor, open the footprint
3. **Edit → Footprint Properties → 3D Models tab → +**
4. Set path to `${MELTA_LIB}/Melta.3dshapes/<filename>.step`
5. Save the footprint
