# 🚪 Animated Doors (Sliding & Rotating Doors)

**AnimatedDoors** brings realistic, dynamic door animations to vehicle mods by reacting automatically to GTA San Andreas' native door open and close states. Whether you are building passenger minivans, delivery vans with sliding cargo doors, retro coupes, or supercars with scissor doors, doors can **slide** linearly or **rotate** on custom hinges.

You can animate multiple parts on the same door (such as interior trim, door handles, or window frames) by appending numeric suffixes:  
*(e.g. `x_sd_lr1`, `x_sd_lr2`, `x_rd_bonnet1`, `x_rd_bonnet2`)*

---

## 🔄 Type 1 – Sliding Doors (Linear Translation)

Sliding doors move linearly parallel to the vehicle body. Ideal for minivans, delivery vans, campers, and futuristic vehicles.

### 🧩 Supported Node Names:
- **`x_sd_lf`** – Left front sliding door (`DOOR_FRONT_LEFT`)
- **`x_sd_rf`** – Right front sliding door (`DOOR_FRONT_RIGHT`)
- **`x_sd_lr`** – Left rear sliding door (`DOOR_REAR_LEFT`)
- **`x_sd_rr`** – Right rear sliding door (`DOOR_REAR_RIGHT`)

#### 🔄 Legacy / External Mod Compatibility:
ModelExtras also natively recognizes standard van and minibus prefixes from IVF, Active Dashboard, and VehFuncs:
- **`dvan_l`** / **`dvan_r`** – Van sliding door left / right
- **`dmbus_l`** / **`dmbus_r`** – Minibus sliding door left / right

### 📐 Motion & Kinematics:
- **Pop-out (X-axis):** During the initial 20% of opening, the door steps outward from the chassis along the lateral **X-axis** (default: `0.15` units) so it cleanly clears the body panels and wheel arches.
- **Slide (Y-axis):** The door slides smoothly along the longitudinal **Y-axis**. By default, it slides backwards as the door opens. Setting a negative `movmul` (e.g. `-1.0`) inverts the slide direction (slides forward).

---

## 🔁 Type 2 – Rotating Doors (Hinged Rotation)

Rotating doors pivot around a hinge point based on the in-game door angle. Ideal for scissor doors (Lambo-style), butterfly doors, gullwings, or custom clamshell hoods and trunks.

### 🧩 Supported Node Names:
- **`x_rd_lf`** – Left front rotating door
- **`x_rd_rf`** – Right front rotating door
- **`x_rd_lr`** – Left rear rotating door
- **`x_rd_rr`** – Right rear rotating door
- **`x_rd_bonnet`** – Engine hood / bonnet
- **`x_rd_boot`** – Trunk / boot

### 📐 Motion & Kinematics:
- **Side Doors:** Rotate around the vehicle's **Z-axis** (yaw) up to **90°** by default (`ratio * mul * 90°`).
- **Bonnet & Boot:** Rotate around the vehicle's **X-axis** (pitch) up to **45°** by default (`ratio * mul * 45°`).
- **Pop-out:** Optional step outward (X-axis for side doors, Z-axis for hood/trunk). Defaults to `0.0` (flush hinge with no pop-out).

> 💡 **Crucial 3D Modeling Rule (Hinge Pivot):**  
> ModelExtras rotates the door directly around the node's local pivot point. In your 3D software (3ds Max, ZModeler, Blender), **always align the dummy's pivot with the physical hinge line of the door**. If the pivot is left at the center of the vehicle, the door will swing through the air unnaturally.

---

## 🛠️ JSON / JSONC Configuration (`doors`)

You can customize movement multipliers and pop-out offsets inside your vehicle's `.jsonc` configuration file.

### 📂 File Location
📌 **Path:** `ModelExtras/data/<model_name>.jsonc` or inside any ModLoader folder: `modloader/<AnyFolder>/<model_name>.jsonc`  
*(Always use model names instead of model IDs, e.g. `burrito.jsonc` or `infernus.jsonc`, to prevent ID conflicts with added vehicles).*

> ⚠️ **Note:** Every configuration file requires a metadata block before feature settings. See [METADATA](https://github.com/user-grinch/ModelExtras/wiki/Metadata).

### ⚙️ Parameters Explained

- **`movmul`** *(Sliding Doors: `x_sd_*`, `dvan_*`, `dmbus_*`)*: Multiplier for sliding distance along the Y-axis (default: `1.0`). Use negative values (e.g. `-1.0`) to invert the slide direction.
- **`mul`** *(Rotating Doors: `x_rd_*`)*: Multiplier for hinge rotation angle (default: `1.0`). Values greater than `1.0` create a wider swing, while negative values invert rotation direction.
- **`popout`** *(Both Door Types)*: Outward translation distance before sliding or rotating:
  - **Sliding Doors:** Default is `0.15` (ensures clearance from the quarter panel).
  - **Rotating Doors:** Default is `0.0` (flush hinge; set to e.g. `0.10` if the door needs to pop out before swinging upward).

### 🧪 Example Configuration

```jsonc
{
  "$schema": "https://raw.githubusercontent.com/user-grinch/ModelExtras/main/schema.json",
  "metadata": {
    "author": "ModelerName",
    "version": "1.0",
    "description": "Custom Sliding & Scissor Doors Setup"
  },
  "doors": {
    // Sliding rear van door (backward slide with 0.15 outward pop-out)
    "x_sd_lr": {
      "movmul": 1.0,
      "popout": 0.15
    },
    // Front scissor door: wider 110-degree vertical swing
    "x_rd_lf": {
      "mul": 1.22,
      "popout": 0.0
    },
    "x_rd_rf": {
      "mul": 1.22,
      "popout": 0.0
    },
    // Reverse-opening clamshell hood: inverted rotation angle
    "x_rd_bonnet": {
      "mul": -1.0,
      "popout": 0.05
    }
  }
}
```
