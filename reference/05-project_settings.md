---
label: Project Settings
icon: gear
order: -5
---

# Project Settings

Find them in **Edit > Project Settings > Plugins > Vertex Animation Toolkit**. They're saved with your project, so your whole team shares them.

| Setting | Default | What it does |
|---|---|---|
| **Shadow Distance** | 5000 cm | Characters farther from the camera than this don't cast shadows. 0 lets every character cast shadows. Bake Profiles and crowds can override it. |
| **Default Blend Time** | 0.2 s | How long blends between animations take when nothing else sets it. |
| **Max Texture Size** | 8192 | Largest texture a bake may create. Lower it for platforms with smaller texture limits, then bake again. |
| **Clock Rebase Interval** | 600 s | Keeps animation timing precise in very long play sessions. You never need to change it. |
