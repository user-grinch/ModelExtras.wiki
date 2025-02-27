# IVF Carcols File Format Documentation

## Overview
The IVF Carcols file (`.ivfc` extension) is used to define custom color variations for vehicle models in *Grand Theft Auto: San Andreas* when using *Improved Vehicle Features (IVF)*. This format allows defining a separate set of colors for a vehicle model, independent of `carcols.dat`.

## File Structure
An IVF Carcols file consists of several sections, each serving a specific purpose:

1. **Vehicle ID Declaration**
2. **Color Definitions**
3. **Car Variation Definitions**

### 1. Vehicle ID Declaration
The file starts with a `vehicle_id` entry specifying the ID of the vehicle model that these colors apply to.

```plaintext
vehicle_id 451
```

Here, `451` is the ID of the vehicle.

### 2. Color Definitions
This section defines the available colors for the vehicle using RGB (Red, Green, Blue) values.

- The section starts with `num_colors`, specifying the total number of colors defined.
- Each color is represented by three integer values corresponding to RGB values (0-255).
- Comments can be used to indicate the color index.

Example:
```plaintext
num_colors 7

# R G B
0 0 0              # Col Index 0 (Black)
227 242 223        # Col Index 1 (Light Gray)
219 38 38          # Col Index 2 (Red)
246 170 39         # Col Index 3 (Orange)
31 81 140          # Col Index 4 (Blue)
37 37 39           # Col Index 5 (Dark Gray)
145 115 71         # Col Index 6 (Brown)
```

### 3. Car Variation Definitions
This section defines specific color variations for the vehicle using indexes from the defined color list.

- The section starts with `num_variations`, specifying the total number of color combinations.
- Each variation consists of four color indexes:
  - **Primary Color**
  - **Secondary Color**
  - **Tertiary Color** (not always used, typically 0)
  - **Quaternary Color** (not always used, typically 0)

Example:
```plaintext
num_variations 8

# Primary Secondary Tertiary Quaternary
2 5 0 0
2 6 0 0
2 2 0 0
0 6 0 0
0 2 0 0
1 6 0 0
3 5 0 0
4 6 0 0
```

Each row represents a possible color variation for the vehicle. The numbers correspond to the color indices defined earlier.

## File Extension
The IVF Carcols file must have a `.ivfc` extension for it to be recognized by the game.

## Notes
- The format allows defining custom vehicle colors separate from `carcols.dat`.
- RGB values should be within the standard 0-255 range.
- Indices in `num_variations` must reference defined colors in `num_colors`.
- Comments (`#`) can be used to annotate the file but are ignored by the parser.

## Example Usage
To apply this `.ivfc` file, it must be placed in the appropriate `ModelExtras/colors/` directory where ModelExtras can read it, ensuring that the vehicle ID matches the intended model.
```# IVF Carcols example file
# This is a comment line

vehicle_id 451 


# Total number of colors defined.
num_colors 7

# R G B
0 0 0				# Col Index 0				
227 242 223			# Col Index 1
219 38 38			# Col Index 2
246 170 39			# Col Index 3
31 81 140			# Col Index 4
37 37 39			# Col Index 5		
145 115 71			# Col Index 6		


# Total number of car variations defined. 
num_variations 8

# Primary Secondary Teritary Quaternary (The color indexes)
2 5 0 0
2 6 0 0
2 2 0 0
0 6 0 0
0 2 0 0
1 6 0 0
3 5 0 0
4 6 0 0
```
