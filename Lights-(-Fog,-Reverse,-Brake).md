### Fog Lights, Reverse Lights, & Brake Lights

The addition of fog lights, reverse lights, and brake lights significantly enhances the realism and functionality of vehicular interactions within the game. These features provide crucial visual cues that improve safety and immersion.

### Fog Lights
Fog lights are used to illuminate the road directly in front of the vehicle, improving visibility in foggy or low-visibility conditions. They can be toggled on or off manually by the player.

**Key Control:**
- **J**: Turns the fog lights on or off.

**Node(dummy) naming and material colors:**
- **foglight_l / fogl_l**: Left Fog Light. **RGB material color numbers** : red (255), green (174) and blue (0).
- **foglight_r / fogl_r**: Right Fog Light. **RGB material color numbers** : red (0), green (255) and blue (199).

### Reverse Lights
Reverse lights activate when the vehicle is put into reverse gear, providing illumination behind the vehicle and signaling to other road users that the vehicle is moving backward. This feature is essential for safe reversing and parking.

**Node(dummy) naming and material colors:**
- **reversingl_l / revl_l**: Left Reverse Light. **RGB material color numbers** : red (255), green (173) and blue (0).
- **reversingl_r / revl_r**: Right Reverse Light. **RGB material color numbers** : red (0), green (255) and blue (198).

### Brake Lights
Brake lights illuminate when the vehicle’s brake pedal is pressed, alerting drivers behind to the vehicle's deceleration or stop. This feature helps maintain safe distances and avoid rear-end collisions.

**Node(dummy) naming and material colors:**
- **breaklight_l / breakl_l**: Left Brake Light. **RGB material color numbers** : red (184), green (255) and blue (0).
- **breaklight_r / breakl_r**: Right Brake Light. **RGB material color numbers** : red (255), green (59) and blue (0).

### Extra light textures
- You can assign a different texture for fog lights, brake lights and reverse lights other than the vanilla `vehiclelights128` texture to your vehicle. It should be called `vehiclelights`. In order for it to light up, you should also have another texture called `vehiclelights_on` with the brighter image. This also applies to indicator lights, headlights and taillights.

### Functionality

- **Fog Lights**: Can be turned on or off manually using the 'J' key. They are especially useful in conditions like fog, rain, or snow to improve road visibility.

- **Reverse Lights**: Automatically engage when the vehicle is shifted into reverse gear. They provide essential illumination behind the vehicle and signal to others that the vehicle is reversing.

- **Brake Lights**: Illuminate when the brake pedal is pressed, providing a clear signal to vehicles behind that the driver is slowing down or stopping. This feature is crucial for preventing rear-end collisions and ensuring smooth traffic flow.

### Example Usage

- **Fog Lights**: Press the 'J' key to activate fog lights in low-visibility conditions, enhancing your ability to see the road.

- **Reverse Lights**: When shifting into reverse, the reverse lights automatically turn on, alerting other drivers and illuminating the area behind the vehicle.

- **Brake Lights**: Press the brake pedal to activate the brake lights, signaling to vehicles behind that you are slowing down or coming to a stop.

### Flags ( Add only one to the end of the name )
- **_fb** : Enable only when the front bumper is OK (not damaged)
- **_rb** : Enable only when the rear bumper is OK (not damaged)
- **_wl** : Enable only when the left wing is OK (not damaged)
- **_wr** : Enable only when the right wing is OK (not damaged)

(Applies to all of the light variants in this page)

### Compatibility

These lighting features integrate seamlessly with both player and NPC vehicles, ensuring consistent and realistic behavior across the game. By providing important visual signals, fog lights, reverse lights, and brake lights contribute to a more immersive and safer driving experience.