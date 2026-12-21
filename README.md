# Roblox Game Maker v1

One skill for making a Roblox game from idea to launch. It merges four skills into a single entry point.

Compiled by **s4tr1x** · Discord: **[DISCORD LINK, to be added]**

## What's inside

| Module | Purpose |
|---|---|
| `modules/roblox-game-pipeline` | The full workflow: concept, design and economy, world, models, systems, UI, VFX, audio, QA, launch, live ops |
| `modules/studify` | Building in Studio in stud style (studded plastic bricks) |
| `modules/roblox-ui-maker` | Game UI: designed in HTML first, then imported as a ScreenGui |
| `modules/roblox-vfx` | Particle effects: hits, slashes, explosions, spells, auras, beams, camera shake |

Each module has a `MODULE.md` as its starting point, plus its own `references/`, `scripts/` and `templates/`.

## Repo structure

```
SKILL.md          skill router (entry point)
README.md
CREDITS.md
LICENSE
LICENSES/         original MIT licenses
modules/
  roblox-game-pipeline/
  studify/
  roblox-ui-maker/
  roblox-vfx/
```

## How to use

**Option A: clone it as a skill (easiest)**
```
git clone https://github.com/akatsukichicken685-cell/roblox-game-maker-v1 <skills-folder>/roblox-game-maker-v1
```
Then ask Claude for things like "make a Roblox simulator game" or "build a shop UI". The skill picks the right module.

**Option B: `SKILL.md` only**
Install just `SKILL.md` as a skill. When it runs, it clones this repo on its own to fetch the references.

## Tool requirements (depends on the module)

- python3 (PIL, numpy), Node 22+, Google Chrome (UI maker)
- A Roblox Studio MCP server that can run Luau and import `.rbxmx` files (written for the `robloxstudio` MCP)
- Blender MCP and ffmpeg (optional, for VFX)

Each module lists its own requirements in `MODULE.md`.

## Credits and license

Compiled and merged by **s4tr1x**. The four modules are the original works of their authors, all MIT licensed:

- RoClicks (roclicks.gg): pipeline, studify, UI maker, VFX
- The VFX module is adapted from `roblox-animation-vfx` by Roqer (github.com/S4US/Roqer), by TabooHarmony

The original copyright notices must stay with every copy. See `CREDITS.md`, `LICENSE` and `LICENSES/`.
