---
name: roblox-game-maker-v1
description: All-in-one Roblox game making skill (v1) that merges four skills, game pipeline (idea to launch and live ops), stud-style building (studify), HTML-first UI maker, and VFX/particle effects. Use for ANY Roblox request, making, remaking, cloning or continuing a game, building maps/models/props in Studio (stud style by default), UI/GUI/HUD/shop/menu screens, VFX/particles/ability effects, or "what's next on my game". Compiled by s4tr1x.
---

# Roblox Game Maker v1

Compiled and merged by **s4tr1x** (credits at the bottom). This file is only the router.
All rules, references, scripts and templates live in the repo:

**https://github.com/akatsukichicken685-cell/roblox-game-maker-v1**

## Step 0: get the references (once per machine)

`RGM` = a local clone of that repo. Before doing anything else:

1. If `RGM` already exists (a folder with `modules/` inside, for example
   `<skills-dir>/roblox-game-maker-v1-refs` or `./roblox-game-maker-v1`), use it.
2. If not, clone it: `git clone https://github.com/akatsukichicken685-cell/roblox-game-maker-v1`
   (if git is blocked, fetch single files from
   `https://raw.githubusercontent.com/akatsukichicken685-cell/roblox-game-maker-v1/main/<path>`).
3. If the repo is empty or a file is missing, say so plainly. Do not invent the module rules
   from memory; ask the developer to upload the files or continue with only what is known.

## Module map

Read the module's `MODULE.md` first, then only the references the task needs.

| Need | Module file (inside `RGM`) |
|---|---|
| Whole game, start to finish: concept, economy sim, world, models, systems, UI, VFX, audio, QA, launch, live ops | `modules/roblox-game-pipeline/MODULE.md` |
| Building in Studio: maps, houses, towers, props, plants, scenery, anything recreated from a reference image (stud style) | `modules/studify/MODULE.md` |
| Any UI: HUD, shop, menu, popup, toast, crate reel, loading, tutorial card, HTML UI to ScreenGui | `modules/roblox-ui-maker/MODULE.md` |
| Any effect: hits, slashes, explosions, spells, auras, beams, trails, camera shake, flipbooks | `modules/roblox-vfx/MODULE.md` |

## How to route

1. **Whole-game request** (make/remake/port/clone a game, "do the whole thing", "what's next"): start
   with the pipeline module, it is the conductor. Where it names a companion skill (`studify`,
   `roblox-ui-maker`, `roblox-vfx`), use the matching module above.
2. **Narrow request** (just a UI, effect or build): go straight to that module.
3. **Mixed request**: load only the modules the request touches, one at a time, when their phase starts.
4. Inside a module, `SK` means that module's folder (for example `RGM/modules/roblox-ui-maker`);
   `references/`, `scripts/`, `templates/` paths are relative to it.
5. Read the module's `LESSONS.md` (UI maker and VFX have one) before touching anything. It wins over
   the rest of that module.

## Shared defaults

- Stud style by default unless the brief or a reference says otherwise.
- Effects are particles, not 3D objects.
- UI is HTML first, icons only from the developer's one licensed icon pack, no emojis.
- Verify with screenshots and measurements before showing the developer.
- Ask before spending (credits, uploads, Robux products) and before anything public.

## Credits

Compiled by **s4tr1x**. Discord: **[LINK DISCORD, isi nanti]**
Modules are MIT licensed works of RoClicks (roclicks.gg); the VFX module is adapted from Roqer's
`roblox-animation-vfx` by TabooHarmony. Full notices: `CREDITS.md` and `LICENSES/` in the repo.
