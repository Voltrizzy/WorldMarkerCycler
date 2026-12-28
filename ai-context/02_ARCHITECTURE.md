# WorldMarkerCycler — Architecture

## Repository Map
- `WorldMarkerCycler.toc` — Addon metadata, SavedVariables, and load order.
- `Core.lua` — Marker cycling state and core logic.
- `Options.lua` — User configuration panel for marker order.
- `Bindings.xml` — Blizzard keybind registrations for cycle and clear actions.
- `LICENSE` — GPL-3.0 license.

## Constraints
- Keep the codebase minimal, fast, and dependency-free.
- Preserve secure/keybind compatibility in `Bindings.xml` and SavedVariables persistence for marker order.
- Update `WorldMarkerCycler.toc` whenever adding or renaming files.