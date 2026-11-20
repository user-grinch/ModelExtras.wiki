# 🚶 Dynamic Pedestrian Colors (PedCols)

Inspired by **GTA Vice City Stories**, this feature enables randomized clothing and skin color variations for pedestrians in **GTA San Andreas**. Each material layer (Primary, Secondary, Tertiary, Quaternary) supports multiple RGB presets for dynamic variation.

---

## 🎨 3D Model Material Setup

Assign these RGB material colors in your 3D modeling software (3ds Max, Blender, ZModeler) to define which parts of the pedestrian use each color slot:

| Layer Slot | Material RGB Color | Macro Name | Description |
| :--- | :--- | :--- | :--- |
| **Primary (Color 1)** | `RGB(60, 255, 0)` | `VEHCOL_PRIMARY` | Main shirt, jacket, or torso garment |
| **Secondary (Color 2)** | `RGB(255, 0, 175)` | `VEHCOL_SECONDARY` | Pants, trousers, or secondary clothing layer |
| **Tertiary (Color 3)** | `RGB(0, 255, 255)` | `VEHCOL_TERTIARY` | Shoes, hats, beanies, or bandana accents |
| **Quaternary (Color 4)** | `RGB(255, 0, 255)` | `VEHCOL_QUATARNARY` | Badges, wristbands, belts, or detail highlights |

> [!TIP]
> Texture areas meant for color variations should be grayscale or white (`#FFFFFF`) so the colors modulate cleanly. Elements that must remain constant (face, eyes, etc.) should not use these colors.

---

## ⚙️ Configuration (JSONC)

Pedestrian color palettes and variations are defined in `.jsonc` files located at:
* `ModelExtras/data/<FILENAME>.jsonc`
* Or inside your ped's mod folder in `modloader/`

Both model name (recommended) and model ID are valid filenames (e.g. `fam1.jsonc` or `105.jsonc`). Using model names prevents ID conflicts when using added peds.

- **`colors`**: List of RGB color values available for this pedestrian model. Each entry defines `red`, `green`, and `blue` values (`0` to `255`).
- **`variations`**: List of color combinations randomly selected when each pedestrian spawns in the world. Each slot references a zero-based index from the `colors` list:
  - `primary`: Index for the primary material layer.
  - `secondary`: Index for the secondary material layer *(optional)*.
  - `tertiary`: Index for the tertiary material layer *(optional)*.
  - `quaternary`: Index for the quaternary material layer *(optional)*.

```jsonc
{
  "pedcols": {
    "colors": [
      { "red": 25,  "green": 120, "blue": 40  },  // Index 0: Green
      { "red": 20,  "green": 20,  "blue": 20  },  // Index 1: Black
      { "red": 230, "green": 230, "blue": 230 },  // Index 2: White
      { "red": 45,  "green": 70,  "blue": 115 }   // Index 3: Blue
    ],
    "variations": [
      // Variation 1: Green shirt, black pants, white shoes, green bandana
      { "primary": 0, "secondary": 1, "tertiary": 2, "quaternary": 0 },

      // Variation 2: White shirt, blue pants, black shoes, white bandana
      { "primary": 2, "secondary": 3, "tertiary": 1, "quaternary": 2 }
    ]
  }
}
```
