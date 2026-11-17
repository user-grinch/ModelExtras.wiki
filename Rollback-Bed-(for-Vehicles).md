# 🛻 Rollback Bed (Flatbed Tow Truck System)

The **Rollback Bed** feature transforms flatbed recovery trucks into fully functional car haulers (e.g. SLAMVAN, FLATBED, PACKER, DFT-30). It realistically animates both the **tilting flatbed platform** and the **telescoping hydraulic piston assembly**.

---

## 🧩 Supported Node Names

| Node Name | Type | Movement Axis | Description |
| :--- | :--- | :--- | :--- |
| `x_rb_bed` | Frame / Mesh | Local **X-Axis** (Rotation) | The main flatbed ramp platform. Tilts downward around its rear pivot to meet the ground. |
| `x_rb_hydraulics` | Frame / Mesh | Local **X-Axis** (Rotation) | The base hydraulic cylinder housing (shell). Rotates on its chassis hinge as the bed tilts. |
| `x_rb_hydraulic_1`<br/>`x_rb_hydraulic_2`<br/>`x_rb_hydraulic_X` | Frame / Mesh | Local **Z-Axis** (Translation) | The internal telescoping piston rod(s). Slides outward along its local Z-axis when deployed. |

---

## 🏗️ 3D Model Hierarchy & Guidelines

```plaintext
chassis
 ├── x_rb_bed               <-- Flatbed Platform (Tilts on rear pivot around local X-axis)
 └── x_rb_hydraulics        <-- Lower Hydraulic Cylinder Base (Hinged to chassis, rotates around local X-axis)
      └── x_rb_hydraulic_1  <-- First Stage Piston Rod (Slides along local Z-axis)
           └── x_rb_hydraulic_2  <-- Second Stage Piston Rod (Slides along local Z-axis)
```

> [!TIP]
> **Telescoping Pistons:** When multiple pistons are chained in a parent-child hierarchy (as shown above), each piston extends by `target_move`. For example, two 2.0-meter pistons provide a total telescoping stroke of 4.0 meters.

### Modeling Guidelines

1. **Rotation Axes:** Both `x_rb_bed` and `x_rb_hydraulics` rotate around their **local X-axis**. Align the pivot orientation accordingly in your 3D software (Blender, 3ds Max, ZModeler).
2. **Piston Axis Orientation:** Piston rods (`x_rb_hydraulic_X`) translate along their **local Z-axis** (`pos.z`). Align their local Z-axis in the direction of outward extension.
3. **Bed Pivot Placement:** Place the pivot of `x_rb_bed` at the rear chassis hinge point where the platform tilts to meet the pavement.
4. **Collision (.col):** Attach the flatbed collision mesh directly inside the `x_rb_bed` frame so vehicles can physically drive onto the tilted ramp.

---

## ⚙️ JSONC Configuration

Configure your rollback bed in your vehicle's `.jsonc` file in `ModelExtras/data/`:

```jsonc
{
  "rollback_bed": {
    "bed": {
      "target_rot": 12.0,       // Target downward tilt angle in degrees (x_rb_bed)
      "rot_speed": 1.0          // Tilt rotation speed multiplier
    },
    "hydraulics": {
      "target_rot": 18.0,       // Target rotation angle in degrees for hydraulic housing (x_rb_hydraulics)
      "rot_speed": 1.0,         // Rotation speed multiplier for hydraulic housing
      "target_move": 2.5,       // Maximum extension distance per piston in meters (x_rb_hydraulic_X)
      "move_speed": 1.0         // Linear extension and retraction speed multiplier
    }
  }
}
```

### Parameters Explained

#### `"bed"` Section
* **`target_rot`** (*float*): The target downward tilt angle (in degrees) when the bed is fully deployed.
* **`rot_speed`** (*float*, default: `1.0`): Speed multiplier for the bed tilting animation.

#### `"hydraulics"` Section
* **`target_rot`** (*float*): The target rotation angle (in degrees) for the lower hydraulic housing cylinder.
* **`rot_speed`** (*float*, default: `1.0`): Speed multiplier for the hydraulic housing rotation.
* **`target_move`** (*float*, default: `2.0`): Maximum travel distance (in game meters) each piston rod slides outward along the local Z-axis.
* **`move_speed`** (*float*, default: `1.0`): Linear expansion and retraction speed multiplier for the pistons.

> [!NOTE]
> **Default Behavior (Without JSONC):** If no `.jsonc` configuration file is present for the vehicle, the feature still functions automatically with default values (`target_move: 2.0`, `move_speed: 1.0`). All frames matching `x_rb_hydraulic_*` extend by 2.0 meters along their local Z-axis.

---

## 🎮 In-Game Controls & Behavior

* **Default Toggle Key:** Press **`K`** to deploy the bed ramp, and press again to retract.
* **Engine Requirement:** The vehicle engine must be running for hydraulic operation; if the engine is stopped or damaged, the bed will not move.
* **Mechanical Sound:** Plays a hydraulic switch sound effect when toggling.
* **Custom Keybind:** The toggle key can be customized in `ModelExtras.ini` under `[KEYS]` via `RollbackBedToggleKey` (default `0x4B` for `K`).
