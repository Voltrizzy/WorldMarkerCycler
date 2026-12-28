# WorldMarkerCycler — Project Context

## Stack & Runtime
- **Platform:** *World of Warcraft* Addon (100% Lua, GPL-3.0, zero external dependencies)
- **Entry & Metadata:** `WorldMarkerCycler.toc`, `Core.lua`
- **Docs & License:** `README.md`, `LICENSE`

## Repository Layout
- `WorldMarkerCycler.toc` — Addon metadata, `SavedVariables` declarations, and file load order.
- `Core.lua` — Core marker cycling state and logic.
- `Options.lua` — User configuration panel for setting the marker cycle order.
- `Bindings.xml` — Blizzard keybind registrations for cycling and clearing world markers.
- `ai-context/` — Project specs (`01_SPEC.md`), architecture notes (`02_ARCHITECTURE.md`), active tasks (`03_TASKS.md`), and decisions (`04_DECISIONS.md`).

## Common Workflows
- **Local testing:** Copy/symlink the repo folder into your WoW `_retail_/Interface/AddOns/WorldMarkerCycler` directory and run `/reload` in-game.
- **Adding/renaming files:** Update `WorldMarkerCycler.toc`.
- **Releases:** Keep packaged zip artifacts (e.g., `WorldMarkerCycler.zip`) separate from routine source edits.

## Key Conventions & Safety Rules
- Keep the addon minimal, fast, and dependency-free.
- Preserve secure/keybind behavior in `Bindings.xml` and `SavedVariables` persistence for marker cycle order.
- Never commit `repomix-output.xml` or other temporary codebase bundle files.