# This section is incomplete. Consider helping to update it.

# Introduction:
The Emergency Lights Feature allows vehicles in the game to have customizable emergency, hazard, and steady burn lights. This documentation will guide you through the process of adapting vehicles to utilize this feature effectively.

Every model with a siren must be configured with a JSON manifest, without a JSON manifest, ModelExtras won't see the model as being adapted. The setup of a siren manifest is straightforward, it's an object with the keys being the state which is toggled through R. The default state will always be the first key. There's no limit on how many states there can be.

Every key in a state must be a number formatted as a string, the number indicates which material index it controls. If you don't want materials to be lit up, you can set it to any number above 255, and the coronas will still light up. A siren configuration consists of 4 simple properties:

```json
"size": 0.2,
"color": { "red": 255, "green": 0, "blue": 0, "alpha": 128 },
"state": 1,
"pattern": [ 400, 100 ]
```

### Size
The size property is a float value, it dictates the size of the corona. For comparison, a headlight is ~0.3.

### Color
The color property is an object with 4 integer properties, RGBA, the value can be a decimal or hexadecimal, as long as the value is between 0 and 255.

### State
The state property is an integer read as a boolean (it will be changed to a boolean, but for now refer to 1 or 0); it dictates the starting state of the siren.

### Pattern
The pattern property is an array of integers that represent milliseconds, leaving the array empty ([ ]) makes it a steady burn; the milliseconds does not stack, unlike IVF. They execute after each other.

### Type
The type property inherited from ImVehFt, has 3 acceptable inputs: directional (IVF type 0), inversed-directional (IVF type 1), and non-directional (IVF type 2); you do not need to enter this property, as it will default to directional.
Use inversed-directional if you're modifying an ImVehFt configuration and it used to be IVF type 1; meaning inversed rotated (forwards becomes backward).

### Note
* If you have multiple sirens, make sure the total time specified in their patterns is the same. This ensures they synchronize and reset together after completing one cycle.
* When a pattern resets, the siren state also resets to its initial setting, regardless of where it was in the pattern. To prevent this, you can add a 0 millisecond stage at the end of the pattern.
* To clarify, if a state consists of a single interval in the pattern, it will continuously reset. Thus, each interval must be repeated at least twice. For instance, to toggle states every 500 milliseconds, the pattern would be [500, 500].


- Use `non-directional` if you want the corona to be seen from all angles.
- The mentioned material index is the material's red decimal index (1-255). The green & blue must be 255.
- In order for a material to be recognized as a siren material, the texture must also begin with siren; thus sirenlights128 would be an acceptable texture name for a texture of size 128x128.

With the siren materials and settings configured, all that's remaining is the coronas. They are dummy objects. They must begin with the name sirenX, X standing for the material index it's connected to. With that said, there can be an infinitive amount of duplicates; e.g. you can have siren1, siren2, siren3 all working perfectly fine, for as far as the game allows. Make Christmas trees, it's December!

5. **JSON Example:**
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
# Compatibility:
ModelExtras supports .eml files from vehicles adapted for ImVehFT. Place the vehicle's .eml file in the `ModelExtras\sirens` folder. The file will be converted to JSON automatically.
### Note
* Shadows cast on the ground will not work with .eml files. If you are adapting a vehicle, always use the JSON method explained above.