---
label: UEFN guide
icon: globe
order: -6
---

# UEFN guide

You can bake a character in Unreal Engine and bring it into **Unreal Editor for Fortnite (UEFN)**. Once migrated, you place the static mesh in your island and pick animations on a Material Instance or from Verse.

!!!
**How UEFN differs from Unreal Engine:** UEFN does not load plugins, so it has no crowd components, crossfades, montages, blend spaces or custom data per character. Each character plays one animation at a time at no CPU cost.
!!!

## 1. Bake for UEFN

Open your character's **Bake Profile** (`VATP_`) in Unreal Engine.

1. Expand **Advanced** and tick **For UEFN**.
2. Click **Bake** in the toolbar.

Under **Output**, **UEFN Sections** lists each animation with its number (counting from `0`). You'll use these numbers to choose animations in UEFN.

![Bake Profile with For UEFN ticked](../images/guides/uefn-bake-profile.png)

Check **Status > Warnings**. UEFN does not allow **Custom** nodes in materials: if one of your source materials uses a Custom node, the bake tells you and swaps that slot to a plain VAT material that keeps your character's base colour texture.

## 2. Migrate into your island

1. In the **Content Browser**, right-click the baked subfolder (`BoneVAT`, or `PerVertex`) — or the character's static mesh `SM_..._VAT` — and choose **Asset Actions > Migrate**.
2. Pick your UEFN project's `Content` folder.

![Migrating the bake folder into UEFN](../images/guides/uefn-migrate.png)

Everything the mesh needs — materials, node-only material functions and textures — is kept inside the bake and comes along in one Migrate.

!!!warning Don't click Conform Texture
If UEFN asks to conform a VAT texture, **skip it**. **Conform Texture** adds mipmaps or a LOD bias, which mixes frames together and breaks animation playback.
!!!

If your character has more than 30,000 vertices in LOD 0, UEFN shows a vertex-count warning during validation; you can simplify the skeletal mesh before baking or ignore the guideline if your island budget allows it.

## 3. Place your character

Open your island in UEFN and drag `SM_<Name>_VAT` into the level, or attach it to a Scene Graph entity using its generated mesh component class.

## 4. Pick an animation

To play an animation other than section `0`:

1. Create a **Material Instance** from one of the baked slot materials (`MI_<Name>_VAT_...`) and assign it to the mesh's material slots (including `_T1` / `_T2` slots if your mesh has multiple LOD tiers).
2. Set the parameters under **Vertex Animation**:

| Parameter | Default | What it does |
|---|---|---|
| **Section** | `0` | Which animation plays, using the number shown in **UEFN Sections**. |
| **PlayRate** | `1` | How fast the animation plays. Set to `0` to freeze a pose at **TimeOffset**. |
| **TimeOffset** | `0` | Seconds added to the clock, so placed characters don't move in sync. |

![Material Instance parameters in UEFN](../images/guides/uefn-material-instance.png)

## 5. Change animations from Verse

UEFN generates a Verse class for your baked material and mesh component. Material slots are named `Slot0`, `Slot1`, `Slot0_T1`, `Slot1_T1`… and the material exposes `Section`, `PlayRate` and `TimeOffset` as editable floats.

```verse
using { /Verse.org/Simulation }
using { /Verse.org/SceneGraph }

# Create an instance of your baked material class and set its animation
Mat := MyBake.Materials.M_VATK_Plain_VAT{
    Section := 1.0
    PlayRate := 1.0
    TimeOffset := 0.0
}

# Assign it to the character's mesh component slots
MeshComp.Slot0 = Mat
MeshComp.Slot1 = Mat
```

![Baked characters animating inside a UEFN island](../images/guides/uefn-in-island.png)
