# 🎨 Custom Vehicle Colors (Carcols)

ModelExtras enhances vehicle painting in GTA San Andreas by supporting up to **4 distinct color slots** (Primary, Secondary, Tertiary, Quaternary) using 24-bit TrueColor RGB palettes.

---

## 🎨 3D Model Material Setup

Assign the following RGB material colors in your 3D modeling program (3ds Max, ZModeler, Blender) to define which parts of the vehicle receive each color slot:

| Color Slot | Material RGB Color | Macro Name | Description |
| :--- | :--- | :--- | :--- |
| **Primary (Color 1)** | `RGB(60, 255, 0)` | `VEHCOL_PRIMARY` | Main bodywork and chassis paint |
| **Secondary (Color 2)** | `RGB(255, 0, 175)` | `VEHCOL_SECONDARY` | Roof, bumpers, body stripes, or two-tone accents |
| **Tertiary (Color 3)** | `RGB(0, 255, 255)` | `VEHCOL_TERTIARY` | Interior upholstery, dashboard trim, stitching |
| **Quaternary (Color 4)** | `RGB(255, 0, 255)` | `VEHCOL_QUATARNARY` | Wheel rims, brake calipers, roll cages, or highlights |

> [!TIP]
> **Vanilla `carcols.dat` Fallback:** You do not need to create a custom `.jsonc` palette. If a vehicle has these material colors assigned but lacks a custom `"carcols"` JSONC block, ModelExtras automatically maps the slots to standard GTA SA `carcols.dat` color entries!

---

## ⚙️ Custom Palette Configuration (JSONC)

To define a custom 24-bit TrueColor palette and color combinations, add a `"carcols"` block in your vehicle's `.jsonc` file (in `ModelExtras/data/` or any ModLoader folder):

```jsonc
{
  "carcols": {
    "colors": [
      { "red": 215, "green": 25, "blue": 25 },    // Index 0: Racing Red
      { "red": 20, "green": 20, "blue": 20 },      // Index 1: Gloss Black
      { "red": 240, "green": 240, "blue": 240 },  // Index 2: Alpine White
      { "red": 25, "green": 85, "blue": 185 }     // Index 3: Deep Blue
    ],
    "variations": [
      // Variation 1: Red body, black roof & interior, white wheels
      { "primary": 0, "secondary": 1, "tertiary": 1, "quaternary": 2 },

      // Variation 2: Deep blue body, white roof, black interior & wheels
      { "primary": 3, "secondary": 2, "tertiary": 1, "quaternary": 1 },

      // Variation 3: Full monochrome stealth black
      { "primary": 1, "secondary": 1, "tertiary": 1, "quaternary": 1 }
    ]
  }
}
```

- **`colors`**: A list of 24-bit RGB colors available for this vehicle model.
- **`variations`**: Color presets applied when the vehicle spawns or gets resprayed at Pay 'n' Spray. Each field references a `0`-based index from the `colors` list above.

---

## 🌐 Multiplayer / SA-MP Compatibility
When a supported **SA-MP (San Andreas Multiplayer)** client is detected, ModelExtras automatically disables custom carcols overriding to prevent synchronization issues with multiplayer net-engine vehicle color tables.

---

## 🛠️ INI Configuration (`ModelExtras.ini`)

You can toggle the custom carcols feature under `[FEATURES]` in `ModelExtras.ini`:

```ini
[FEATURES]
Carcols = 1       # Custom carcols loader (automatically disabled in SA-MP)
```
