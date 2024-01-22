# Model Randomization with ModelExtras

## Overview

The ModelExtras feature allows you to introduce randomness to your model by selecting variants from specified nodes. To achieve this, add nodes named `x_randomizer`, `x_randomizer2`, `x_randomizer3`, and so on (as many as desired). Each `x_randomizer` node should have multiple variants as child nodes. ModelExtras will randomly pick one variant from each `x_randomizer` node during gameplay.

## Setup

1. **Randomizer Nodes:**
   - Add nodes named `x_randomizer`, `x_randomizer2`, `x_randomizer3`, and so forth to your model. These nodes will serve as the randomization points.

2. **Variants:**
   - Attach variants of your model as child nodes under each `x_randomizer` node. These variants will be randomly chosen by ModelExtras.

## Example

Suppose you have a vehicle model with different color schemes and wheel options:

- Add nodes named `x_randomizer` and `x_randomizer2` to your model.
- Under each `x_randomizer` node, add variants representing different color schemes and wheel options.

   ```plaintext
   ├── x_randomizer
   │   ├── Variant_1 (Color: Red, Wheels: Alloy)
   │   ├── Variant_2 (Color: Blue, Wheels: Steel)
   │   ├── Variant_3 (Color: Green, Wheels: Chrome)
   ├── x_randomizer2
   │   ├── Variant_A (Color: Black, Wheels: Alloy)
   │   ├── Variant_B (Color: White, Wheels: Steel)
   │   ├── Variant_C (Color: Silver, Wheels: Chrome)
   ```

ModelExtras will dynamically select one variant from each `x_randomizer` node during runtime, providing a randomized appearance for your model.

By following this setup, you introduce variability to your model, making it more dynamic and engaging for users.