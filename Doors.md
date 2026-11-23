# 🚪 Animated Doors (Sliding & Rotating Doors)

**AnimatedDoors** brings realistic, dynamic door animations to vehicle mods by reacting automatically to GTA San Andreas' native door open and close states. Whether you are building passenger minivans, delivery vans with sliding cargo doors, retro coupes, or supercars with scissor doors, doors can **slide** linearly or **rotate** on custom hinges.

You can animate multiple parts on the same door (such as interior trim, door handles, or window frames) by appending numeric suffixes:  
*(e.g. `x_sd_lr1`, `x_sd_lr2`, `x_rd_bonnet1`, `x_rd_bonnet2`)*

---

## 📦 3D Model Hierarchy & Pivot Setup

To set up animated doors in your 3D modeling software (3ds Max, Blender, ZModeler):

1. **Keep Native Dummies Under `chassis_dummy`:**
   * Keep the vanilla door dummies (`door_lf_dummy`, `door_rf_dummy`, `boot_dummy`, `bonnet_dummy`, etc.) directly under **`chassis_dummy`**.
   * **Do NOT delete them:** GTA San Andreas' engine requires native dummies to track door opening angles, trigger ped entry/exit animations, and calculate collisions/damage.
   * Simply leave them as **empty dummies** (or containing just the door collision model) by unlinking the visual door meshes (`_ok`, `_dam`).

2. **Add ModelExtras Dummies Alongside Them:**
   * Create and place your new `x_rd_*` or `x_sd_*` dummy directly under **`chassis_dummy`** as an additional node.
   * Link your visual door meshes (`_ok`, `_dam`) directly as children of the `x_rd_*` or `x_sd_*` dummy.
   * **Do NOT nest** `x_rd_*` or `x_sd_*` inside the vanilla door dummy (e.g. inside `door_lf_dummy` or `boot_dummy`). If nested, the game engine will rotate the parent dummy while ModelExtras rotates the child dummy, causing broken double-rotation.

3. **Hinge Pivot Placement:**
   * ModelExtras rotates and translates doors relative to the dummy's local pivot.
   * **Always place the dummy's pivot exactly on the physical hinge line** where the door pivots. If the pivot is left at the vehicle's origin, the door will swing unnaturally through the air.

---

## 🔄 Type 1 – Sliding Doors (Linear Translation)

Sliding doors move linearly parallel to the vehicle body. Ideal for minivans, delivery vans, campers, and futuristic vehicles.

### 🧩 Supported Node Names:
- **`x_sd_lf`** – Left front sliding door (`DOOR_FRONT_LEFT`)
- **`x_sd_rf`** – Right front sliding door (`DOOR_FRONT_RIGHT`)
- **`x_sd_lr`** – Left rear sliding door (`DOOR_REAR_LEFT`)
- **`x_sd_rr`** – Right rear sliding door (`DOOR_REAR_RIGHT`)

#### 🔄 Active Dashboard (AD) Compatibility:
ModelExtras also natively recognizes standard van and minibus prefixes from Active Dashboard:
- **`dvan_l`** / **`dvan_r`** – Van sliding door left / right
- **`dmbus_l`** / **`dmbus_r`** – Minibus sliding door left / right

### 📐 Motion & Kinematics:
- **Pop-out (X-axis):** During the initial 20% of opening, the door steps outward from the chassis along the lateral **X-axis** (default: `0.15` units) so it cleanly clears the body panels and wheel arches.
- **Slide (Y-axis):** The door slides smoothly along the longitudinal **Y-axis**. By default, it slides backwards as the door opens. Setting a negative `movmul` (e.g. `-1.0`) inverts the slide direction (slides forward).

---

## 🔁 Type 2 – Rotating Doors (Hinged Rotation)

Rotating doors pivot around a hinge point based on the in-game door open ratio. Ideal for scissor doors (Lambo-style), butterfly doors, gullwings, or custom clamshell hoods and trunks.

### 🧩 Supported Node Names:
- **`x_rd_lf`** – Left front rotating door (`DOOR_FRONT_LEFT`)
- **`x_rd_rf`** – Right front rotating door (`DOOR_FRONT_RIGHT`)
- **`x_rd_lr`** – Left rear rotating door (`DOOR_REAR_LEFT`)
- **`x_rd_rr`** – Right rear rotating door (`DOOR_REAR_RIGHT`)
- **`x_rd_bonnet`** – Engine hood / bonnet (`BONNET`)
- **`x_rd_boot`** – Trunk / boot (`BOOT`)

### 📐 Motion & Kinematics:
- **Side Doors:** Rotate around the vehicle's local **Z-axis** (yaw) up to **90°** by default (`ratio * mul * 90°`).
- **Bonnet & Boot:** Rotate around the vehicle's local **X-axis** (pitch) up to **45°** by default (`ratio * mul * 45°`).
- **Pop-out:** Optional outward step before rotating (X-axis for side doors, Z-axis for hood/trunk). Defaults to `0.0` (flush hinge).

---

## ⚙️ Configuration (JSONC)

Door animations work automatically with default values even without a `.jsonc` file (`mul: 1.0`, `popout: 0.0` for rotating doors; `movmul: 1.0`, `popout: 0.15` for sliding doors).

To customize travel distances, rotation angles, or pop-out offsets, add a `"doors"` block in your vehicle's `.jsonc` file located at:
* `ModelExtras/data/<FILENAME>.jsonc`
* Or inside your vehicle's mod folder in `modloader/`

### 🔧 Parameters:
- **`movmul`** *(Sliding Doors)*: Multiplier for sliding distance along the Y-axis (default: `1.0`). Use negative values (e.g. `-1.0`) to invert slide direction.
- **`mul`** *(Rotating Doors)*: Multiplier for hinge rotation angle (default: `1.0`):
  - Side doors: `1.0` = 90° max rotation.
  - Boot & Bonnet: `1.0` = 45° max rotation (`2.0` = 90°, `4.0` = 180°).
  - Negative values (e.g. `-1.0`) invert the rotation direction.
- **`popout`** *(Both Door Types)*: Outward translation distance before sliding or rotating:
  - **Rotating Doors:** Defaults to `0.0` (flush hinge; set to e.g. `0.10` if the door needs to pop out before swinging upward).
  - **Sliding Doors:** Defaults to `0.15` (ensures clearance from the body panels).

```jsonc
{
  "doors": {
    // Sliding rear van door (backward slide with outward pop-out)
    "x_sd_lr": {
      "movmul": 1.0,
      "popout": 0.15
    },
    // Front scissor door (wider swing angle)
    "x_rd_lf": {
      "mul": 1.22,
      "popout": 0.0
    },
    "x_rd_rf": {
      "mul": 1.22,
      "popout": 0.0
    },
    // Reverse-opening clamshell hood (inverted rotation angle)
    "x_rd_bonnet": {
      "mul": -1.0,
      "popout": 0.05
    },
    // Cargo truck rear door opening 180 degrees (4.0 * 45°)
    "x_rd_boot": {
      "mul": 4.0,
      "popout": 0.0
    }
  }
}
```
