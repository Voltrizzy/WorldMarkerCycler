# WorldMarkerCycler — Agent Rules

Read `ai-context/01_SPEC.md` and `04_DECISIONS.md` before changing marker cycling or keybind behavior.

## Architecture
- Minimal WoW addon (100% Lua, GPL-3.0).
- Files: `WorldMarkerCycler.toc`, `Core.lua`, `Options.lua`, `Bindings.xml`.

## WoW Addon Constraints
- Keep changes minimal and dependency-free.
- Do not break secure/keybind behavior in `Bindings.xml` or marker cycling order persistence.
- Do not commit manual build artifacts like `WorldMarkerCycler.zip` unless specifically requested.