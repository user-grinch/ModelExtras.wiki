# Carcols
This feature allows you have provide particular color combinations for your vehicle outside carcols.dat.

# 🧾 Configuration 

A JSONC file contains the following fields:

- `"carcols"` – The main object.
  - `"colors"` – A list of RGB color values.
  - `"variations"` – A list of color combinations using indices from the color list.

## 📄 JSONC Example

```jsonc
{
  "carcols": {
    "colors": [
      { "red": 255, "green": 0, "blue": 0 },     // Index 0
      { "red": 255, "green": 0, "blue": 0 },     // Index 1
      { "red": 255, "green": 0, "blue": 0 },     // Index 2
      { "red": 0, "green": 255, "blue": 0 },     // Index 3
      { "red": 0, "green": 255, "blue": 0 },     // Index 4
      { "red": 0, "green": 255, "blue": 0 },     // Index 5
      { "red": 0, "green": 0, "blue": 255 },     // Index 6
      { "red": 0, "green": 0, "blue": 255 }      // Index 7
    ],
    "variations": [
      { "primary": 0, "secondary": 0, "tertiary": 0, "quaternary": 0 },
      { "primary": 1, "secondary": 0, "tertiary": 0, "quaternary": 0 },
      { "primary": 2, "secondary": 0, "tertiary": 0, "quaternary": 0 },
      { "primary": 3, "secondary": 0, "tertiary": 0, "quaternary": 0 },
      { "primary": 4, "secondary": 0, "tertiary": 0, "quaternary": 0 },
      { "primary": 5, "secondary": 0, "tertiary": 0, "quaternary": 0 },
      { "primary": 6, "secondary": 0, "tertiary": 0, "quaternary": 0 },
      { "primary": 7, "secondary": 0, "tertiary": 0, "quaternary": 0 }
    ]
  }
}
```