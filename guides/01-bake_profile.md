---
label: Change animations and meshes
icon: package
order: -1
---

# Change animations and meshes

Everything about a baked character lives in its **Bake Profile**, the `VATP_` asset next to the Animation Set. Open it to add animations, add more characters or change settings, then click **Bake** again.

![The Bake Profile](../images/guides/bake-profile.png)

## The toolbar

| Button | What it does |
|---|---|
| **Bake** | Bakes everything again and updates the Animation Set. Characters already in your levels and Blueprints keep working. |
| **Validate** | Checks the last bake for problems. They're listed under **Status > Warnings**, often with a button that fixes them. |
| **Expand Composites** | Splits Animation Composites into their separate animations, so you can play each one on its own. |

## Animations

Add animations to the **Animations** list. You can add Animation Sequences, Composites and Montages. Each one has:

- **Name**: the section name you use in Blueprints, like `Walk`. Leave it empty to use the animation's name.
- **Loop**: keep it ticked for idles, walks and runs. Untick it for one-off animations like attacks and deaths, so they stop on their last frame.

## Blend spaces

Add blend spaces to **Blend Spaces** to blend between animations by speed or direction. Play them with **Play Blend Space**.

Also add the blend space's animations to **Animations**. On Unreal Engine 5.7 and older, the closest of them plays instead of a blend. When you bake a blend space with **Bake VAT**, they're added for you.

## Characters

The **Meshes** list holds the characters to bake. Add several skeletal meshes that share a skeleton, for example different zombies, and they all share the same animations.

Placed characters and crowds use the first mesh unless you pick another one in their **Source Mesh** setting.

### Attachments

Weapons, helmets, backpacks: under a mesh's **Attachments**, add a static mesh, choose the **Socket** or bone it's attached to and adjust the **Offset**. The attachment is baked into the character and costs nothing extra to draw.

## Start a new Bake Profile from scratch

Right-click in the Content Browser and choose **Animation > VAT Bake Profile**. Add your meshes and animations, then click **Bake**.

Give every profile its own folder: the bake saves its files next to it.

## Characters face the wrong way

Open **Advanced**, switch **Forward Axis** between **+Y** and **+X** and bake again.

All other settings are explained in the [Bake Profile reference](../reference/01-bake_profile.md).
