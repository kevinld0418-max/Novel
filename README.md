# Novel

# Won-go-ji (원고지) — AI Narrative Engine

A single-file Korean web-novel authoring prototype (`novel-serial.html`) built for multi-chapter co-writing, **shared universe management**, and **dynamic character/setting state tracking**.

## What Is Already Built
- **Human-in-the-Loop Co-Writing:** Generates Episode 1 from genre, mood, protagonist, setting, and optional notes, then supports direct inline editing, targeted AI revisions with preview/apply, and full/episode copy.
- **Shared Universe & Cross-Linked Works:** Groups stories into universes (supporting prequels, spin-offs, sequels, and parallel arcs) and feeds universe summaries and related works as context.
- **Dynamic Character & Setting Bible:** Tracks characters and locations across episodes, merges AI-extracted updates after each chapter, and allows manual modal edits.
- **Story & Universe Summaries:** Generates and caches episode-aware story summaries and universe-wide overviews with stale-state indicators.

## Architecture & Runtime Notes
- **Format:** Self-contained HTML, CSS, and vanilla JavaScript (`novel-serial.html`) with no build step.
- **LLM Integration:** Calls the Anthropic Messages API (`claude-sonnet-4-6`) with exponential backoff retries for rate limits/overloads.
- **Persistence:** Uses `window.storage` (`get`/`set`/`delete`) for novels, indexes, and universes; running standalone outside a host environment that provides `window.storage` and API proxying/auth will require adaptation.

## Next Steps (Planned Iteration with AI Coding Assistant)
- Extract API calls, storage adapters, and prompt parsers into modular files behind a proper backend/proxy boundary.
- Add automated lore-contradiction checks and structured state diffs per episode.
- Harden JSON/tag parsing and add unit tests for state merging and universe migrations.
