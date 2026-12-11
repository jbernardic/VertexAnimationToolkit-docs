---
label: Animation Set
icon: stack
order: -4
---

# Animation Set

The **Animation Set** (`VAT_`) is what a bake makes: your character, ready to play. Use it in placed characters and crowds. To change it, edit its Bake Profile and click **Bake**.

It holds every baked **section** (one per animation), montage, blend space and layer, plus how fast each animation moves.

## Functions

| Function | What it does |
|---|---|
| **Get Play Rate For Speed** | The play rate that makes an animation's feet match a movement speed. See [Control animations](../guides/02-animations.md). |
| **Get Root Motion Speed** | How fast an animation moves, in centimeters per second. |
| **Find Section** | A section's number, or -1 if there's no section with that name. |
| **Get Section Length** | How long a section is, in seconds. |
| **Find Montage** / **Find Blend Space** | Whether a montage or blend space was baked. |
| **Find Layer** | A layer's number, or -1 if no layer uses that slot. |
| **Find Section For Animation** | The section name of an animation asset. Handy when you swap between crowd characters and full characters. |
| **Get Section Notifies** | Every notify in a section. |
| **Get Notifies In Range** | The notifies between two times of a section. |
| **Get Next Notify Time** | When the next notify comes. |
