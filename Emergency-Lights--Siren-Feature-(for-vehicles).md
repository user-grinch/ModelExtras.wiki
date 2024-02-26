# Adapting Vehicles for Emergency Lights Feature

Introduction:
The Emergency Lights Feature allows vehicles in the game to have customizable emergency, hazard, and steady burn lights. This documentation will guide you through the process of adapting vehicles to utilize this feature effectively.

**JSON Manifest Structure:**

The JSON manifest serves as a configuration file for the Emergency Lights Feature. It defines the properties of each light, including size, color, state, and pattern. Here's how the JSON should be structured:

1. **Top-level Object:**
   - The JSON file begins with a top-level object containing keys for each type of light (e.g., "emergency", "hazard", "steady burn").
   - Each key corresponds to a specific type of light configuration.

2. **Light Configuration Objects:**
   - Under each light type key, there are nested objects with keys representing the material indices of the siren materials.
   - Each material index corresponds to a specific siren material used in the vehicle model.
   - Within each material index object, the properties of the light are defined.

3. **Light Properties:**
   - Each light configuration object contains the following properties:
     - **size:** Float value dictating the size of the corona.
     - **color:** Object with RGBA values defining the color of the light.
     - **state:** Integer indicating the starting state of the light (1 for on, 0 for off).
     - **pattern:** Array of integers representing milliseconds for the light pattern.

4. **Naming Convention:**
   - Name the dummy objects following the convention "sirenX", where X represents the material index to which the dummy is connected.
   - Duplicate dummy objects as needed for multiple lights associated with the same material index.


5. **Example:**
   ```json
   {
	"emergency": {
		"1": {
			"size": 0.2,
			"color": { "red": 255, "green": 255, "blue": 255, "alpha": 128 },
			"state": 1,
			"pattern": [ 333, 333 ]
		},

		"2": {
			"size": 0.2,
			"color": { "red": 255, "green": 255, "blue": 255, "alpha": 128 },
			"state": 0,
			"pattern": [ 333, 333 ]
		}
	},

	"steady burn": {
		"3": {
			"size": 0.2,
			"color": { "red": 255, "green": 0, "blue": 0, "alpha": 128 },
			"state": 1,
			"pattern": [ ]
		},

		"4": {
			"size": 0.2,
			"color": { "red": 0, "green": 98, "blue": 233, "alpha": 128 },
			"state": 1,
			"pattern": [ ]
		}
	}
By following these steps, you can structure the JSON manifest correctly and add dummies to vehicle models, enabling the proper integration of the Emergency Lights Feature into the game.