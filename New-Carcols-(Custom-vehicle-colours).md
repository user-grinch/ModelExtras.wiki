# 🎨 Custom Vehicle Colors (Carcols)

ModelExtras supports up to **4 distinct vehicle color slots** (Primary, Secondary, Tertiary, Quaternary). This feature is fully compatible with vehicles adapted for **ImVehFt (IVF)**, and supports both `.jsonc` and legacy `.ivfc` configuration files.

---

## 🎨 3D Model Material Setup

Assign these RGB material colors in your 3D modeling software (3ds Max, ZModeler, Blender) to define which parts of the vehicle use each color slot:

| Color Slot | Material RGB Color | Macro Name | Description |
| :--- | :--- | :--- | :--- |
| **Primary (Color 1)** | `RGB(60, 255, 0)` | `VEHCOL_PRIMARY` | Main bodywork paint |
| **Secondary (Color 2)** | `RGB(255, 0, 175)` | `VEHCOL_SECONDARY` | Roof, bumpers, body stripes, or accents |
| **Tertiary (Color 3)** | `RGB(0, 255, 255)` | `VEHCOL_TERTIARY` | Interior trim, upholstery, stitching |
| **Quaternary (Color 4)** | `RGB(255, 0, 255)` | `VEHCOL_QUATARNARY` | Wheel rims, brake calipers, or detail highlights |

> [!NOTE]
> If a vehicle uses these material colors without a custom color palette in its config, it automatically uses the standard colors from vanilla `carcols.dat`.

---

## ⚙️ Custom Palette Configuration (JSONC)

To define a custom color palette and combinations, add a `"carcols"` block in the vehicle's `.jsonc` file:

```jsonc
{
  "carcols": {
    "colors": [
      { "red": 215, "green": 25, "blue": 25 },    // Index 0: Red
      { "red": 20, "green": 20, "blue": 20 },      // Index 1: Black
      { "red": 240, "green": 240, "blue": 240 },  // Index 2: White
      { "red": 25, "green": 85, "blue": 185 }     // Index 3: Blue
    ],
    "variations": [
      // Variation 1: Red body, black roof & interior, white wheels
      { "primary": 0, "secondary": 1, "tertiary": 1, "quaternary": 2 },

      // Variation 2: Blue body, white roof, black interior & wheels
      { "primary": 3, "secondary": 2, "tertiary": 1, "quaternary": 1 },

      // Variation 3: Full monochrome black
      { "primary": 1, "secondary": 1, "tertiary": 1, "quaternary": 1 }
    ]
  }
}
```

- **`colors`**: List of RGB colors available for this vehicle model.
- **`variations`**: Color combinations applied when the vehicle spawns or gets resprayed. Each value refers to an index from the `colors` list.

---

## 🌐 SA-MP Compatibility
ModelExtras automatically disables this feature when playing SA-MP to prevent vehicle color conflicts with servers.
