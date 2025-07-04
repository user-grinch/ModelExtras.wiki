## 🚦 Overview

To activate lights in-game using the Model Extras plugin, you need to assign a specific material with the correct color to the mesh of the vehicle model. The plugin recognizes the material's purpose (e.g. brake, turn, tail) based on its color and automatically adjusts its brightness to simulate the light being turned on.

Each light material has two states:

**Off** – the default texture is displayed.

**On** – the same texture is shown, but with increased brightness applied automatically.

💡Tip: You can also assign a custom emissive texture for the "on" state. This is explained in the section below.

To simulate the light glow, place a node/dummy on the area of the mesh where a corresponding light material is applied.
The name of the dummy determines the type of light. Based on this name, the plugin will know to enable a corona (glow effect) at that position.

The visual properties of each corona — such as its color, direction, size, and intensity — are defined in the vehicle’s .jsonc config file (e.g. burrito.jsonc).

## ✨ Variants

### 🔄 Indicator Lights
Indicator lights dynamically activate when turning or changing lanes, ensuring that vehicles visually communicate their intentions.

🟢 **Supports both player & NPC vehicles**

### 🌫️ Fog Lights
Fog lights improve visibility in foggy or low-light conditions by illuminating the road directly ahead. They can be manually toggled by the player.

### 🔙 Reverse Lights
Reverse lights activate when the vehicle is in reverse gear, illuminating the area behind the vehicle and signaling other drivers.

### 🛑 Brake Lights
Brake lights engage when the vehicle slows down or stops. This is recommended if the vehicle has a separate mesh for brake lights. If the vehicle uses the same mesh for both taillights and brakelights, this function will not be needed; the game will run as vanilla.

### 📛 North America - Dual Setup 
This is the modern rear lighting system commonly found on American vehicles from the 1990s to the present day. In this setup, the brake and turn signal functions share the same light unit, while the tail light is a completely separate element — often a thin strip or dedicated section of the rear light cluster (for those just use **🌙 light_night**). This system is ideal for modern vehicles intended for use under North American traffic laws.

<Br>**📃 How it works:**
- 🔴 Stop Function: The main rear light turns on at full brightness when the brake pedal is pressed. (material + corona)
- 🔴 Turn Function: The same light flashes when turn signals are active. If braking and turning at the same time, one side flashes while the other stays steady. (material + corona)
- 🔴 Stop + Turn (Combined): The turning side flashes (turn signal has priority), the opposite side stays on as a brake light.

<br>**💡Tip:** Stick to red materials and coronas for this setup — American cars don’t use amber indicators like most other countries do.

### 🌟 STT Lights – Old-School Single-Bulb Setup

Stop-Tail-Turn Lights are multifunctional rear lights that combine brake lights, tail lights, and turn signals into a single unit. This system was widely used in American vehicles from the 1950s to the 1980s, especially in classic sedans, muscle cars, and pickups — making it ideal for retro-inspired cars in GTA San Andreas. 

<br>**📃 How it works:**
- 🔴 **Stop Function**: The light activates at full brightness when the brake pedal is pressed. (material + corona).
- 🟡 **Tail Function**: The light stays on when the lights are turned on, providing rear visibility at night. (material + corona).
- 🔀 **Turn Function**: The same light flashes on and off when the turn signals are active. (material + corona, At night, this light is never dim while braking or turning, only corona blinks).

<br>**💡Tip:** Stick to red materials and coronas for this setup — American cars don’t use amber indicators like most other countries do.

### 🚥 Side Lights

Side lights work as side lights for vehicles bodies, often used on trucks and trailers. They turn on automatically at night, just like the "light_night" dummy, but they cast light shadows to the sides, respectively.

### 🧿​ Spot Lights

Spot lights are high-intensity directional lights mounted on a vehicle to provide illumination in a specific direction. They are typically used for off-road driving, law enforcement, emergency response, and utility work. Unlike standard headlights, which are designed to illuminate the road ahead, spotlights can be adjusted and aimed to focus on a particular area. 

### 🚨 Strobe Lights

Strobe lights are high-intensity flashing lights often used in emergency vehicles, law enforcement, or show vehicles. They create a distinctive flashing effect that grabs attention and enhances visibility in critical situations.

**📃 How it works:**
- ⚡ Strobes will automatically flash on and off at a rapid rate.
- 🔁 Each strobe is independent, allowing varied flashing patterns via configuration.
- 🎛️ Their flashing behavior can be adjusted via JSONC config

<br>**💡Tip:** Ideal for emergency vehicles like police cars, ambulances, fire trucks, or even futuristic custom vehicles.

### ☀️ Other Light Types

They turn on according to the times indicated by their respective dummies, working automatically.
- **🔸 light_day**: will remain on only during the day and will turn off at night.
- **🔹 light_night**: will remain on during the night and will be off during the day.
- **🔸 light_allday**: will always be on, regardless of the time.


## 🎮 Key Controls

### 🔄 Indicator Lights
- ⬅️ **Z**: Left turn signal
- ⏹ **Left Shift**: Turns off indicators
- 🔃 **X**: Activates hazard lights (both turn signals)
- ➡️ **C**: Right turn signal

### 🔧 Miscellaneous
- ☁️ **J**: Toggles fog lights
- 💡 **G**: Toggles long headlights
- 🌆 **B**: Toggles Spotlights
- ➶ **RMB**: Rotates Spotlights

## 🏷️ Node (dummy), Naming & Material Colors (RGB)

### 🚥 Turn Signals
- **🔸 indicator_lf / turnl_lf** → Left Front Indicator `Material Color: 183 255 0`
- **🔹 indicator_rf / turnl_rf** → Right Front Indicator `Material Color: 255 58 0`
- **🔸 indicator_lm / turnl_lm** → Left Middle Indicator `Material Color: 182 255 0`
- **🔹 indicator_rm / turnl_rm** → Right Middle Indicator `Material Color: 255 57 0`
- **🔸 indicator_lr / turnl_lr** → Left Rear Indicator `Material Color: 181 255 0`
- **🔹 indicator_rr / turnl_rr** → Right Rear Indicator `Material Color: 255 56 0`

### 🌫️ Fog Lights
- **⚪ foglight_l / fogl_l** → Left Fog Light `Material Color: 255 174 0`
- **⚪ foglight_r / fogl_r** → Right Fog Light `Material Color: 0 255 199`

### 🔙 Reverse Lights
- **⬅️ reversingl_l / revl_l** → Left Reverse Light `Material Color: 255 173 0`
- **➡️ reversingl_r / revl_r** → Right Reverse Light `Material Color: 0 255 198`

### 🛑 Brake Lights
- **🔴 breaklight_l / breakl_l** → Left Brake Light `Material Color: 184 255 0`
- **🔴 breaklight_r / breakl_r** → Right Brake Light `Material Color: 255 59 0`

### 🚥 Side Lights
- **⬅️ sidelight_l** → Left Side Light `Material Color: 255 200 1`
- **➡️ sidelight_r** → Right Side Light `Material Color: 255 200 2`

### 🌟 STT Lights
- **⬅️ sttlight_l** → Left STT Light `Material Color: 255 200 3`
- **➡️ sttlight_r** → Right STT Light `Material Color: 255 200 4`

### 📛 NA Brake Lights
- **🔴 nabrakelight_l** → Left Brake Light `Material Color: 255 200 5`
- **🔴 nabrakelight_r** → Right Brake Light `Material Color: 255 200 6`

### 🧿​ Spotlights
- **🔦 spotlight_light`X`** → `X` can be any number, allowing for more different spotlights. `Material Color: 255 200 7` 
- **⭯ spotlight_dummy** → Object that will be rotated from its pivot along with the spot lights.

### 🚨 Strobe Lights
- **⚡ strobe_light1** → `Material Color: 255 199 1`  
- **⚡ strobe_light2** → `Material Color: 255 199 2`  
- **⚡ strobe_light3** → `Material Color: 255 199 3`  
- **⚡ strobe_light255** → `Material Color: 255 199 255`

Each strobe dummy must be paired with a specific material color for the plugin to recognize and animate them correctly. You can create **up to 255 unique strobe light instances**, by naming each dummy as `strobe_light1`, `strobe_light2`, ..., up to `strobe_light255`.

📌 *You can add `strobedelay (in milliseconds)` in the JSONC  to specify the amount of delay time*

### ☀️ Other Light Types
- **🔆 light_day** → Day Light `Color: 0 18 255`
- **🌙 light_night** → Night Light `Color: 0 16 255`
- **⏳ light_allday** → All Day Light `Color: 17 18 255`

## 🎨 Custom ON Textures for Lights
You can assign a custom texture for any light, which is especially useful when simulating modern LED lighting. In real-world LEDs, the bulb itself is usually clear or white, while the emitted light can be any color.

**🔧 To achieve this effect in-game:** <br>
1. Assign the material with a regular "off" texture, just like you would normally. <br>
2. Then, add a custom "_on" texture to either the `vehiclename.txd`, vanilla `vehicle.txd` or vehfuncs `vehicle2.txd`.

**🧪 Example:** <br>
Let’s say you use this textures setup: <br>
* `led_indicator` → used as the OFF state (assigned to the model material too). <br>
* `led_indicator_on` → acts as the ON state (glowing version).

You can place the texutre `led_indicator_on` inside:<br>
* `banshee.txd` → per-vehicle custom glow. <br>
* `vehicle.txd` → shared glow for multiple vehicles. <br>
* `vehicle2.txd` → shared glow for multiple vehicles with vehfuncs feature. <br>
🔁 Notice: If both TXDs contain a texture with the same name, the version in `vehiclename.txd`(`banshee.txd` in example) will take priority.

**💡Pro Tip:** You can combine this method with the VehFunc feature, which allows you to have up to five different vehicle.txd files (vehicle2.txd to vehicle5.txd). However, Model Extras currently only recognizes the off texture from the vehicle2.txd to vehicle5.txd files supported by VehFunc.
This limitation may be addressed in a future update.

## ⚙️ Configuration `_prm` (Legacy)
**🚨 This method is for compatibility with older ImVehFt-adapted vehicles.**
Prefer switching to the recommended method for better features and stability.

**🔧 Parameters format:** `_prmRRGGBBXYZ`

📌 **Dummy name limit:** Keep it under **23 characters** to avoid crashes.

🔹 **RR**: Red color (HEX)  
🔹 **GG**: Green color (HEX)  
🔹 **BB**: Blue color (HEX)  
🔹 **X**: Light type (`0`: Directional, `1`: Inversed, `2`: Non-Directional)  
🔹 **Y**: Corona size (`0-9`)  
🔹 **Z**: Shadow size (`0-9`)  


## ⚙️ Configuration (Recommended)
Instead of renaming nodes in the model, use a **JSONC file** stored in `ModelExtras/data/` or anyware in the `modloader/`

### 📂 **File Location & Structure**

📌 **Path:** `ModelExtras/data/<FILENAME>.jsonc`
or
📌 **Path:** `modloader/AnyFolderInModloader/<FILENAME>.jsonc`

Both model & modelname are valid `FILENAME`. `602.jsonc` or `alpha.jsonc` both are valid (`602` is the model index for the vehicle 'alpha`). 
<br/>
**💡Tip: It is recommended to use model names instead of model IDs to avoid conflicts with other mods — especially when using added vehicles.**


```json
{
  "lights": {
    "YOUR_DUMMY_NAME": {
      "corona": {
          "color": { "red": 0, "green": 255, "blue": 0, "alpha": 200 },
          "size": 0.5,
          "type": "directional"
      },
      "parent": "boot",
      "shadow": { 
          "color": { "red": 0, "green": 255, "blue": 0, "alpha": 200 },
          "offsetx": 0.0,
          "offsety": 0.0,
          "angleoffset": 45,
          "width": 1.0,
          "length": 1.0, 
          "texture": "pointlight"
      }
      "strobedelay": 0,
    }
  }
}

```
📌 **`YOUR_DUMMY_NAME` must match the model node/dummy name** (e.g., `indicator_lr`, `fogl_l`, `revl_r`). 
- It must be the same name that exists in the model. If there is a `_prim` parameter in the dummy name, it should be ignored. Jsonc will override it.
- You do not need to assign all the parameters to the dummy, if the parameter is not defined, it will use the default configuration. Some dummies, like spotlight for example, will have only some of the functional parameters.

### 🎨 Color 
Defines corona & shadow colors. "R" is red, "G" is green, "B" is blue, "A" is alpha or intensity. (`0-255`).

### 🔆 Corona Size
Defines the size of the light corona. <br>
📌 **Examples:** `0.1, 0.2, 0.3, 0.5...`

🕒 Strobe Delay
Defines the delay time for strobe lights in milliseconds. 
📌 **Examples:** `100, 500, 1000...`

### 🔃​ Type
Sets the corona viewing direction. Supported types: 
- `directional`: Default view of the dummy corona.
- `Inversed`: Reverse corona display. Will light in the opposite direction to default.
- `non-directional`: The light is visible from every direction. Note: This may appear unrealistic on vehicles, as the glow can shine through geometry.

### 📍 Parent

Defines the car part to which a light is physically attached. If the parent part is damaged or detached, the corresponding light will automatically turn off.

#### 🧩 Supported Parent Parts

| `wing-left-front` | `wing-right-front` | `wing-left-rear`    | `wing-right-rear`  |
|-------------------|--------------------|---------------------|--------------------|
| `bumper-front`    | `bumper-rear`      | `boot`              | `boonet`           |
| `wind-screen`     | `door-left-front`  | `door-right-front`  | `door-left-rear`   |
| `door-right-rear` | `light-left-front` | `light-right-front` | `light-right-rear` |
| `light-left-rear` | `wheel-left-front` | `wheel-right-front` | `wheel-right-rear` |
| `wheel-left-rear` | `non-breakable`    |                     |                    |

#### 🔧 Default Parent Mapping

- Front Left Lights → `light-left-front`  
- Front Right Lights → `light-right-front`  
- Rear Lights → `boot`

### ⚫ Shadow 
Shadows for 'taillights2' & 'headlights2` are disabled by default. Putting a "shadow" section inside it's JSONC entry will force enable it.  

- `offsetx`: Specifies the horizontal distance (X-axis) of the shadow from the vehicle.
  - `0.0` -> default horizontal offset.
- `offsety`: Specifies the vertical distance (Y-axis) of the shadow from the vehicle.
  - `0.0` -> default vertical offset.

- `width` : Determines the width of the shadow. This works as a multiplier. <br/>
  - `0.0` -> make the shadow dissappear. <br/>
  - `1.0` -> use default size.
- `length` : Determines the length of the shadow. This works as a multiplier. <br/>
  - `0.0` -> make the shadow dissappear. <br/>
  - `1.0` -> use default size.

- `angleOffset`: This adds a rotation **offset** (not an absolute rotation) to the predefined light positions (angles) in ModelExtras.  
  Set it to `0` to see the default behavior.  
  - Use values from `0` to `-180` to rotate the light **clockwise**.  
  - Use values from `0` to `180` to rotate the light **counter-clockwise**.

Alternatively, you have rotate the dummy directly inside the model. In that case that will be used (absolute rotation). This is to preserve compatibility with ImVehFt. (NOT RECOMMENDED) 

- `Texture`: Changes texture for the shadow. Allowed names: tightfocused, foglight, headlight_long, headlight_short, indicator, narrow, pointlight, round, spotlight, tailling, taillight_bike (shadow textures from me_texdb.txd file)

