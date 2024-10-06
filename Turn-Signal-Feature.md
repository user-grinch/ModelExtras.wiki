The turn signal feature enriches both player-controlled and non-player-controlled (NPC) vehicles within the game, facilitating more realistic road interactions and enhancing overall immersion. This feature enables the automatic activation of turn signal lights on NPC vehicles, synchronizing with their intended maneuvers, while also providing players with manual control over their own vehicle's turn signals.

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

### Flags ( Add only one to the end of the name )
- **_fb** : Enable only when the front bumper is OK (not damaged)
- **_rb** : Enable only when the rear bumper is OK (not damaged)
- **_wl** : Enable only when the left wing is OK (not damaged)
- **_wr** : Enable only when the right wing is OK (not damaged)

### Extra light textures
- You can assign a different texture for indicator lights other than the vanilla `vehiclelights128` texture to your vehicle. It should be called `vehiclelights`. In order for it to light up, you should also have another texture called `vehiclelights_on` with the brighter image. This also applies to fog lights, brake lights, reverse lights, headlights and taillights.

### Functionality

- **Automatic Activation for NPCs**: NPC vehicles utilize the turn signal feature, automatically illuminating the corresponding lights based on their intended maneuvers. This behavior enhances realism and facilitates smoother traffic interactions between players and NPCs.

- **Manual Control for Players**: Players retain manual control over their vehicle's turn signals, allowing them to customize their signaling actions. They can activate left, right, or hazard lights as needed, using the designated keys.

- **Enhanced Realism**: The turn signal feature ensures that both player and NPC vehicles behave realistically on the road, contributing to a more immersive gaming environment. Accurate signaling enhances predictability and reduces the likelihood of collisions or misunderstandings.

### Example Usage

1. **Turning Left**: Press the 'Z' key to activate the left turn signal on your vehicle. Simultaneously, nearby NPC vehicles also activate their left turn signals when making corresponding left turns, indicating their intentions to other road users.

2. **Changing Lanes**: Activate both turn signal lights by pressing 'X' when preparing to change lanes. This action signals to surrounding vehicles, including NPCs, that you're about to make a lateral movement, promoting smoother traffic flow.

3. **Turning Right**: Use the 'C' key to activate the right turn signal on your vehicle. Similarly, NPC vehicles approaching right turns will signal their intentions, allowing for better anticipation and coordination on the road.

### Compatibility

The turn signal feature seamlessly integrates with both player and NPC vehicles, ensuring consistent behavior across the game environment. By providing visual cues for vehicle maneuvers, this feature enhances realism and fosters more engaging gameplay interactions on the road.