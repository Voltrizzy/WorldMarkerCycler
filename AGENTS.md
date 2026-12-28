# WorldMarkerCycler — Agent Rules

Read `ai-context/01_SPEC.md` and `04_DECISIONS.md` before changing marker cycling or keybind behavior.

## Architecture
- Minimal WoW addon (100% Lua, GPL-3.0).
- Files: `WorldMarkerCycler.toc`, `Core.lua`, `Options.lua`, `Bindings.xml`.

## WoW Addon Constraints
- Keep changes minimal and dependency-free.
- Do not break secure/keybind behavior in `Bindings.xml` or marker cycling order persistence.
- Do not commit manual build artifacts like `WorldMarkerCycler.zip` unless specifically requested.

## Architecture Context & Verification
- Always read `ai-context/02_ARCHITECTURE.md` alongside `AGENTS.md` and `PROJECT_CONTEXT.md` before proposing a design, schema change, or code (do not skip it due to subdirectory nesting or filename typos).
- Before implementing a feature, list the 3–5 constraints from `ai-context/02_ARCHITECTURE.md` that apply (routing/server-action boundaries, auth/role checks, caching, Drizzle schema/migration conventions), confirm how the plan satisfies each one, and note any existing Warcraft Logs helpers being reused rather than duplicated.
