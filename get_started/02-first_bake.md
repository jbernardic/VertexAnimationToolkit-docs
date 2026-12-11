---
label: Bake your first character
icon: package
order: -2
---

# Bake your first character

Baking turns a character and its animations into an **Animation Set**: one asset you can drop into levels and use in Blueprints.

!!!
**What you need:** a skeletal mesh character and a few of its animations. The Unreal Mannequin from the Third Person template is perfect for a first try.
!!!

## 1. Select your animations

In the **Content Browser**, hold **Ctrl** and click the animations you want, for example an idle, a walk and a run.

![Three animations selected in the Content Browser](../images/get-started/select-animations.png)

## 2. Click Bake VAT

Right-click one of the selected animations and choose **Bake VAT**.

![Bake VAT in the right-click menu](../images/get-started/bake-vat-menu.png)

## 3. Name your bake

Pick a folder, type a name such as `Zombie` and click **Save**.

The name becomes a new folder that holds everything the bake creates.

![Choosing a folder and a name](../images/get-started/save-dialog.png)

## 4. Wait for the bake

Baking takes from a few seconds to a minute. A message appears in the bottom-right corner when it's done. Click its link to open your new Animation Set.

![The message shown when the bake is done](../images/get-started/bake-finished.png)

## What you got

Open the new folder. You'll find two assets:

| Asset | What it's for |
|---|---|
| **VAT_Zombie** · Animation Set | Your baked character. Drag it into a level or use it in Blueprints. |
| **VATP_Zombie** · Bake Profile | The recipe. Open it to add animations, change settings and bake again. |

The subfolders hold files the plugin needs behind the scenes. You can ignore them.

![The new bake folder](../images/get-started/bake-folder.png)

Every animation is now a **section** of the Animation Set, named after the animation. You use these names to tell characters what to play.

!!!tip Bake from the Animation Editor
With an animation open, click **Bake VAT** in the toolbar to bake just that animation.
!!!
