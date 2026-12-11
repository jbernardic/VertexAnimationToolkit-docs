---
label: Control animations
icon: play
order: -2
---

# Control animations

Both components play animations the same way. On a **Vertex Animation Instanced Mesh**, every function also takes the **Instance ID** of the character it's for. On a **Vertex Animation Instance Component**, it always means that one character.

| You want to... | Vertex Animation Instanced Mesh | Vertex Animation Instance Component |
|---|---|---|
| Play an animation | **Play Section** | **Play Animation** |
| Play a montage | **Play Montage** | **Play Montage** |
| Play an animation on part of the body | **Play Layer Section** | **Play Layer Animation** |
| Play a blend space | **Play Blend Space** | **Play Blend Space** |
| Change the speed | **Set Play Rate** | **Set Play Rate** |
| Freeze on a pose | **Set Section Position** | **Set Section Position** |

## Switch animations smoothly

When you play a new animation, the character blends into it from the one it was playing. **Blend Time** sets how long that takes in seconds. It's one of the extra pins you see when you expand the node.

- Leave it at **-1** to use the default of 0.2 seconds.
- Set it to **0** to switch instantly.

## Match the walk to the movement speed

Feet slide when a character moves faster or slower than its walk animation. The Animation Set knows how fast each animation moves, so it can tell you the right speed:

1. Call **Get Play Rate For Speed** on your Animation Set, with the section name and the character's speed.
2. Pass the result to **Set Play Rate**.

![Matching the play rate to the movement speed](../images/guides/match-speed-graph.png)

## Play montages

Bake an Animation Montage like any other animation. Then call **Play Montage** with its name. It plays its sections in order and, when it ends, blends back to the animation the character was playing before.

Call **Stop Montage** to end it early.

## Play animations on part of the body

A character can walk and punch at the same time: the legs keep walking while the upper body punches. The upper body is a **layer**, which plays its own animation over the rest of the body.

Add the layer to your Bake Profile once:

1. Open the Bake Profile. Under **Animations**, click **+** next to **Layers**.
2. Set **Slot** to the slot your upper body montages use, for example `UpperBody`.
3. Set **Bone** to the bone where the layer starts, for example `spine_01`. That bone and every bone below it belong to the layer.
4. Click **Bake**.

The bake adds a blend mask named `VAT_UpperBody` to your skeleton and saves the skeleton.

Then play animations on it:

- **Montages** in the layer's slot play on the layer by themselves. Call **Play Montage** as usual: the upper body plays the montage, the legs keep their animation, and when the montage ends the layer fades out.
- Any other animation plays on the layer with **Play Layer Section**: give it the layer's name, such as `UpperBody`, and the section. Call **Stop Layer** to fade the layer out. An animation that doesn't loop holds its last pose until you do.

!!!
Layers need **Instanced Skinned Mesh**, which Unreal Engine 5.8 and newer use. With **Bone VAT** or **Per-Vertex VAT**, montages in the layer's slot play on the whole body and **Play Layer Section** does nothing. **Can Play Layer** tells you which one you get.
!!!

## Play blend spaces

Call **Play Blend Space** with the blend space's name and a position, such as speed and direction. Call it again whenever the values change.

## React to animation events

Notifies in your animations, like footsteps or the moment an attack hits, are baked too.

1. Select the **Vertex Animation Instanced Mesh** component.
2. In the **Details** panel, under **Events**, click **+** next to **On Notify**.
3. The event tells you which character (**Instance**), which **Montage** and which **Notify** it was.

Notifies in montages always fire. For notifies in other animations, tick **Send Section Notifies** on the component.

![Reacting to a notify](../images/guides/notify-event.png)

## Swap to a full character up close

Sometimes a crowd character needs to become a regular character, for example to ragdoll or to talk to the player.

- **Apply State To Skeletal Mesh** copies a crowd character's current animation and timing onto a Skeletal Mesh component, so the swap is seamless. Then remove the crowd character.
- **Copy State From Skeletal Mesh** does the opposite when the character goes back into the crowd.
