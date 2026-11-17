# 🧼 DirtFX (Vehicle Dirt System)

**DirtFX** brings dynamic vehicle weathering to GTA San Andreas by progressively blending clean materials with dirty variants as the vehicle's in-game dirt level increases. Dirt buildup occurs naturally through driving off-road, rainy weather, and everyday gameplay across 16 discrete stages (0 to 15).

There are two primary ways to utilize DirtFX on vehicle models:

---

## 🔧 Method 1: Vanilla Engine Dirt (`vehiclegrunge256`)

For classic GTA San Andreas styling or simple mods without custom dirt textures:

- Assign the texture name **`vehiclegrunge256`** to any material (e.g. body panels or generic grime meshes).
- ModelExtras automatically hooks the game engine's internal 16-stage dirt texture array (`0xC02BD0`) and swaps textures as the vehicle gets dirty.
- No additional textures are required in your vehicle's `.txd`.

> ℹ️ **Note:** Only the exact name `vehiclegrunge256` is handled by the engine's built-in array. Any custom dirt textures must use Method 2.

---

## 🎨 Method 2: Custom Texture Pairs (Clean + Dirt)

ModelExtras allows any material on your vehicle (bodywork, windows, tires, bumpers, or interior) to have custom dynamic dirt blending by providing companion textures in the vehicle `.txd`.

### 🏷️ Naming Convention & Suffixes

1. Assign your standard clean texture to the material (e.g. `body`, `wheel_tyre`, `window`).
2. Add a matching dirt companion texture into your vehicle `.txd` using one of the supported suffixes:

| Suffix | Type | Description | Example Clean | Example Dirt |
|---|---|---|---|---|
| `_d` | Alpha Overlay | IVF standard dirt mask. RGB defines dirt color; Alpha defines grime density. | `body` | `body_d` |
| `_dirt` | Alpha Overlay | IVF standard dirt mask. Identical behavior to `_d`. | `wheel` | `wheel_dirt` |
| `_dt` | Diffuse Replacement | BTLC style. A complete opaque dirty texture blended over the clean texture. | `tyrewall` | `tyrewall_dt` |

### 🔍 How Suffixes Differ
- **Alpha Overlays (`_d`, `_dirt`):** Recommended for vehicle body panels, glass, and decals. The alpha channel determines where the dirt settles (e.g. concentrated around wheel wells and lower skirts). The vehicle's underlying paint color and specular reflections remain visible under the grime.
- **Diffuse Replacements (`_dt`):** Ideal for tires, mudflaps, or materials where the entire surface is replaced by a dirty version at maximum dirt level.

---

## 🏁 Paintjob & Remap Support (`_remap`)

Vehicles with multiple liveries or paintjob textures are fully supported:

- **Dedicated Dirt Textures:** If a paintjob has its own specific dirt texture (e.g. `body_remap1` and `body_remap1_d`), it will be used directly.
- **Shared Base Dirt:** If a livery does not have a dedicated dirt texture, ModelExtras automatically detects the `_remap` tag and applies the base texture's dirt overlay (e.g. `body_remap1` automatically blends with `body_dirt` or `body_d`). This eliminates the need to duplicate dirt textures for every paintjob.
- **GTA SA `#` Paintjobs:** Automatically resolves internal engine `#` paintjob texture identifiers (e.g. `#emap...` maps to `remap...`).

---

## ⚙️ Technical Details & Specifications

- **16 Discrete Stages:** Blends textures across 16 levels matching GTA SA's `m_fDirtLevel` (0 = spotless, 15 = fully covered).
- **Zero Overhead at Level 0:** Clean vehicles use their original textures directly with zero additional memory allocation or shader passes.
- **DirectX 9 Hardware Shader Blending:** Blending is computed using an optimized hardware pixel shader (`ps_2_0`) into an off-screen camera texture only when the vehicle's integer dirt level changes.
- **Resolution & Aspect Ratios:** Clean and dirt textures can have different resolutions. The target texture automatically scales to the highest resolution (power-of-two clamped between 256x256 and 2048x2048) using linear filtering.
- **Format Compatibility:** Supports DXT1, DXT3, DXT5, and uncompressed 32-bit texture formats.
- **Deferred Pipeline Safety:** Stateblocks and render targets are captured and restored explicitly, ensuring zero visual artifacts or depth conflicts when running with Proper Shaders, SkyGFX, or ENBSeries.
