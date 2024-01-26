# This feature is discontinued & will removed from the plugin in a future release. Migrate to [Random Remap Blood Overlay](https://github.com/user-grinch/ModelExtras/wiki/Random-Remap-(for-Ped,-Weapon-&-Vehicle))

## Overview

This feature enables you to add some realism and immersion to your weapons by changing their texture based on the number of peds killed. For example, you can have a chainsaw model that gets bloodier as you kill more peds with it.

## Requirements

To use this feature, you need to have the following:

- A weapon model (.dff file) that you want to apply the texture change feature to.
- A default texture (.txd file) that will be applied to your weapon by default.
- One or more remap textures (.txd files) that will be applied to your weapon after killing a certain number of peds.
- A dummy object named `x_remap_TEXTURE_NAME` inside your weapon's .dff file, where `TEXTURE_NAME` is the name of the texture that you want to change.

## Steps

To use the texture change feature, follow these steps:

1. Apply the default texture to your weapon using any modeling software, such as 3ds Max, Blender, or ZModeler.
2. Add some remap textures to your weapon's .txd file using any texture editing software, such as TXD Workshop, Magic.TXD, or GIMP. The remap textures should have the same name as the default texture, but with suffixes _1, _2, _3, etc. The suffixes indicate the number of peds killed required to trigger the texture change. For example, if your default texture is named ChainSaw, your remap textures should be named ChainSaw_1, ChainSaw_2, ChainSaw_3, etc. The remap textures should have some blood overlay on them to show the weapon's usage.
3. Create a dummy object inside your weapon's .dff file using any modeling software. The dummy object should be named `x_remap_TEXTURE_NAME`, where `TEXTURE_NAME` is the name of the texture that you want to change. For example, if you want to change the ChainSaw texture, the dummy object should be named `x_remap_ChainSaw`.
4. Save your weapon's .dff and .txd files and place them in the appropriate folder in your game directory.
5. Enjoy the texture change feature when you use your weapon in the game.

## Example

Here is an example of how the texture change feature works:

- Suppose you have a chainsaw model with a default texture named ChainSaw, which is a plain red color.
- You add three remap textures to your weapon's .txd file, named ChainSaw_1, ChainSaw_2, and ChainSaw_3, which have some blood splatter on them, increasing in intensity with each suffix.
- You create a dummy object inside your weapon's .dff file, named `x_remap_ChainSaw`.
- You save your weapon's .dff and .txd files and place them in the appropriate folder in your game directory.
- When you use your chainsaw model in the game, it will have the default texture until you kill one ped with it. Then it will change to the ChainSaw_1 texture, which has some blood on it. After you kill two more peds with it, it will change to the ChainSaw_2 texture, which has more blood on it. After you kill three more peds with it, it will change to the ChainSaw_3 texture, which has the most blood on it. The texture will not change further after that. Each time you use the chainsaw, it will start with the default texture and change according to the number of peds killed.