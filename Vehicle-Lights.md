## Overview

Indicator lights introduces dynamic activation of vehicle lights, indicating the direction of intended turns or lane changes. It ensures that both player and NPC vehicles convey their intentions visually, contributing to a safer and more authentic driving experience.

## Variants
### Indicator Lights
Indicator lights introduces dynamic activation of vehicle lights, indicating the direction of intended turns or lane changes. It ensures that both player and NPC vehicles convey their intentions visually, contributing to a safer and more authentic driving experience.

**Note: Both player & NPC vehicles are supported**

### Fog Lights
Fog lights are used to illuminate the road directly in front of the vehicle, improving visibility in foggy or low-visibility conditions. They can be toggled on or off manually by the player.

### Reverse Lights
Reverse lights activate when the vehicle is put into reverse gear, providing illumination behind the vehicle and signaling to other road users that the vehicle is moving backward. This feature is essential for safe reversing and parking.

### Brake Lights
Brake lights illuminate when the vehicle’s brake pedal is pressed, alerting drivers behind to the vehicle's deceleration or stop. This feature helps maintain safe distances and avoid rear-end collisions.

## Key Controls

### Indicator Lights
- **Left Shift**: Turns off the turn signal lights.
- **Z**: Activates the left turn signal.
- **X**: Activates both turn signal lights simultaneously.
- **C**: Activates the right turn signal.
<br/><br/>
### Misc
- **J**: Toggles fog lights
- **G**: Toggles long headlights 

## Node(dummy) naming and material colors (RGB)
- **indicator_lf / turnl_lf** :  Left Front Indicator. `Color: 183 255 0` 
- **indicator_rf / turnl_rf** :  Right Front Indicator. `Color: 255 58 0`
- **indicator_lm / turnl_lm** :  Left Middle Indicator. `Color: 182 255 0`
- **indicator_rm / turnl_rm** :  Right Middle Indicator. `Color: 255 57 0`
- **indicator_lr / turnl_lr** :  Left Rear Indicator. `Color: 181 255 0`
- **indicator_rr / turnl_rr** :  Right Rear Indicator. `Color: 255 56 0`
<br/><br/>
- **foglight_l / fogl_l**: Left Fog Light. `Color: 255 174 0` 
- **foglight_r / fogl_r**: Right Fog Light. `Color: 0 255 199`
<br/><br/>
- **reversingl_l / revl_l**: Left Reverse Light. `Color: 255 173 0` 
- **reversingl_r / revl_r**: Right Reverse Light. `Color: 0 255 198` 
<br/><br/>
- **breaklight_l / breakl_l**: Left Brake Light. `Color: 184 255 0` 
- **breaklight_r / breakl_r**: Right Brake Light. `Color: 255 59 0`
<br/><br/>
- **light_day**: Day Light. `Color: 0 18 255`
- **night_day**: Night Light. `Color: 0 16 255`
- **allday_day**: All Day Light. `Color: 17 18 255`

### Extra light textures
- You can assign a different texture for indicator lights other than the vanilla `vehiclelights128` texture to your vehicle. It should be called `vehiclelights`. In order for it to light up, you should also have another texture called `vehiclelights_on` with the brighter image. This also applies to fog lights, brake lights, reverse lights, headlights and taillights.


## Configuration (Legacy)
This variant is only available for backwards compatibility with ImVehFt adapted vehicles. Prefer switching over to the recommended method. Support from this variant is limited & doesn't support ModelExtras specific features.

Add these to the end of the node name.

### Parameters support: `_prmRRGGBBXYZ`<br/>
If for some reason you still want to use this feature, change the dummy name to its shorter version to make sure it doesn't exceed 23 characters. The game will crash if you have any dummy or node with name more than that.

-  RR:  red color values in `HEX`
-  GG:  green color values in `HEX`
-  BB:  blue color values in `HEX`
- X:  light type number. Existing types: light_type_directional=`0`, light_type_directional_inversed =`1`, light_type_non_directional =`2`
- Y:  corona size. Integer from `0` to `9`
- Z:  shadow size Integer from `0` to `9`

## Configuration (Recommended)
Instead of renaming nodes in the model, you can specify config values in a **JSON file** stored inside `ModelExtras/data/`.  

#### 📂 **File Location & Structure**  

📌 **Path:** `ModelExtras/data/<model_id>.json`  

📌 **Example File:** `ModelExtras/data/522.json` *(for model ID 522)*  

```json
{
    "YOUR_DUMMY_NAME": {
            "Color": {
                "R": 0,
                "G": 255,
                "B": 0
            },
            "CoronaSize": 0.5,
            "Parent": "rear-bumper",
            "Shadow": {
                "Offset": 10,
                "Rotation": 45
            }
        },
}
```
Here `YOUR_DUMMY_NAME` must be same as the model node/ dummy name (indicator_lr/ indicator_lf/ fogl_l/ revl_r etc).

### Color <br/>
Corona & shadow color `0-255`.

### Shadow Offset<br/>
Distance of shadow from the vehicle

### Shadow Rotation<br/>
Rotation offset for the light corona shadows

Each node has its own default rotation already set. Provide the offset amount (-45/+45) here.

**Note: Anything between -360 to 360 is supported.**
<br/><br/>

### Shadow Offset [`offset:XXX`]<br/>
Offset of the shadow from car center.

**10, 20, 30, 50, 100...**
<br/><br/>

### Parent<br/>
This specifies which car part that light is attached to. It'll switch the light functionality off when that part is damaged/ detached.
Available values,
* `front-left-wing`
* `front-right-wing`
* `rear-left-wing`
* `rear-right-wing`
* `wind-screen`
* `front-bumper`
* `rear-bumper`
<br/><br/>

### Corona Size <br/>
Size of the light corona
**0.1, 0.2, 0.3, 0.5...**<br/><br/> 