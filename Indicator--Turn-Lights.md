### Overview

The turn signal feature introduces dynamic activation of vehicle lights, indicating the direction of intended turns or lane changes. It ensures that both player and NPC vehicles convey their intentions visually, contributing to a safer and more authentic driving experience.

### Key Controls

- **Left Shift**: Turns off the turn signal lights.
- **Z**: Activates the left turn signal.
- **X**: Activates both turn signal lights simultaneously.
- **C**: Activates the right turn signal.

## Node(dummy) naming and material colors
- **indicator_lf / turnl_lf** :  Left Front Indicator. **RGB material color numbers** : red (183), green (255) and blue (0).
- **indicator_rf / turnl_rf** :  Right Front Indicator. **RGB material color numbers** : red (255), green (58) and blue (0).
- **indicator_lm / turnl_lm** :  Left Middle Indicator. **RGB material color numbers** : red (182), green (255) and blue (0).
- **indicator_rm / turnl_rm** :  Right Middle Indicator. **RGB material color numbers** : red (255), green (57) and blue (0).
- **indicator_lr / turnl_lr** :  Left Rear Indicator. **RGB material color numbers** : red (181), green (255) and blue (0).
- **indicator_rr / turnl_rr** :  Right Rear Indicator. **RGB material color numbers** : red (255), green (56) and blue (0).

### Extra light textures
- You can assign a different texture for indicator lights other than the vanilla `vehiclelights128` texture to your vehicle. It should be called `vehiclelights`. In order for it to light up, you should also have another texture called `vehiclelights_on` with the brighter image. This also applies to fog lights, brake lights, reverse lights, headlights and taillights.


## Configuration (Legacy)
This variant is only available for backwards compatibility with ImVehFt adapted vehicles. Prefer switching over to the recommended method. Support from this variant is limited & doesn't support ModelExtras specific features.

Add these to the end of the node name.

### Parameters support [`_prmRRGGBBXYZ`]<br/>
- RR  red color values in HEX
- GG  green color values in HEX
- BB  blue color values in HEX
- X  light type
- Y  corona size
- Z  shadow size

## Configuration (Recommended)
Add them as a child node to the root node.
Example:

![blender_khDhwcfrLf](https://github.com/user-attachments/assets/60be916a-65b4-4fa0-ba28-39c79f5e9fa0)

### Shadow Rotation [`rot:XXX`]<br/>
Rotates the shadow texture to specified rotation value.

 - **0   -> Forward** <br/>
 - **90  -> Right**<br/>
 - **180 -> Backward**<br/>
 - **270 -> Right**<br/><br/>
**Note: Anything between 0 & 360 is supported.**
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