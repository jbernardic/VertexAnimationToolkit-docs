---
label: Upgrading from 1.x
order: -90
icon: arrow-switch
---

# Upgrading from 1.x

Version 2.0 is a big update with a new, simpler workflow. Characters baked with 1.x don't work in 2.0, so bake them again. It takes one click per character.

The 1.x docs are still online: pick **1.x** in the version menu next to the title at the top of the page.

!!!warning Back up first
Back up your project before you update the plugin.
!!!

## What's different

| In 1.x | In 2.0 |
|---|---|
| Bake, then edit your materials by hand | Click **Bake VAT**. Materials are set up for you. |
| The Play Animation material node and the Play Helper | Not needed anymore |
| Instanced Static Mesh components and subsystem calls with static meshes | The **Vertex Animation Instanced Mesh** component |
| Vertex Animation Instance Component with a static mesh | The same component with an Animation Set, or drag the Animation Set into the level |
| Max Texture Size in Editor Preferences | **Project Settings > Plugins > Vertex Animation Toolkit** |
| UEFN export | Tick **For UEFN** in the Bake Profile and migrate the bake folder. See [UEFN guide](guides/06-uefn.md). |

## Step by step

1. **Update the plugin** and open your project.
2. **Bake your characters again.** Select each character's animations and click **Bake VAT**. See [Bake your first character](get_started/02-first_bake.md).
3. **Use your original materials.** If you edited materials by hand for 1.x, put the original material back on the skeletal mesh before you bake. The bake sets it up for you.
4. **Replace your crowds** with a **Vertex Animation Instanced Mesh**: **Add Instance**, **Move Instances** and **Play Section** replace the old calls. See [Spawn a crowd with Blueprints](get_started/04-spawn_crowd.md).
5. **Update placed characters.** Set **Animation Set** and **Section** on each Vertex Animation Instance Component, or delete them and drag the new Animation Set into the level.
6. **Using custom data?** Set **Custom Data Offset** in the Bake Profile to the number of values you use, then bake. See [Materials and colours](guides/03-materials.md).
