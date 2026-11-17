# 🎨 Random Remap (Texture Variations)

The **Random Remap** feature allows your vehicle to spawn with a **random texture variation** each time it is loaded into the game world.

This is ideal for adding visual variety across traffic — such as taxis with different liveries, delivery vans with various company logos, or cars with alternative interior trims.

---

## 🚀 Key Features

* **Zero DFF & JSON Configuration:** Purely TXD-based. No 3D model editing, dummy nodes, or JSON configuration required.
* **Automatic Base Texture Inclusion:** The default material texture in your `.dff` acts as variation `0`, seamlessly participating in the random spawn pool alongside your remap textures.
* **Automatic DirtFX Integration:** DirtFX automatically applies the base dirt texture (e.g. `body_dirt`) to all `_remap` variations — no need to create separate dirt textures for each livery variant!
* **Multi-Material Support:** You can have independent remap sets on different parts of the same car (e.g. liveries and interior trims); they synchronize to the vehicle's assigned variation index.
* **Script & Modder API:** Mission scripts, CLEO, and ASI mods can query or override the active variation index via the ModelExtras API (`ME_SetRemapIndex` / `ME_GetRemapIndex`).

---

## ⚙️ How It Works

1. **Base Texture:** The original texture assigned to your vehicle's material in the `.dff` model (e.g. `body`).
2. **Variation Textures:** Additional textures in the vehicle's `.txd` file ending with the `_remap` suffix:
   - `body` *(Index 0 — Original base texture)*
   - `body_remap1` *(Index 1)*
   - `body_remap2` *(Index 2)*
   - `body_remap3` *(Index 3 — up to unlimited variations!)*

When a vehicle spawns in traffic or is created by a script, ModelExtras randomly picks one of the available variations.

---

## 💡 Paintjobs vs Random Remap

* **Vanilla GTA SA Paintjobs:** Use textures like `#remapelegybody128` or `remap_fica`. These are fixed paintjobs typically applied manually via tuning shops (TransFender, Wheel Arch Angels) or specific car color combinations.
* **ModelExtras Random Remap:** Uses textures ending with `_remap` (e.g. `body_remap1`). These spawn automatically and randomly across ambient game traffic.

---

## 🖼️ Example

![image](https://github.com/user-attachments/assets/f797d7bb-89ba-478f-9cf3-cbab457ab108)

You can place an unlimited number of remap variants (`_remap1`, `_remap2`, `_remap3`, etc.) directly inside the vehicle's `.txd` file.
