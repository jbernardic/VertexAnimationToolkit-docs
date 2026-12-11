---
label: Vertex Animation Instance Component
icon: person
order: -3
---

# Vertex Animation Instance Component

A component for one character. Dragging an Animation Set into a level creates a **Vertex Animation Actor** with this component, and you can add it to your own Blueprints too. When the game starts, all characters with the same Animation Set are drawn together in one batch. New to it? Follow [Place characters in a level](../get_started/03-place_characters.md) first.

!!!
Every placed character is a full actor, which has a cost of its own. For thousands of characters, use the [Vertex Animation Instanced Mesh](02-crowd_mesh.md).
!!!

## Settings

Find them in the **Details** panel under **Vertex Animation**.

| Setting | Default | What it does |
|---|---|---|
| **Animation Set** | None | The baked character to show. |
| **Source Mesh** | None | Which of the Animation Set's meshes to show. Empty uses the first one. |
| **Section** | First animation | The animation to play. |
| **Play Rate** | 1 | How fast the animation plays. |
| **Random Start Time** | On | Starts at a random moment of the animation, so copies don't move in sync. |
| **Initial Custom Data** | Empty | Numbers sent to the material when the game starts. See [Materials and colours](../guides/03-materials.md). |

## Functions

| Function | What it does |
|---|---|
| **Play Animation** | Plays another animation, blending from the current one. |
| **Play Montage** | Plays a montage. When it ends, the character returns to its previous animation. |
| **Stop Montage** | Ends the montage early, with a blend. |
| **Play Layer Animation** | Plays an animation on a layer, such as the upper body, while the rest keeps its animation. See [Play animations on part of the body](../guides/02-animations.md#play-animations-on-part-of-the-body). |
| **Stop Layer** | Fades a layer out, so the whole body plays the character's animation again. |
| **Play Blend Space** | Plays a blend space at a position, like speed and direction. |
| **Set Play Rate** | Changes the animation speed without restarting it. |
| **Set Section Position** | Freezes the character on a pose, at a time in seconds. |
| **Set Custom Data** | Sends a number to the character's material. |
| **Get Instance Id** / **Get Instanced Pool** | The character's Instance ID and the shared Vertex Animation Instanced Mesh that draws it, once the game has started. |
