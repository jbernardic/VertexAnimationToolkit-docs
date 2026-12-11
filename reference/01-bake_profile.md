---
label: Bake Profile
icon: package
order: -1
---

# Bake Profile

The **Bake Profile** (`VATP_`) is the recipe for a baked character: which meshes and animations to bake, and how. Click **Bake** in its toolbar after every change. New to it? Read [Change animations and meshes](../guides/01-bake_profile.md) first.

## Meshes

| Setting | What it does |
|---|---|
| **Mesh** | A skeletal mesh to bake. All meshes in one profile must share a skeleton. |
| **Attachments** | Static meshes carried by the character, like weapons or helmets. Pick the **Socket** or bone they're attached to and an **Offset**. |
| **Result** | Read-only. How this mesh is drawn after the last bake, and why. See [How it works](06-how_it_works.md). |

## Animations

| Setting | What it does |
|---|---|
| **Animation** | An Animation Sequence, Composite or Montage to bake. |
| **Name** | The section name you use in Blueprints. Empty uses the animation's name. |
| **Loop** | Ticked: the animation repeats. Unticked: it stops on its last frame. |

## Blend Spaces

| Setting | What it does |
|---|---|
| **Blend Space** | A blend space to bake. Also add its animations under **Animations**. |
| **Name** | The name you use with **Play Blend Space**. Empty uses the blend space's name. |

## Layers

Up to three body parts that play their own animation over the rest of the body, like an upper body punching while the legs walk. Instanced Skinned Mesh only. See [Play animations on part of the body](../guides/02-animations.md#play-animations-on-part-of-the-body).

| Setting | What it does |
|---|---|
| **Slot** | The layer's name, for example `UpperBody`. Montages in this slot play on the layer. |
| **Bone** | Where the layer starts, for example `spine_01`. That bone and every bone below it play the layer's animation. The bake saves a blend mask named `VAT_` plus the slot to your skeleton. |
| **Blend Mask** | Optional. A blend mask of your own to use instead of **Bone**, for example one that fades in over the spine. Make it in the Skeleton editor with **Create New Blend Mask**. |
| **Mesh Space Rotation** | Off by default. On: the layer keeps the direction its animation faces, whatever the hips do. Off: the layer turns with the hips. |

## Status

| Setting | What it does |
|---|---|
| **Animation Set** | The Animation Set the last bake made. |
| **UEFN Sections** | Shown when **For UEFN** is ticked. Lists each animation's index number for UEFN's **Section** parameter. |
| **Status** | What happened in the last bake or check. |
| **Warnings** | Problems found by the last bake or by **Validate**. |

## Advanced

You rarely need to change these.

| Setting | Default | What it does |
|---|---|---|
| **For UEFN** | Off | Bakes Bone VAT or Per-Vertex VAT using only plain material nodes UEFN allows, textures capped at 4096, Verse-safe slot names (`Slot0`, `Slot1`…) and private texture arrays. See [UEFN guide](../guides/06-uefn.md). |
| **Forward Axis** | +Y | The direction your character faces. Unreal Mannequin-style characters face +Y. Change it if baked characters walk sideways. |
| **Crossfade** | On | Blend smoothly from one animation to the next. Off makes characters slightly cheaper. |
| **Default Blend Time** | 0.2 s | How long a blend takes when you don't choose one. |
| **Remove Root Motion** | On | Keeps animations in place, so you move the characters yourself. Also measures how fast each animation moves, for **Get Play Rate For Speed**. |
| **Custom Data Offset** | 0 | How many custom numbers each character can send to its material. See [Materials and colours](../guides/03-materials.md). |
| **Frame Rate** | 30 | How many frames per second are recorded. Higher is smoother but bigger. |
| **Shadow Distance Override** | -1 | Shadow distance for this character only. -1 uses the project setting, 0 lets every character cast shadows. |
| **Max Texture Size** | 0 | Largest texture the bake may create. 0 uses the project setting. |
| **LOD Influences** | 4, 2, 1 | How many bones may move each vertex, per LOD. Fewer is faster. The default keeps full quality up close and saves work far away. |
| **Disable Far LOD Crossfade** | Off | The farthest LOD switches animations without blending, to save a little more. |
| **Technique** | Automatic | How characters are drawn. Leave it on **Automatic**. The other choices are for testing. |
