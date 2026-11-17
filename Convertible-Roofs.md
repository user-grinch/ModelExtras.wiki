# 🏎️ Convertible Roof Animation

**ConvertibleRoof** introduces support for animated convertible rooftops, allowing multiple roof panels and rear deck lids to rotate smoothly during open/close transitions.

---

## 🎮 Key Controls & Gameplay
- 🚗 **T** (`RoofToggleKey`): Manually toggle open/close roof animation for the player vehicle.
- 🌧️ **Automatic Weather Reaction:** In dry weather, convertibles randomly spawn with the roof either open or closed (50% chance). When it begins to rain (`RAINY` weather or wet roads), roofs automatically close to protect the interior.

---

## 🔧 Dummy Naming Convention  

To define convertible roof components in your vehicle model:

### Roof Panels
```plaintext
x_convertible_roof, x_convertible_roof2, x_convertible_roof3, ...
```

### Trunk / Boot Covers (Deck Lids)
Optional boot dummies that open to conceal or deploy the folding roof panels:
```plaintext
x_convertible_boot, x_convertible_boot2, ...
```

---

## 🔄 3-Phase Animation Sequence

When both boot and roof dummies are present, ModelExtras executes an intelligent sequential transition:

1. **Phase 1 (Opening Boots):** The rear boot / deck lid (`x_convertible_boot`) rotates open to clear clearance space.
2. **Phase 2 (Moving Roof):** Once the boot is fully opened, the roof panels (`x_convertible_roof`) smoothly fold back into the compartment (or deploy forward over the cabin).
3. **Phase 3 (Closing Boots):** Once the roof finishes moving, the boot lid rotates closed again.

---

## 🛠️ JSONC Configuration (`roofs`)

Customize each element's rotation angle and speed inside your vehicle's JSONC configuration file under the `"roofs"` block:

```jsonc
"roofs": {
  "x_convertible_boot": {
    "rotation": 60,
    "speed": 2.0
  },
  "x_convertible_roof": {
    "rotation": 60,
    "speed": 2.0
  },
  "x_convertible_roof2": {
    "rotation": -60,
    "speed": 2.0
  },
  "x_convertible_roof3": {
    "rotation": 175,
    "speed": 2.0
  }
}
```

### 🎨 Parameters Explained  
- **`rotation`**: Angle in degrees the dummy rotates along the **X-axis** (pitch) during the animation.
- **`speed`**: Rate of rotation speed multiplier (default: `1.5`, higher values = faster animation).
