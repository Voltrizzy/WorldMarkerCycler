# WorldMarkerCycler — Product Spec

**Stack:** 100% Lua (*World of Warcraft* Addon, GPL-3.0). Entry: `WorldMarkerCycler.toc`, `Core.lua`.

## Goal
Lightweight, zero-dependency *World of Warcraft* addon that cycles through world/raid markers in a configurable order using a single hotkey, paired with a dedicated hotkey to clear all markers.

## Core Features (MVP Scope)
- **Marker Cycling Keybind:** Cycles through configured world markers in order via `Bindings.xml`.
- **Clear Markers Keybind:** Clears placed world markers via a second keybind.
- **Options Panel:** Lets users configure the marker cycling order (`Options.lua`).

## Non-Goals / Out of Scope
- External library dependencies or bloated UI frameworks.
- Committing manual packaged archives (such as `WorldMarkerCycler.zip`) as part of routine code changes.