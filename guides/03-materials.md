---
label: Materials and colours
icon: paintbrush
order: -3
---

# Materials and colours

## Your materials just work

When you bake, the plugin makes copies of your character's materials and prepares them for crowds. Your original materials are never changed.

Changed a material? Click **Bake** in the Bake Profile and the copies are updated.

If a material can't be copied, the plugin uses a simple default material for it and tells you under **Status > Warnings** in the Bake Profile.

## Give each character its own look

You can send a few numbers to each character's material: a colour tint, a wetness amount, a dissolve effect. These numbers are called **custom data**.

### 1. Reserve the numbers

Open the Bake Profile. Under **Advanced**, set **Custom Data Offset** to how many numbers each character needs. For example 1 for a dissolve, or 3 for a colour.

### 2. Use them in your material

Open your character's original material and add a **PerInstanceCustomData** node for each number. Set its **Data Index** to 0 for the first number, 1 for the second, and so on. Use them however you like, for example to tint the base colour.

![Tinting the base colour with custom data](../images/guides/custom-data-material.png)

Then click **Bake** in the Bake Profile.

### 3. Set them during the game

- **Vertex Animation Instanced Mesh**: call **Set Instance Custom Data Value** with the Instance ID, the index and the value.
- **Vertex Animation Instance Component**: fill in **Initial Custom Data** in the Details panel, or call **Set Custom Data**.

![Setting a character's custom data](../images/guides/custom-data-blueprint.png)

Building a crowd material completely by hand? See [Material functions](../reference/07-material_functions.md).
