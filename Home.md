<p align="center">
  <img src="https://github.com/user-grinch/ModelExtras/blob/main/resource/ModelExtras.png" width="400">
</p>

**ModelExtras** is a modification that brings advanced functionality to vehicles in **GTA: San Andreas (v1.0 US)**, modernizing and replacing legacy mods like **ImVehFt (IVF)** and **Advanced Vehicle Sirens (AVS)**.

---

## 🚀 Getting Started

Check the sidebar for comprehensive guides on each feature!

### 1. Vehicle Adaptation
To use ModelExtras features, models must have the appropriate dummy nodes and material colors assigned. Existing vehicles adapted for **ImVehFt (IVF)** and **AVS** are fully compatible out-of-the-box.

> [!IMPORTANT]
> Remove any installed copies of **ImVehFt** or **AVS** to prevent conflicts.

### 2. Node Name Character Limit
The RenderWare engine limits node/frame names to **23 characters**. Ensure custom dummy names stay within this limit to avoid crashes.

### 3. JSONC Configuration
Vehicle settings can be configured using `.jsonc` files. See [Metadata](https://github.com/user-grinch/ModelExtras/wiki/Metadata) for the file structure and schema guide.

### 4. ModLoader Support
Vehicle configuration files (`.jsonc`, `.json`, `.eml`, `.ivfc`) can be placed directly alongside your vehicle models inside any ModLoader folder. ModelExtras automatically scans and prioritizes them without needing to touch the main `ModelExtras/data/` folder.

### 5. In-Game Controls
* **`MERELOAD` Cheat:** Type `MERELOAD` in-game to reload configs and vehicle data without restarting.
* **`Ctrl + Z` (ImGui Studio):** Press `Ctrl + Z` in-game to open the Studio overlay to inspect vehicle hierarchies and tweak settings live.
