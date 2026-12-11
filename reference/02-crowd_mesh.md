---
label: Vertex Animation Instanced Mesh
icon: people
order: -2
---

# Vertex Animation Instanced Mesh

A component that draws a whole crowd. Add characters with **Add Instance** and keep the **Instance ID** it returns: every other function uses it. New to it? Follow [Spawn a crowd with Blueprints](../get_started/04-spawn_crowd.md) first.

## Settings

| Setting | Default | What it does |
|---|---|---|
| **Animation Set** | None | The baked character to draw. To change it during the game, call **Initialize Playback**. |
| **Source Mesh** | None | Which of the Animation Set's meshes to draw. Empty uses the first one. |
| **Cast Shadow** | On | Whether the crowd casts shadows. |
| **Shadow Distance** | -1 | Characters closer than this cast shadows, characters farther away don't. -1 uses the project setting, 0 lets every character cast shadows. |

==- Advanced settings
| Setting | Default | What it does |
|---|---|---|
| **Send Section Notifies** | Off | Fire **On Notify** events for notifies in normal animations, not only in montages. |
| **Custom Data Offset** | -1 | How many custom numbers each character has. -1 uses the Animation Set's value. |
| **Backend Mode** | Automatic | **Force VAT** always uses animation textures instead of Unreal's Instanced Skinned Mesh. For testing. |
| **LOD Mode** | Auto | How far-away characters switch to simpler LODs. **Auto** is best in almost every case. |
| **Band Distances** | 1500, 4000 | LOD switch distances in centimeters, used by the **Distance Bands** LOD mode. |
| **Band Hysteresis** | 0.1 | A small margin around the switch distances, so characters right on the edge don't switch back and forth. |
| **Max Band Migrations Per Frame** | 256 | How many characters may switch LOD or shadow group in one frame. 0 means no limit. |
===

## Characters

| Function | What it does |
|---|---|
| **Add Instance** | Adds a character and returns its Instance ID. Tick **World Space** if the transform is a world position. |
| **Add Instances** | Adds several characters and returns their Instance IDs. |
| **Move Instance** | Moves one character. Tick **Teleport** only for jumps, so it doesn't leave motion blur. |
| **Move Instances** | Moves many characters in one call. The fastest way to move a crowd. |
| **Remove Instance** / **Remove Instances** | Removes characters. The other characters keep their IDs. |
| **Clear Instances** | Removes every character. |
| **Is Valid Instance** | Whether an Instance ID still exists. |
| **Get Instance Count** / **Get Instance Ids** | How many characters there are, and their IDs. |
| **Get Instance Transform** | Where a character is. |
| **Initialize Playback** | Switches to another Animation Set. Removes every character. |

## Animation

| Function | What it does |
|---|---|
| **Play Section** | Plays an animation, blending from the current one. Tick **Random Start** to start at a random moment. |
| **Play Section By Index** | The same, with the section's number instead of its name. |
| **Set Play Rate** | Changes the animation speed without restarting it. |
| **Set Section Position** | Freezes the character on a pose, at a time in seconds. |
| **Play Blend Space** | Plays a blend space at a position, like speed and direction. |
| **Get Instance Animation** | Which animation a character plays, and how far it is into it. |

## Montages

| Function | What it does |
|---|---|
| **Play Montage** | Plays a montage. When it ends, the character returns to its previous animation. A montage in a layer's slot plays on that layer only. |
| **Stop Montage** | Ends a character's montages early, with a blend. |
| **Montage Jump To Section** | Jumps to another section of the playing montage. |
| **Montage Set Next Section** | Chooses which montage section plays after another. |
| **Is Playing Montage** | Whether a character plays a montage, and which section. |
| **Stop All Montages** | Ends every montage in the crowd. |

## Layers

A layer plays its own animation on part of the body, like the upper body, while the rest keeps its animation. Add layers in the Bake Profile first. See [Play animations on part of the body](../guides/02-animations.md#play-animations-on-part-of-the-body).

| Function | What it does |
|---|---|
| **Play Layer Section** | Plays an animation on a layer, such as `UpperBody`, and fades the layer in. |
| **Stop Layer** | Fades a layer out, so the whole body plays the character's animation again. |
| **Can Play Layer** | Whether this crowd can play a layer. False with Bone VAT and Per-Vertex VAT. |
| **Get Layer Animation** | Which animation a layer plays, and how far it is into it. |

## Events

Add them in the component's **Details** panel under **Events**. Each one tells you the **Instance**, the **Montage** and the **Notify**.

| Event | When it fires |
|---|---|
| **On Notify** | An animation notify is reached. |
| **On Notify Begin** / **On Notify End** | A notify state starts or ends. |
| **On Montage Blending Out** | A montage starts blending out. |
| **On Montage Ended** | A montage has finished. |

## Look

| Function | What it does |
|---|---|
| **Set Instance Custom Data Value** | Sends a number to a character's material. See [Materials and colours](../guides/03-materials.md). |
| **Get Custom Data Offset** | How many custom numbers each character has. |
| **Set Cast Shadow** / **Set Shadow Distance** | Change the shadow settings during the game. |

## Up close

| Function | What it does |
|---|---|
| **Apply State To Skeletal Mesh** | Copies a character's animation onto a Skeletal Mesh component, to swap it for a full character. |
| **Copy State From Skeletal Mesh** | Copies a Skeletal Mesh component's animation onto a crowd character, to swap back. |

## Share a crowd between Blueprints

The **Vertex Animation Subsystem** keeps one shared crowd per Animation Set. Placed characters use it, and your Blueprints can too:

- **Get Or Create Instanced Mesh** returns the shared Vertex Animation Instanced Mesh for an Animation Set and creates it if needed.
- Its events, like **On Montage Notify**, fire for every crowd in the level.
