# PlotRail Intake

[中文](README.md) | English

`plotrail-intake` is the manuscript intake and refinement companion skill for PlotRail. It is designed for already-written fiction: pasted chapters, old drafts, handwritten prose, AI-generated chapters that need deeper editing, and manuscript state that must be understood before continuation.

The default project documentation is Chinese because the current release is aimed at Chinese web-novel writing workflows. A fuller English README can be added later; for now, install the skill folder below:

```bash
git clone https://github.com/waylean/plotrail-intake.git
mkdir -p ~/.codex/skills
cp -R plotrail-intake/plotrail-intake ~/.codex/skills/plotrail-intake
```

Use it with:

```text
Use $plotrail-intake.
This is existing prose. Do not continue it yet.
First diagnose the manuscript state, identify the strongest problems, and prepare the smallest useful next pass.
```

License: MIT.
