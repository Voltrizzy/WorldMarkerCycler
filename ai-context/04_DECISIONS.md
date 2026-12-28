# WorldMarkerCycler — Architecture Decisions

- **Zero-dependency design:** Keeping the addon strictly to `Core.lua`, `Options.lua`, and `Bindings.xml` ensures fast load times and minimal breakage across WoW patches.
- **Separate build artifacts from source edits:** Packaged zips (like `WorldMarkerCycler.zip`) should be handled via release workflows rather than overwritten during routine code edits.
- **Single-source instruction files:** `AGENTS.md` holds all repo rules; `CLAUDE.md`, `GEMINI.md`, and `.github/copilot-instructions.md` point to it.