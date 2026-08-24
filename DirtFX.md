## 🧼 Overview

**DirtFX** brings your vehicle models to life by dynamically blending clean and dirty textures based on the in-game **vehicle dirt level**. As your vehicle gets filthier through gameplay, so does its appearance — no scripting, animations, or hacks needed. Just smooth, natural grime buildup. 😎

There are **two main methods** to activate dirt blending with DirtFX:

## 🔧 Method 1 – Predefined Dirt Textures

For this method, simply **use any of the following predefined textures** in your model’s materials:

### 🛞 For Tyres:
- `tyrewall_dirt`

### 🚗 For Vehicle Body Grime:
- `vehiclegrunge_iv`
- `vehiclegrunge256`
- `vehiclegrunge512`
- `dirt_vehicle1` through `dirt_vehicle8`
- Any material with `[dirt]` in the texture name

These special textures are automatically replaced or blended depending on the vehicle’s dirt level. No extra setup needed — just assign them like normal materials in your model.

> 💡 **Note:** These textures are baked into the DirtFX system. As the vehicle gets dirty, they progressively show their grungy variants. They are ideal for tyres and large dirty patches on bodywork.

## 🌍 Method 2 – Universal Dirt Mapping (Clean + Dirt Texture Pair)

This powerful method allows **any texture** on your vehicle to support dynamic dirt blending — as long as you follow a simple naming convention and include the correct textures in your `.txd`.

### 📦 How it works:

1. **Assign your clean texture** like normal, e.g. `chassis_texture`.
2. **Provide a dirty version** of that same texture in your `.txd` file, with `_dt` added to the name:
   - `chassis_texture_dt`

3. DirtFX will automatically detect the `_dt` suffix and blend between `chassis_texture` and `chassis_texture_dt` depending on the vehicle's dirt level.
4. Your dirt textures shouldn't start with the `remap` keyword.

> 🧪 **Example**:  
> - `door_diffuse` (clean)  
> - `door_diffuse_dt` (dirty variant)  
> As the dirt level increases, the clean texture gradually mixes with its dirt counterpart for a realistic effect.

### 📝 Requirements:
- Both the **clean** and **dirt** textures must be present in the vehicle `.txd` file.
- The `_dt` texture should match the clean texture's resolution and UV layout for a seamless transition.
- Any texture can use this system — body panels, bumpers, even custom accessories!
- The both textures must be in Raw Raster (uncompressed - no DXT1/3/5 etc) 
![image](https://github.com/user-attachments/assets/293752c8-2ee7-4c14-ad2b-8b5fa940f49a)


## 🎨 Tips & Best Practices

- 🧽 **Keep your dirt subtle** — Avoid overly aggressive grime unless you're going for a junkyard aesthetic.
- 💾 **Optimize your `.txd`** — Dirt variants can increase file size. Consider keeping only the dirt textures and their clean variant without compression and applying DirtFx only to the main materials.
- 🧪 **Test in-game** — Watch how different parts of the vehicle blend as it gets dirty from driving. Fine-tune your textures for the best results.

## ⚙️ Behind the Scenes

DirtFX uses the game’s internal **dirt level system**, updated based on driving behavior (e.g., off-road, crashes, weather). It then **interpolates** between the clean and dirty textures in real time using custom shaders.