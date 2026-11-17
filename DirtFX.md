# 🧼 DirtFX (Vehicle Dirt System)

**DirtFX** brings dynamic vehicle weathering to GTA San Andreas by progressively applying mud, grime, and road dirt as vehicles are driven off-road, through rainy weather, or in regular gameplay across 16 dirt stages (from level 0 spotless clean to level 15 heavily caked in mud).

ModelExtras offers two ways to adapt vehicles for DirtFX:

---

## 🔧 Method 1: Predefined Dirt Textures (No Extra Files Needed)

If you just want your vehicle model to get dirty without adding any extra textures into your vehicle's `.txd`, simply assign one of the following predefined texture names to your material in your 3D modeling software (3ds Max, ZModeler, Blender):

### 🚗 Vehicle Body & Windows:
- **`vehiclegrunge256`**: Standard GTA San Andreas dirt texture.
- **`vehiclegrunge512`**: High-definition 512x512 dirt texture with sharper grime details.
- **`vehiclegrunge_iv`**: Ultra-high-definition 1024x1024 IVF-style mud and road grime overlay. *(The alias `vehicle_genericmud_truck` is also supported).*

### 🛞 Tyres:
- **`tyrewall_dirt`**: Built-in muddy tyre texture that automatically accumulates dirt as the vehicle drives.  
  > 💡 *If you want custom tyre dirt, you can include your own `tyrewall_dirt_dt` in your vehicle's `.txd` and ModelExtras will automatically prioritize your custom texture.*

---

## 🎨 Method 2: Custom Dirt Textures (Clean + Dirt Pairs)

For custom materials (bodywork, custom wheels, glass, interior, or bumpers), you can provide dedicated dirt companion textures directly inside your vehicle's `.txd`.

### 🏷️ Naming Convention & Suffixes

1. Assign your standard clean texture to the material in your 3D model (e.g. `body`, `custom_wheel`, `windscreen`).
2. Add a matching dirt companion texture into your vehicle's `.txd` using one of the supported suffixes:

| Suffix | Type | Best For | Example Clean | Example Dirt |
|---|---|---|---|---|
| `_d` | Alpha Overlay | Body panels, glass, decals | `body` | `body_d` |
| `_dirt` | Alpha Overlay | Body panels, glass, decals | `wheel` | `wheel_dirt` |
| `_dt` | Diffuse Replacement | Tyres, mudflaps, rubber trims | `tyrewall` | `tyrewall_dt` |

### 🔍 Choosing the Right Suffix:
- **Alpha Overlays (`_d` or `_dirt`):**  
  The dirt texture acts as a mask over your clean texture. Dirt gathers according to the texture's alpha channel (transparency), while the vehicle's original paint color, reflections, and decals stay visible underneath. This is ideal for painted metal and windows.
- **Diffuse Replacements (`_dt`):**  
  The dirt texture is a full, opaque replacement that gradually fades in over the clean texture as the car gets dirtier. This is ideal for tyres and mudflaps where mud completely coats the surface.

---

## 🏁 Paintjobs & Liveries (`_remap`)

Vehicles with paintjobs or liveries are fully supported without duplicating texture files:

- **Automatic Shared Dirt:** If your vehicle has liveries using the `_remap` tag (e.g. `body_remap1`, `body_remap2`), ModelExtras automatically applies the base dirt texture (`body_d` or `body_dirt`) to all liveries. You don't need to create separate dirt textures for every single livery.
- **Custom Livery Dirt:** If a specific paintjob requires its own unique dirt pattern (e.g. mud splatters matching a specific rally sponsor layout), simply add `body_remap1_d` to the `.txd` and ModelExtras will use it instead.

---

## 📦 Texture Formats & Modder Guidelines

- **Compression (D3D / TXD):**
  - **DXT1:** Recommended for opaque textures like `_dt` diffuse tyre replacements.
  - **DXT5:** Recommended for `_d` and `_dirt` alpha overlays to ensure smooth, high-quality gradient transitions on dirt edges.
- **Resolutions:** Clean textures and dirt textures do not need to be the same size. For instance, a 1024x1024 body texture can easily use a 512x512 dirt mask, or vice versa.
- **Performance:** When a vehicle is completely clean (level 0), DirtFX uses the original clean textures directly with zero blending overhead.
- **Compatibility:** DirtFX is fully compatible with graphics enhancements including SkyGFX, Proper Shaders, and ENBSeries.
