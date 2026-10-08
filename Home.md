<p align="center">
  <img src="https://github.com/user-grinch/ModelExtras/blob/main/resource/ModelExtras.png" width="400">
</p>

**ModelExtras** is a modification that brings advanced functionality to vehicles in **GTA: San Andreas (v1.0 US)**. It integrates and modernizes legacy vehicle lighting (ImVehFt / IVF), emergency siren patterns (AVS), custom license plates, exhaust smoke, backfire flames, interactive dashboard gauges, and dynamic animations into a unified, zero-allocation rendering engine.

---

## 🚀 Getting Started

### 1. Model Adaptation
To take advantage of ModelExtras features, models must have appropriate dummy nodes and magic material colors assigned. Explore the sidebar links for step-by-step guides for each vehicle, pedestrian, and weapon component.

### 2. Replace Legacy Mods
ModelExtras natively replaces:
* **ImVehFt (IVF)**
* **Advanced Vehicle Sirens (AVS)**
* Legacy carcols and plate plugins

Remove any duplicate copies of ImVehFt or AVS to avoid hook conflicts.

### 3. Node Name Character Limits
The RenderWare engine limits frame node names to **23 characters**. Ensure custom dummy names (e.g. `x_exhaust1`, `foglight_l`, `indicator_rf`) stay within this limit.

### 4. JSONC Configuration Files
Vehicle configurations are defined using standard `.jsonc` files (JSON with comments `//` or `/* */`) located in `ModelExtras/data/` or any subfolder within `modloader/`.

```jsonc
{
  "metadata": {
    "author": "Grinch_",
    "desc": "Vehicle Model Configuration",
    "creationtime": "2026-09-01",
    "minver": 30000
  },
  "lights": {
    "inertia": 0.45
  }
}
```

### 5. In-Game Live Reloading
You can reload `.jsonc` data files and INI configuration dynamically while in-game by typing the cheat code **`MERELOAD`** while inside a vehicle.

---

## 📚 Documentation Index

Check the sidebar for comprehensive documentation:
* [Metadata Specification](https://github.com/user-grinch/ModelExtras/wiki/Metadata)
* [Vehicle Lights](https://github.com/user-grinch/ModelExtras/wiki/Vehicle-Lights)
* [Neon / Underglow](https://github.com/user-grinch/ModelExtras/wiki/Neon-%28for-Vehicles%29)
* [Emergency Lights & Sirens](https://github.com/user-grinch/ModelExtras/wiki/Emergency-Lights--Siren-Feature-%28for-vehicles%29)
* [ExhaustFx & Backfire](https://github.com/user-grinch/ModelExtras/wiki/ExhaustFx)
* [HD License Plates](https://github.com/user-grinch/ModelExtras/wiki/License-Plates-%28for-Vehicles%29)
* [Vehicle Sound Effects](https://github.com/user-grinch/ModelExtras/wiki/Vehicle-Sound-Effects)
* [Developer C-ABI API](https://github.com/user-grinch/ModelExtras/wiki/Developer-API)
* [SA-MP & open.mp Integration](https://github.com/user-grinch/ModelExtras/wiki/SA-MP-&-open.mp-Integration)

**Happy Modding! 🎮**
