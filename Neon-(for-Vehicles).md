# Neon (for Vehicles)

Adds an underglow neon light beneath vehicles. It automatically scales to the vehicle's width and length, requiring no 3D model (DFF) or texture (TXD) editing.

---

## Features

* **No Model Editing:** Automatically sizes the neon pool to fit the vehicle's collision bounds.
* **Color Modes:** Supports vehicle paint colors (`"vehicle"`, `"primary"`, `"secondary"`, etc.), full rainbow cycling (`"rainbow"`), or custom hex/RGB colors.
* **Smart Colors:** Automatically filters duplicate colors when using `"vehicle"` mode on single-color vehicles so the light stays static.
* **Transition Options:** Choose between smooth color fading (`"smooth": true`) or instant color steps (`"smooth": false`).
* **Headlight Sync:** Turns on automatically with the vehicle's headlights, or can be set to stay on continuously (`"requires_lights": false`).

---

## Configuration

Add the `"neon"` property to your vehicle's `.jsonc` file in `ModelExtras/data/`:

### Shorthand (Quick Setup)

```jsonc
{
  // Cycle through vehicle paint colors
  "neon": "vehicle"
}
```

```jsonc
{
  // Match primary paint color
  "neon": "primary"
}
```

```jsonc
{
  // Rainbow color cycle
  "neon": "rainbow"
}
```

```jsonc
{
  // Custom hex color
  "neon": "#00E5FF"
}
```

```jsonc
{
  // Custom RGB array
  "neon": [0, 229, 255]
}
```

---

### Full Configuration

```jsonc
{
  "neon": {
    "color": "vehicle",     // Color mode or custom color (see table below)
    "smooth": true,         // true: smooth color fade; false: instant step transition
    "speed": 1.0,           // Transition speed multiplier (default: 1.0)
    "size": 1.0,            // Size scale (float or {"x": 1.0, "y": 1.0})
    "requires_lights": true,// true: on only with headlights; false: always on (default: true)
    "offset": {             // Ground pool position offset
      "x": 0.0,             // Lateral offset: Right (+) or Left (-)
      "y": 0.0              // Longitudinal offset: Forward (+) or Backward (-)
    }
  }
}
```

---

### Custom Dimensions & Offset

You can scale the width ($X$) and length ($Y$) independently, or adjust the center position:

```jsonc
{
  "neon": {
    "color": "vehicle",
    "size": {
      "x": 1.05,            // Width scale (left to right)
      "y": 1.15             // Length scale (front to back)
    },
    "offset": {
      "x": 0.0,             // Shift right (+) or left (-)
      "y": 0.2              // Shift forward (+) or backward (-)
    }
  }
}
```

---

## Color Modes

| Mode / Value | Description |
| :--- | :--- |
| `"vehicle"` / `"all"` / `"both"` | Cycles across the vehicle's paint colors. Stays static if the vehicle is single-color. |
| `"primary"` / `"body"` | Locks to the vehicle's primary paint color. |
| `"secondary"` / `"roof"` | Locks to the vehicle's secondary paint color. |
| `"tertiary"` | Locks to the vehicle's third paint color. |
| `"quaternary"` | Locks to the vehicle's fourth paint color. |
| `"rainbow"` | Cycles through the RGB rainbow spectrum. |
| `"#RRGGBB"` / `"#RGB"` | Custom hex color (e.g. `"#FF007F"`, `"#0FF"`). |
| `[255, 200, 0]` | RGB array `[red, green, blue]`. |
| `{ "r": 255, "g": 0, "b": 128 }` | RGB object format. |

---

## Behavior

* **Activation:**
  * By default (`"requires_lights": true`), neon illuminates when vehicle headlights are on.
  * Setting `"requires_lights": false` keeps neon on at all times (day or night, engine on or off).
* **Guards:** Neon automatically shuts off if the vehicle is destroyed, flipped upside down, or submerged in water.
