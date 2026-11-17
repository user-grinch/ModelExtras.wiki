# 🪪 License Plates (HD Regional & Illuminated Plates)

ModelExtras features a high-definition **License Plate** rendering system that is **100% compatible with the IVF (Improved Vehicle Features) standard**.

It automatically provides region-specific plate textures based on the current in-game city or countryside location, high-resolution dynamic character rasterization, and **emissive nighttime plate illumination** when headlights are turned on.

---

## 🎨 1. Material Setup for 3D Models

To adapt your vehicle's license plate mesh:

1. In 3ds Max, Blender, or ZModeler, assign a material named **`carpback`** to the license plate geometry polygon.
2. If your model uses separate text polygons, name the material **`carplate`**. Any material with names starting with `plate_` or matching the standard 4:1 plate ratio (256x64 pixels) is also automatically detected.
3. Apply standard rectangular UV mapping (4:1 aspect ratio) across the plate polygon.
4. ModelExtras automatically handles background texture substitution and renders dynamic characters. No additional plate textures are needed in your vehicle's `.txd`.

---

## 🌆 2. Regional Plate Textures

The plugin detects the vehicle's zone and automatically applies authentic San Andreas regional license plates:

| Zone / Region | Daytime Texture | Nighttime Illuminated Texture |
| :--- | :--- | :--- |
| **Los Santos** (City) | `plate_ls` | `plate_ls_l` |
| **San Fierro** (City) | `plate_sf` | `plate_sf_l` |
| **Las Venturas** (City) | `plate_lv` | `plate_lv_l` |
| **Red County / Countryside / Desert** | `plate_cs` | `plate_cs_l` |

> 💡 *All high-definition plate background textures and font characters are built directly into ModelExtras, ready to use out-of-the-box.*

---

## 🌙 3. Automatic Nighttime & Headlight Illumination

When vehicle headlights are turned on or when driving at night with the engine running:

1. The background texture automatically switches to its emissive night version (`plate_*_l`).
2. The material's ambient surface reflectance is boosted to emissive levels (`MaterialAmbientOn`), creating a realistic glowing license plate light effect.

---

## 🌐 4. SA-MP Multiplayer Support

ModelExtras includes native multiplayer hook integration for SA-MP (supporting versions `0.3.7-R1`, `0.3.7-R3/R3-1`, `0.3.7-R5`, and `0.3.DL-1`):

- When a server assigns custom vehicle text using `SetVehicleNumberPlate()`, ModelExtras captures the text and dynamically rasterizes it in high definition using the sharp `plate_char` font raster.
- Full compatibility with custom roleplay and freeroam server registration plates.

---

## ⚙️ 5. JSON Configuration (`plate` / `license_plate`)

You can customize the material tint for license plates when headlights are turned on or off via your vehicle's `.jsonc` configuration file:

### 🔧 Parameters:
- **`color`**: RGBA color tint applied to the plate material when headlights are **ON** (default: `{ "red": 255, "green": 255, "blue": 255 }`).
- **`color_off`**: RGBA color tint applied to the plate material when headlights are **OFF** (default: `{ "red": 128, "green": 128, "blue": 128 }`).

### 🧪 Example Configuration:
```jsonc
{
  "plate": {
    "material": {
      // Crisp white illumination when headlights are active
      "color": { "red": 255, "green": 255, "blue": 255 },
      // Natural shadowed ambient tint during daylight / lights off
      "color_off": { "red": 128, "green": 128, "blue": 128 }
    }
  }
}
```

*(Both `"plate"` and `"license_plate"` block names are supported. RGB arrays like `[255, 255, 255]` are also accepted).*
