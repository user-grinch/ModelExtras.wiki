# Brakes Feature

## Overview

This feature enables you to add realistic and functional brakes to your bike models. You can control the front and rear brakes separately using the hand brake key and the brake pedal key. The brakes will rotate according to the key pressed and the rotation value specified in the node name.

## Requirements

To use this feature, you need to have the following:

- A bike model (.dff file) that you want to apply the brakes feature to.
- A texture (.txd file) that contains the brake components, such as the calipers, discs, and pads.
- Two dummy objects named `x_fbrake_<your_rotation_value>` and `x_rbrake_<your_rotation_value>` inside your bike's .dff file, where `<your_rotation_value>` is the angle in degrees that you want the brake to rotate.

## Steps

To use the brakes feature, follow these steps:

1. Apply the texture to your bike model using any modeling software, such as 3ds Max, Blender, or ZModeler. The texture should have the brake components mapped to the appropriate parts of the bike, such as the wheels, forks, and frames.
2. Create two dummy objects inside your bike's .dff file using any modeling software. The dummy objects should be named `x_fbrake_<your_rotation_value>` and `x_rbrake_<your_rotation_value>`, where `<your_rotation_value>` is the angle in degrees that you want the brake to rotate. For example, if you want the front brake to rotate 90 degrees when pressed, the dummy object should be named `x_fbrake_90`.
3. Attach the brake components to the corresponding dummy objects. For example, attach the front caliper, disc, and pad to the `x_fbrake_<your_rotation_value>` dummy object, and the rear caliper, disc, and pad to the `x_rbrake_<your_rotation_value>` dummy object.
4. Save your bike's .dff and .txd files and place them in the appropriate folder in your game directory.
5. Enjoy the brakes feature when you ride your bike in the game.

## Example

Here is an example of how the brakes feature works:

- Suppose you have a bike model with a texture named Bike, which contains the brake components.
- You create two dummy objects inside your bike's .dff file, named `x_fbrake_90` and `x_rbrake_45`.
- You attach the front brake components to the `x_fbrake_90` dummy object, and the rear brake components to the `x_rbrake_45` dummy object.
- You save your bike's .dff and .txd files and place them in the appropriate folder in your game directory.
- When you ride your bike model in the game, it will have functional brakes that you can control with the hand brake key and the brake pedal key. The front brake will rotate 90 degrees when you press the hand brake key, and the rear brake will rotate 45 degrees when you press the brake pedal key. The brakes will return to their original position when you release the keys.

Source: Conversation with Bing, 1/23/2024
(1) Forge Documentation. https://docs.minecraftforge.net/en/latest/.
(2) Updating Mods using Vortex - Nexus Mods Wiki. https://wiki.nexusmods.com/index.php/Updating_Mods_using_Vortex.
(3) Update Documents — MongoDB Manual. https://www.mongodb.com/docs/manual/tutorial/update-documents/.
(4) update — MongoDB Manual. https://www.mongodb.com/docs/manual/reference/command/update/.