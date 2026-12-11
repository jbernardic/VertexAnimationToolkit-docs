# Screenshot list

Not part of the site: Retype skips files whose names start with an underscore.
Every image in the docs is a placeholder for now. Take each screenshot at 1600 x 900 or larger (16:9 looks best),
save it as PNG under the same name and it replaces the placeholder on its page.

The showcase video: in `index.md`, replace the image line under the SHOWCASE VIDEO comment with
`[!embed](https://www.youtube.com/watch?v=YOUR_VIDEO_ID)`.

| File | Page | What to show |
|---|---|---|
| `images/introduction/showcase-video.png` | Showcase video | Thousands of animated characters, baked in one click. |
| `images/get-started/plugins-window.png` | Install the plugin | Edit > Plugins: Vertex Animation Toolkit found by the search and ticked. |
| `images/get-started/select-animations.png` | Bake your first character | Content Browser: an idle, a walk and a run animation selected with Ctrl. |
| `images/get-started/bake-vat-menu.png` | Bake your first character | Right-click menu on the selected animations, Bake VAT highlighted. |
| `images/get-started/save-dialog.png` | Bake your first character | The bake dialog: a folder picked and the name Zombie typed in. |
| `images/get-started/bake-finished.png` | Bake your first character | The bake finished message in the bottom-right corner, with its link. |
| `images/get-started/bake-folder.png` | Bake your first character | The new Zombie folder in the Content Browser: VAT_Zombie and VATP_Zombie. |
| `images/get-started/drag-into-level.png` | Place characters in a level | VAT_Zombie dragged from the Content Browser into the viewport, animating. |
| `images/get-started/single-instance-details.png` | Place characters in a level | Details panel, Vertex Animation category, the Section dropdown open. |
| `images/get-started/placed-crowd.png` | Place characters in a level | A group of placed characters during Play. |
| `images/get-started/play-animation-node.png` | Place characters in a level | Blueprint: Play Animation called on the Vertex Animation Instance Component. |
| `images/get-started/crowd-component.png` | Spawn a crowd with Blueprints | BP_Crowd: Vertex Animation Instanced Mesh in the Components panel, Animation Set = VAT_Zombie. |
| `images/get-started/spawn-graph.png` | Spawn a crowd with Blueprints | BeginPlay: For Loop > Add Instance (World Space) > Play Section > add to CrowdIds. |
| `images/get-started/crowd-in-game.png` | Spawn a crowd with Blueprints | 100 walking characters during Play. |
| `images/get-started/move-graph.png` | Spawn a crowd with Blueprints | Event Tick: Move Instances with CrowdIds and an array of new transforms. |
| `images/guides/bake-profile.png` | Change animations and meshes | An open Bake Profile: Bake, Validate and Expand Composites in the toolbar. |
| `images/guides/match-speed-graph.png` | Control animations | Blueprint: Get Play Rate For Speed feeding Set Play Rate. |
| `images/guides/notify-event.png` | Control animations | On Notify event of a Vertex Animation Instanced Mesh, switching on the notify name. |
| `images/guides/custom-data-material.png` | Materials and colours | Material: PerInstanceCustomData (Data Index 0) tinting the base colour. |
| `images/guides/custom-data-blueprint.png` | Materials and colours | Blueprint: Set Instance Custom Data Value with an Instance ID, index 0 and a value. |
| `images/guides/shadow-distance-setting.png` | Shadows and performance | Project Settings > Plugins > Vertex Animation Toolkit. |
| `images/guides/uefn-bake-profile.png` | UEFN guide | Bake Profile with For UEFN ticked under Advanced and UEFN Sections under Output. |
| `images/guides/uefn-migrate.png` | UEFN guide | Right-click the bake folder and choose Asset Actions > Migrate to your island's Content folder. |
| `images/guides/uefn-material-instance.png` | UEFN guide | Material Instance in UEFN with Section, PlayRate and TimeOffset set. |
| `images/guides/uefn-in-island.png` | UEFN guide | Baked Manny characters animating inside a UEFN island. |
