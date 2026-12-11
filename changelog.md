---
order: -100
icon: history
---

# Changelog

=== <b>Update 2.0.0</b> _12/7/2026_
- New one-click baking: right-click your animations and choose <b>Bake VAT</b>. Every bake makes a <b>Bake Profile</b> and an <b>Animation Set</b>
- Bake several characters, attachments, montages, composites and blend spaces together
- Unreal Engine 5.8 and 5.9 draw crowds with Unreal's <b>Instanced Skinned Mesh</b>, the fastest method, with an automatic backup for other platforms
- New <b>Bone VAT</b>: much smaller bakes that run on every engine version and on mobile
- Your materials are kept and set up for you
- New <b>Vertex Animation Instanced Mesh</b> component: spawn, move and animate thousands of characters, with blending, montages, blend spaces and animation events
- New <b>Layers</b>: play an animation on part of the body, like a punch on the upper body while the legs keep walking. Upper-body montages use them by themselves (Instanced Skinned Mesh)
- Drag an Animation Set into a level to place animated characters, with a live preview in the editor
- Only characters within 50 m cast shadows by default, for much faster crowds
- All settings in <b>Project Settings > Plugins > Vertex Animation Toolkit</b>
- New <b>Validate</b> button, plus baking from Python and the command line
- New <b>For UEFN</b> option in the Bake Profile: bake self-contained characters for Unreal Editor for Fortnite and pick animations in Material Instances or Verse
- Version 1.x bakes, materials and functions were replaced. See <b>Upgrading from 1.x</b>
===

=== <b>Update 1.2.9</b> _9/2/2026_
- Fixed broken playback when an animation has more frames than <b>Max Texture Size</b> (frame tiling now samples the correct texture slice and row)
- Fixed baking when <b>both</b> the vertex count and the frame count exceed <b>Max Texture Size</b> (re-bake affected assets after updating)
- Removed the <b>Texture Size</b> input from the Play Animation node — texture dimensions are now read from the texture automatically
===

=== <b>Update 1.2.8</b> _6/4/2026_
- Reduced generated texture memory by up to <b>~55%</b> by sizing the position/normal texture arrays to fit the mesh and animation instead of always padding to the maximum size
- Vertex (width) and frame (height) axes are now sized independently to avoid wasted texture space
- Texture size is now set in <b>Editor Preferences</b> as <b>Max Texture Size</b> (no more bake-time popup)
- Minor bugs fixed
===

=== <b>Update 1.2.3</b> _5/17/2025_
- Bypass previous vertex and frame count limitations
- Minor bugs fixed
===

=== <b>Update 1.2.0</b> _1/25/2025_
- Added support for multiple <b>LODs</b>
- Added automatic vector calculation
- Added <b>Vertex Animation Subsystem</b>
- Added <b>Play Once</b> in Play Animation node
===

=== <b>Update 1.1.1</b> _10/31/2024_
- Added support for <b>UE 5.5</b>
===

=== <b>Update 1.1.0</b> _9/26/2024_
- Easy Instanced Static Mesh setup
- Minor bugs fixed
- Support for <b>UE 5.2 - 5.4</b>
===
