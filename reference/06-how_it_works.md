---
label: How it works
icon: light-bulb
order: -6
---

# How it works

You don't need any of this to use the plugin. It's here if you're curious, or want to understand a warning.

## Why crowds are expensive

A normal animated character works out its pose on the processor every frame and is drawn on its own. A few dozen are fine. Thousands are not.

## What baking does

Baking does that work ahead of time and stores the result in a form the graphics card reads directly. During the game, the graphics card animates every character at once, in a few large batches.

## Three ways to draw a crowd

When you bake, the plugin picks the best of three methods for each character. The Bake Profile shows the choice under **Result**.

| Method | Used when | Good to know |
|---|---|---|
| **Instanced Skinned Mesh** | Unreal Engine 5.8 or newer | The fastest. Built on Unreal's own crowd technology. Blend spaces blend smoothly, and layers play animations on part of the body. |
| **Bone VAT** | Unreal Engine 5.5 to 5.7, and as the backup on newer versions | Tiny files. Works on every platform, mobile included. |
| **Per-Vertex VAT** | Characters with morph targets, cloth or other mesh deformation | Records every point of the mesh, so anything that moves is captured. Uses more memory. |

On Unreal Engine 5.8 and newer, every bake also includes a backup. If a platform can't use the fastest method, the same Animation Set switches to the backup by itself. Your Blueprints don't change.
