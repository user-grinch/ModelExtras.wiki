## 🚪 Overview

**AnimatedDoors** brings dynamic realism to your vehicle mods by enabling smooth, believable door animations — from sleek sliding mechanisms to satisfying hinges. Whether you're crafting a futuristic minivan or a retro coupe, doors can now **slide** or **rotate** open and closed automatically using preset bone animations.

You can use as many of these nodes as you want by adding suffix 1, 2, 3... (Ex: x_sd_lf1,x_sd_lf2, x_sd_lf3...)

There are **two main animation types**, each triggered by specific node names:

## 🔄 Type 1 – Slider Doors

These doors **slide along a linear path**, typically parallel to the vehicle body. Ideal for minivans, futuristic vehicles, or specialty mods.

### 🧩 Supported Node Names:
- `x_sd_lf` – left front sliding door  
- `x_sd_rf` – right front sliding door  
- `x_sd_lr` – left rear sliding door  
- `x_sd_rr` – right rear sliding door

> 📁 **Attach your door geometry** under one of these node names to activate sliding behavior. The system handles the animation axis and range.

## 🔁 Type 2 – Rotate Doors

These doors **pivot on a hinge**, emulating traditional car doors.

### 🧩 Supported Node Names:
- `x_rd_lf` – left front rotating door  
- `x_rd_rf` – right front rotating door  
- `x_rd_lr` – left rear rotating door  
- `x_rd_rr` – right rear rotating door
- `x_rd_bonnet` – bonnet 
- `x_rd_boot` – boot 

> 🧠 ModelExtras calculates hinge motion from the door's open ratio and configured movement. Set the frame pivot and orientation correctly in the model so it rotates around the intended hinge.

## ⚙️ Use a **JSONC file** integration to config the Doors

### 📂 **File Location & Structure**
📌 **Path:** `ModelExtras/data/<FILENAME>.jsonc` or `modloader/AnyFolder/<FILENAME>.jsonc`

Both model ID and model name are valid `FILENAME` (e.g. `602.jsonc` or `alpha.jsonc`). 
<br/>
**💡Tip: It is recommended to use model names instead of model IDs to avoid conflicts with other mods — especially when using added vehicles.**

### ⚠️​ **Attention:**
**Every JSONC configuration requires a metadata specification before any other settings. See here: [METADATA](https://github.com/user-grinch/ModelExtras/wiki/Metadata)**

➡️​ **Both types of animated doors support movement multipliers and a pop-out offset in your model’s `.jsonc` configuration:**

* **`movmul`** (for Sliding Doors `x_sd_*`): Multiplier for the slide movement. Negative values invert the slide direction.
* **`mul`** (for Rotating Doors `x_rd_*`): Multiplier for the hinge rotation. Negative values invert the rotation direction.
* **`popout`** (for Both Doors): Amount that the door pops outward from the chassis before sliding/rotating (default: `0.15`).

### 🧪 Example:
```jsonc
{
  "doors": {
    "x_sd_lf": { 
        "movmul": 1.0, 
        "popout": 0.15 
    },
    "x_rd_lf": { 
        "mul": 1.0, 
        "popout": 0.15 
    }
  }
}
```
