---
label: Shadows and performance
icon: zap
order: -4
---

# Shadows and performance

The plugin is fast out of the box. These tips help when you go to many thousands of characters or target slower hardware.

## Shadows

Shadows are one of the most expensive parts of a big crowd. By default, only characters within **50 meters** of the camera cast shadows. Farther away, you'll rarely notice the difference.

- **For the whole project:** **Edit > Project Settings > Plugins > Vertex Animation Toolkit > Shadow Distance**.
- **For one crowd:** set **Shadow Distance** on its Vertex Animation Instanced Mesh.
- **0** lets every character cast shadows, at any distance.
- Untick **Cast Shadow** to turn a crowd's shadows off completely.

![The plugin's Project Settings](../images/guides/shadow-distance-setting.png)

## Pick the right component

| Use | For |
|---|---|
| **Placed characters** | Up to a few hundred characters, mostly in one spot. |
| **Vertex Animation Instanced Mesh** | Thousands of characters that move around. |

## Use LODs

If your skeletal mesh has LODs, they're baked too, and characters far away automatically use the simpler ones. Characters with LODs are much cheaper in big crowds.

## Move everyone at once

Update a whole crowd with one **Move Instances** call per frame instead of one call per character.

## Lower the texture size for mobile

Some platforms limit how big textures may be. If yours does, lower **Max Texture Size** in **Project Settings > Plugins > Vertex Animation Toolkit** and bake again.

## Skip blending if you don't need it

In the Bake Profile, under **Advanced**, untick **Crossfade**. Characters become a little cheaper, but they switch animations instantly instead of blending.
