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
    "version": "1.0",
    "desc": "Vehicle Model Configuration",
    "creationtime": "2026-09-01",
    "minver": 30100
  },
  "lights": {
    "inertia": 0.45
  }
}
```

Include the `metadata` object in every complete, distributed vehicle configuration. Feature-page examples may show only the relevant settings; see [Metadata](https://github.com/user-grinch/ModelExtras/wiki/Metadata) for the fields and runtime behavior.

### 5. In-Game Live Controls & ImGui Studio
* **Cheat Code (`MERELOAD`):** Type **`MERELOAD`** in-game to hot-reload all `.jsonc` vehicle configurations, INI options, audio tracks, and textures in real-time without restarting the game.
* **In-Game ImGui Studio & Workshop (`Ctrl + Z`):** Press **`Ctrl + Z`** while in-game to toggle the built-in **ModelExtras Studio & Workshop** overlay. This interactive menu allows modders and players to:
  * Inspect live vehicle node/dummy hierarchies (RW Frame Node Tree).
  * Live-tweak light coronas, ground shadows, deferred point lights, and material colors on the fly.
  * Adjust and save `ModelExtras.ini` configuration options directly from within the game.
  *(Keys can be customized in `ModelExtras.ini` via `ImGuiKey = 0x5A` and `ImGuiKeyCombination = 0x11`).*

### 6. Unlimited Model IDs & ModLoader Priority
* **Limit Adjuster Support (FLA / OLA):** ModelExtras dynamically queries vehicle models and pools with zero hardcoded vehicle ID limits (no 400–611 restrictions). It seamlessly supports new added vehicles and custom vehicle IDs.
* **ModLoader Integration (`ModLoaderData = 1`):** Per-vehicle data configurations (`.jsonc`, `.json`, `.eml`, `.ivfc`) can be placed directly alongside vehicle models inside any ModLoader folder. ModelExtras automatically scans and prioritizes them without needing to touch the main `ModelExtras/data/` folder.

---

## 📚 Documentation Index

Check the sidebar for comprehensive documentation of all features!

**Happy Modding! 🎮**
