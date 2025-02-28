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
Add them as a child node to the root node.
Example:

![blender_khDhwcfrLf](https://github.com/user-attachments/assets/60be916a-65b4-4fa0-ba28-39c79f5e9fa0)

### Shadow Rotation [`rot:XXX`]<br/>
Rotates the shadow texture to specified rotation value.

Each node has its own default rotation already set. Provide the offset amount (-45/+45) here.

**Note: Anything between -360 to 360 is supported.**
<br/><br/>

### Shadow Offset [`offset:XXX`]<br/>
Offset of the shadow from car center.

**10, 20, 30, 50, 100...**
<br/><br/>

### Detach Part [`part:XX`]<br/>
This specifies which car part that light is attached to. It'll switch the light functionality off when that part is damaged/ detached.
<br/>
- `fb` : Enable only when the front bumper is OK (not damaged)
- `rb` : Enable only when the rear bumper is OK (not damaged)
- `wl` : Enable only when the left wing is OK (not damaged)
- `wr` : Enable only when the right wing is OK (not damaged)
<br/><br/>
### Light Type - Unused [`light_type:X`]<br/>
Specifies which shadow texture should be used.
- `0`: LIGHT_TYPE_DIRECTIONAL
- `1`: LIGHT_TYPE_DIRECTIONAL_INVERSED
- `2`: LIGHT_TYPE_NON_DIRECTIONAL
<br/><br/>
### Corona Size - Unused [`corona_sz:X`]<br/>
**10, 20, 30, 50, 100...**<br/><br/>
### Shadow Size - Unused [`shdw_sz:X`]<br/>
**10, 20, 30, 50, 100...**<br/><br/>