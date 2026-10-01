## 🧼 Overview

**DirtFX** brings your vehicle models to life by dynamically blending clean and dirty textures based on the in-game **vehicle dirt level**. As your vehicle gets filthier through gameplay, so does its appearance — no scripting, animations, or hacks needed. Just smooth, natural grime buildup. 😎

There are **two main methods** to activate dirt blending with DirtFX:

---

## 🔧 Method 1 – Predefined Dirt Textures

For this method, simply **use any of the following predefined textures** in your model’s materials:

### 🛞 For Tyres:
- `tyrewall_dirt`

### 🚗 For Vehicle Body Grime:
- `vehiclegrunge_iv` (IVF HD dirt)
- `vehiclegrunge256` (GTA SA default)
- `vehiclegrunge512` (512x512 HD dirt)
- `vehicle_genericmud_truck` (Heavy mud / offroad)
- `dirt_vehicle1` through `dirt_vehicle8` (GTA V style dirt maps)
- Any material with `[dirt]` in the texture name (e.g., `glass[dirt]`, `body[dirt]`)

These special textures are automatically replaced or blended depending on the vehicle’s dirt level. No extra setup needed — just assign them like normal materials in your model.

> 💡 **Note:** These textures are baked into the DirtFX system. As the vehicle gets dirty, they progressively show their grungy variants. They are ideal for tyres and large dirty patches on bodywork.

---

## 🌍 Method 2 – Universal Dirt Mapping (Clean + Dirt Texture Pair)

This powerful method allows **any texture** on your vehicle to support dynamic dirt blending — as long as you follow a simple naming convention and include the matching textures in your `.txd`.

### 📦 How it works:

1. **Assign your clean texture** like normal, e.g. `chassis_texture` or `remap_body`.
2. **Provide a dirty version** of that same texture in your `.txd` file using one of the supported suffixes:
   - `_d` (e.g., `chassis_texture_d`, `Tyre_D`, `remap_fica_d`) — *Industry & IVF standard*
   - `_dt` (e.g., `chassis_texture_dt`, `door_diffuse_dt`)
   - `_dirt` (e.g., `chassis_texture_dirt`, `interior_dirt`)

3. DirtFX will automatically detect the dirt variant and smoothly blend between the clean and dirty textures across 16 dirt stages as the vehicle drives.
4. Vehicles with custom paintjobs / remap textures (e.g., `remap_body` + `remap_body_d`) are fully supported!

> 🧪 **Example**:  
> - `door_diffuse` (clean)  
> - `door_diffuse_d` / `door_diffuse_dt` (dirty variant)  
> As the dirt level increases, the clean texture gradually mixes with its dirt counterpart for a realistic effect.

### 📝 Requirements:
- Both the **clean** and **dirt** textures must be present in the vehicle `.txd` file.
- The dirt texture should match the clean texture's resolution and UV layout for a seamless transition.
- Any texture can use this system — body panels, bumpers, glass, wheels, or custom accessories!
- Standard compression formats are fully supported: **DXT1** for clean textures and **DXT5** (with alpha channel) for dirt textures.

---

## 🎨 Tips & Best Practices

- 🧽 **Keep your dirt subtle** — Avoid overly aggressive grime unless you're going for a junkyard aesthetic.
- 💾 **Optimize your `.txd`** — Use DXT1 for diffuse textures and DXT5 for dirt maps to maintain high visual quality while keeping file sizes lightweight.
- 🧪 **Test in-game** — Watch how different parts of the vehicle blend as it gets dirty from driving. Fine-tune your textures for the best results.

## ⚙️ Behind the Scenes

DirtFX integrates with the game’s internal **dirt level system**, updating dynamically based on driving behavior (off-road, crashes, rain, weather). It then blends the clean and dirty textures across 16 discrete levels in real time.