# Neon (for Vehicles)

> Available from v3.0+

## 💡 Overview

**Neon / Underglow** adds dynamic, high-definition ground illumination beneath vehicles in **GTA: San Andreas**. The neon projection automatically adapts to any vehicle's 3D bounding box dimensions (width and length) and geometry without requiring any 3D model (DFF) or texture (TXD) editing — the projection utilizes ModelExtras' built-in radial gradient texture.

Neon lights automatically synchronize with the vehicle's headlight status (including high-beam and fog light toggles), tilt naturally with motorcycle lean angles (`CBike`), and cleanly deactivate during critical edge cases (vehicle destruction, submerged in water, or flipped upside down).

---

## 🚀 Key Features

* **Zero DFF & TXD Modification:** Works out-of-the-box on any vanilla or modded vehicle model purely via JSONC configuration using the built-in ground texture.
* **Auto-Scaling Projection:** Dynamically scales to match the exact collision width ($X$) and length ($Y$) of any car, truck, or bike.
* **Dynamic Vehicle Color Sync:** Automatically reflects the car's real-time paint colors, Pay 'n' Spray resprays, and ModelExtras 128+ Carcols variations across all 4 paint slots (`"primary"`, `"secondary"`, `"tertiary"`, `"quaternary"`).
* **Smart Color Deduplication:** When using `"vehicle"` mode, if multiple paint slots share the exact same color, duplicate colors are automatically filtered out so the underglow stays solid rather than redundantly fading between identical colors.
* **Multi-Color Transitions:** Automatically cycles across all distinct vehicle paint colors with customizable cycle speed.
* **Rainbow Mode:** Features continuous full-spectrum RGB/HSV cycling or discrete 6-color stepped shifting.
* **Smooth Fade vs. Instant Step:** Switch between silky smooth color interpolation (`"smooth": true`) and instant discrete step color shifting (`"smooth": false`).
* **Motorcycle Lean Physics:** Automatically queries `CBike::m_mLeanMatrix` to tilt and bank the ground projection matrix with motorcycle lean angles during cornering.
* **Distance Falloff:** Seamlessly fades out with camera distance matching the global light shadow range.

---

## ⚙️ JSONC Configuration

Configure neon underglow in your vehicle's `.jsonc` file located in `ModelExtras/data/` (or any subfolder):

### 1. Minimal Shorthand Formats

You can enable neon with a single line using color keywords, hex codes, or RGB arrays:

```jsonc
{
  // Automatically cycle through all distinct vehicle paint colors
  "neon": "vehicle"
}
```

```jsonc
{
  // Follow vehicle's primary body paint color
  "neon": "primary"
}
```

```jsonc
{
  // Full-spectrum rainbow mode
  "neon": "rainbow"
}
```

```jsonc
{
  // Fixed custom hex color
  "neon": "#00E5FF"
}
```

```jsonc
{
  // Fixed custom RGB array [red, green, blue]
  "neon": [0, 229, 255]
}
```

---

### 2. Full Object Configuration

For advanced customization (transition style, speed, dimensions, continuous illumination, positioning):

```jsonc
{
  "neon": {
    "color": "vehicle",     // Color mode or custom color (see table below)
    "smooth": true,         // true: smooth color fade / breathe; false: instant discrete step
    "speed": 1.0,           // Color cycle speed multiplier (default: 1.0)
    "size": 1.0,            // Uniform scale (float) or independent axes (see below)
    "requires_lights": true,// true: illuminates only when vehicle lights are on; false: stays illuminated 24/7 (default: true)
    "offset": {             // 2D displacement shifting the ground light pool under the vehicle
      "x": 0.0,             // Lateral offset: Right (+) or Left (-)
      "y": 0.0              // Longitudinal offset: Forward (+) or Backward (-)
    }
  }
}
```

> [!TIP]
> Both `"color": "..."` and `"mode": "..."` can be used to set the color mode (e.g. `"mode": "rainbow"`).

---

### 3. Custom Width & Length Sizing

You can optionally override or fine-tune the width ($X$) and length ($Y$) scale independently, or supply a single number for uniform scaling:

```jsonc
{
  "neon": {
    "color": "vehicle",
    "size": {
      "x": 1.05,            // Width multiplier (left-to-right)
      "y": 1.15             // Length multiplier (front-to-back)
    }
  }
}
```

---

### 4. Ground Pool Displacement (`offset`)

If the vehicle body or chassis is asymmetrical, or if you want to shift the underglow pool further forward or backward:

```jsonc
{
  "neon": {
    "color": "vehicle",
    "offset": {
      "x": 0.0,             // Shift right (+) or left (-)
      "y": 0.35             // Shift forward (+) or backward (-)
    }
  }
}
```

---

## 🎨 Color Modes & Formats

| Mode / Value | Description |
| :--- | :--- |
| `"vehicle"` / `"all"` / `"both"` / `"car"` / `"carcols"` / `"dual"` | **Adaptive Vehicle Colors:** Automatically extracts distinct colors from the vehicle's paint slots (0–3). If the vehicle is single-color, it stays solid. If 2, 3, or 4 distinct colors are present, it smoothly cycles through them. |
| `"primary"` / `"body"` / `"main"` | Locks to the vehicle's primary paint color (Slot 0). |
| `"secondary"` / `"roof"` / `"stripe"` | Locks to the vehicle's secondary/roof/stripe color (Slot 1). |
| `"tertiary"` | Locks to the vehicle's tertiary paint color (Slot 2). |
| `"quaternary"` | Locks to the vehicle's quaternary paint color (Slot 3). |
| `"rainbow"` | Cycles through the full RGB rainbow spectrum. |
| `"#RRGGBB"` / `"#RGB"` / `"0xRRGGBB"` | Custom hex color code (e.g. `"#FF007F"`, `"#0FF"`, `"0x00E5FF"`). |
| `"#RRGGBBAA"` / `"#RGBA"` | Custom hex color with custom alpha / projection intensity. |
| `[255, 200, 0]` | RGB array format (`[red, green, blue, (alpha)]`). |
| `{ "r": 255, "g": 0, "b": 128 }` | RGB / RGBA object format (supports `"r"`/`"red"`, `"g"`/`"green"`, `"b"`/`"blue"`, `"a"`/`"alpha"`). |

---

## ⏱️ Animation & Transition Timings

The transition behavior depends on the `"smooth"` and `"speed"` settings:

* **Smooth Transitions (`"smooth": true`):**
  * **Rainbow:** Continuous HSV spectrum shift. One complete rainbow rotation takes $\mathbf{4.0\text{ s}}$ at `"speed": 1.0` ($\frac{4.0}{\text{speed}}$ seconds).
  * **Vehicle:** Seamless linear interpolation (`Lerp`) between distinct vehicle paint colors over a $\mathbf{4.0\text{ s}}$ full cycle at `"speed": 1.0`.
* **Discrete Stepped Transitions (`"smooth": false`):**
  * **Rainbow:** Steps through 6 distinct primary/secondary rainbow colors every $\mathbf{0.5\text{ s}}$ at `"speed": 1.0`.
  * **Vehicle:** Switches abruptly between distinct vehicle paint colors every $\mathbf{0.5\text{ s}}$ at `"speed": 1.0`.

---

## 💡 Activation & In-Game Behavior

* **Illumination Logic:**
  * **Standard Mode (`"requires_lights": true`, default):** Neon illuminates whenever vehicle lights are active:
    - Low-beam headlights active (nighttime or low ambient lighting).
    - High beams toggled on (Default key: `G`).
    - Front fog lights toggled on (Default key: `J`).
  * **Showcase / Continuous Mode (`"requires_lights": false`):** Neon stays illuminated continuously 24/7 (day and night, lights on or off), even when the vehicle is parked with the engine turned off.
* **Deactivation Guards:** Automatically turns off when:
  * Vehicle headlights and engine are turned off (when `"requires_lights": true`).
  * Vehicle health reaches $0.0$ (destroyed/exploded).
  * Vehicle is flipped upside down (`IsUpsideDown()`).
  * Vehicle is submerged in water (`bSubmergedInWater`).

---

## 🛠️ INI Master Toggle

Ensure the feature is enabled in `ModelExtras.ini`:

```ini
[FEATURES]
Neon = 1
```
