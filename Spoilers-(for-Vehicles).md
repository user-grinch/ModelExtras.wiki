# 🏎️ Active Spoilers (for Vehicles)

The **Active Spoiler** system allows vehicle spoilers and aerodynamic flaps to automatically deploy when reaching a specified speed threshold, and smoothly retract when slowing down.

> [!NOTE]
> This feature is **100% compatible with the ImVehFt (IVF)** `movspoiler` standard out-of-the-box — existing models adapted for IVF work seamlessly without modification.

---

## 🧩 Setup Methods

ModelExtras recognizes any frame or mesh beginning with the **`movspoiler`** node prefix:

```plaintext
chassis
 └── movspoiler             <-- Active spoiler (pitches along local X-axis)
```

You can set up active spoilers in two ways:

### 1. Plug-and-Play Dummy Naming (No JSONC Needed)

You can encode the target angle and animation time directly into the 3D model node name using underscores:

```plaintext
movspoiler_<ROTATION>_<TIME>
```

* **`<ROTATION>`** (*float*): Target tilt angle in degrees.
* **`<TIME>`** (*float*): Animation duration in milliseconds.

#### Examples:
* **`movspoiler_30_1500`**: Tilts by 30° over 1500 ms (1.5 seconds) once reaching trigger speed.
* **`movspoiler_15_800`**: Tilts by 15° over 800 ms (0.8 seconds).
* **`movspoiler`**: If named without numbers and without JSONC, default fallback values are used (3° tilt, 3000 ms duration, 20 km/h trigger speed).

---

### 2. JSONC Configuration (Advanced Setup)

Configure spoiler properties in your vehicle's `.jsonc` file in `ModelExtras/data/`. Settings in JSONC take precedence over node name numbers:

```jsonc
{
  "spoilers": {
    "movspoiler": {         // Must match the node name in the 3D model
      "rotation": 30.0,     // Target deployment angle in degrees
      "time": 1500,         // Animation duration in milliseconds
      "triggerspeed": 20.0  // Activation speed threshold
    }
  }
}
```

#### Multiple Active Spoilers / Flaps
You can define multiple independent spoilers (e.g. split wings, active front/rear aero flaps):

```jsonc
{
  "spoilers": {
    "movspoiler_left": {
      "rotation": 25.0,
      "time": 1000,
      "triggerspeed": 25.0
    },
    "movspoiler_right": {
      "rotation": 25.0,
      "time": 1000,
      "triggerspeed": 25.0
    }
  }
}
```

---

## 🎨 Parameters Explained

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| **`rotation`** | *float* | `30.0` (JSONC) / `3.0` (Node) | Target tilt angle in degrees when deployed. |
| **`time`** | *float* | `3000.0` | Duration of the transition animation in milliseconds. |
| **`triggerspeed`** | *float* | `20.0` | Speed threshold required to trigger deployment. |

---

## 📐 3D Modeling Guidelines

1. **Rotation Axis:** Spoilers rotate exclusively around their **local X-axis** (pitch).
2. **Pivot Placement:** In Blender, 3ds Max, or ZModeler, align the spoiler pivot's X-axis directly along the mechanical hinge line.
3. **Deployment Direction:** The rotation is applied backward/upward to raise the spoiler into the airflow.
4. **Smooth Interpolation:** Movement uses exponential smoothing rather than linear steps; retraction is naturally 50% faster than deployment, mimicking real automotive active aerodynamics.
5. **IVF Compatibility:** Existing vehicle models adapted with ImVehFt (IVF) `movspoiler` nodes work out-of-the-box.
