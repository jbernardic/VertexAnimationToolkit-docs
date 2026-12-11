---
label: Material functions
icon: paintbrush
order: -7
---

# Material functions

!!!
You only need this page if you build a crowd material completely by hand. Normally, baking sets up your materials for you.
!!!

The plugin's content folder has two material functions that animate a mesh in a material: **VATK_PlayBones** for **Bone VAT** bakes and **VATK_PlayInstanced** for **Per-Vertex VAT** bakes. Not sure which one your character uses? Check **Result** in its Bake Profile.

Your material must be a **Surface** material with **Used with Instanced Static Meshes** ticked.

The easiest start is a material the bake made: open one of the baked materials in your bake folder and see how the function is connected.

## VATK_PlayBones

| Input | Connect |
|---|---|
| **Section Table** | The bake's `T_..._Sections` texture. |
| **Bone Rotations** | The bake's `T_..._BoneRot` texture. |
| **Bone Duals** | The bake's `T_..._BoneDual` texture. |
| **Custom Data Offset** | The Bake Profile's **Custom Data Offset**. |
| **Skin UV Channel** | The UV channel the bake reserved, shown in the baked material. |
| **Crossfade** | On if the Bake Profile has **Crossfade** on. |
| **Use 2 Influences** / **Use 4 Influences** | Match the LOD's bone influences. |
| **Tangent Normal** | Optional: your normal map. |

## VATK_PlayInstanced

| Input | Connect |
|---|---|
| **Section Table** | The bake's `T_..._Sections` texture. |
| **Positions** | The bake's `T_..._Positions` texture. |
| **Normals** | The bake's `T_..._Normals` texture. |
| **Custom Data Offset** | The Bake Profile's **Custom Data Offset**. |
| **Skin UV Channel** | The UV channel the bake reserved, shown in the baked material. |
| **Crossfade** | On if the Bake Profile has **Crossfade** on. |
| **Tangent Normal** | Optional: your normal map. |

## Outputs

Both functions have the same outputs.

| Output | Connect to |
|---|---|
| **World Position Offset** | The material's **World Position Offset**. Add it to any offset you already have. |
| **Normal** | The material's **Normal**. |
| **World Normal** | Optional: the animated normal in world space, for your own effects. |

## UEFN material functions

When you tick **For UEFN** in a Bake Profile, the bake writes a self-contained, node-only function inside `<BakeFolder>/Materials/` (`VATK_PlayBones_UEFN` for Bone VAT or `VATK_PlayVertices_UEFN` for Per-Vertex VAT) instead of referencing the plugin's HLSL functions.

- **User parameters:** **Section** (`0`), **Play Rate** (`1`) and **Time Offset** (`0` seconds).
- **Textures & normal:** **Section Table**, **Bone Rotations** / **Bone Duals** (or **Positions** / **Normals**), and optional **Tangent Normal**.
- **Bake-wired constants:** **Section Count**, **Frame Rows**, **Bone Count** (Bone VAT), **Skin UV** / **Skin UV 2** (or **Lookup UV**), and **Use 2 Influences** / **Use 4 Influences** (Bone VAT).
- **Outputs:** the same **World Position Offset**, **Normal** and **World Normal** outputs as above.
