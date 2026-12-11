---
label: Place characters in a level
icon: location
order: -3
---

# Place characters in a level

The quickest way to see your baked character: drag it into a level.

## 1. Drag the Animation Set into the level

Drag **VAT_Zombie** from the Content Browser into the viewport. The character appears and starts playing its first animation, right in the editor.

![A baked character dragged into the level](../images/get-started/drag-into-level.png)

## 2. Pick an animation

Select the character. In the **Details** panel, under **Vertex Animation**, choose an animation in **Section**.

![The Vertex Animation settings in the Details panel](../images/get-started/single-instance-details.png)

| Setting | What it does |
|---|---|
| **Animation Set** | Which baked character to show. |
| **Section** | Which animation to play. |
| **Play Rate** | How fast the animation plays. 1 is normal speed. |
| **Random Start Time** | Starts every copy at a different moment of the animation, so a group doesn't move in perfect sync. |

## 3. Make more copies

Hold **Alt** and drag the character to copy it, or press **Ctrl+D**. Place as many as you like.

## 4. Press Play

Click **Play**. Every copy of the same character is drawn together in one batch, so a hundred copies cost far less than a hundred normal characters.

![A group of placed characters in game](../images/get-started/placed-crowd.png)

## Change the animation during the game

Every placed character has a **Vertex Animation Instance Component**. Call **Play Animation** on it with a section name to switch animations, for example when the player comes close.

![Play Animation in a Blueprint](../images/get-started/play-animation-node.png)

!!!
Placed characters are great for background crowds and scenery, up to a few hundred. For thousands of moving characters, continue with the next step.
!!!
