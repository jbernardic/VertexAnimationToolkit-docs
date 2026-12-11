---
label: Bake from scripts
icon: terminal
order: -5
---

# Bake from scripts

Baking many characters, or baking on a build machine? You can bake Bake Profiles without opening them.

+++ Python
```python
import unreal

profile = unreal.EditorAssetLibrary.load_asset("/Game/Crowds/Zombie/VATP_Zombie")
result = unreal.VertexAnimationToolkitBakeLibrary.bake_profile(profile, True)
if result is None:
    raise RuntimeError(profile.get_editor_property("status"))
```
+++ Blueprint
In an **Editor Utility Widget** or **Editor Utility Blueprint**, call **Bake Profile** with your Bake Profile. Tick **Save** to save the results.
+++ Command line
```text
UnrealEditor-Cmd.exe MyProject.uproject -run=VertexAnimationBake -Profile=/Game/Crowds/Zombie/VATP_Zombie -unattended -nosplash -AllowCommandletRendering
```

To bake several profiles at once, separate them with commas.
+++

## Animation helpers

Two extra tools make new animations for your crowds. Both save a normal Animation Sequence that you can then bake.

| Tool | What it does |
|---|---|
| **Bake Ragdoll Death To Sequence** | Simulates a ragdoll fall and saves it as an animation, so crowd characters can fall like ragdolls at no cost. |
| **Bake Additive To Sequence** | Turns an additive animation, like a hit reaction, into a normal one. Use it when **Validate** warns about additive animations. |
