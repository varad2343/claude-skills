# Claude Skills for Blender

Four skills that give Claude step-by-step workflows for working in Blender.

| Skill | What it does | Needs |
|---|---|---|
| [blender-model-enhancer](plugins/blender-model-enhancer/skills/blender-model-enhancer/SKILL.md) | Audit and clean a mesh, then add geometric and surface detail | Blender connector |
| [blender-camera-animations](plugins/blender-camera-animations/skills/blender-camera-animations/SKILL.md) | Turntable, loop, zoom, dolly and crane product shots | Blender connector, ffmpeg (optional) |
| [blender-image-to-3d](plugins/blender-image-to-3d/skills/blender-image-to-3d/SKILL.md) | Turn 1-4 photos into a textured model with the Meshy API | Blender connector, `MESHY_API_KEY` (paid credits) |
| [blender-product-studio](plugins/blender-product-studio/skills/blender-product-studio/SKILL.md) | Studio lighting, PolyHaven assets, material variants, web export | Blender connector, internet access |

## Install in Claude Code
```
/plugin marketplace add varad2343/claude-skills
/plugin install blender-product-studio@varad-skills
```
Replace the plugin name to install another one. Or copy a folder from `plugins/<name>/skills/` into `~/.claude/skills/`.

## Before you use them
- Skills run Python inside Blender. Save your file first.
- Some steps download files or send your images to third-party services (PolyHaven, Meshy).
