# Roadmap

AI Note is pre-release. The plan, in phases:

## Done

- **Phases 1–4** — skeleton, block editor (table/chart/PDF/OCR), bilingual EN/FA, AI chat with local models, groups, alarms, backup, onboarding.
- **Performance rounds** — cold-start fixes, off-main-thread downloads/search/editor, adaptive profiles for all phones.
- **Security** — app lock, Keystore keys, encrypted backup, pinning, log redaction.
- **Editor tools** — voice memo, quote, mind map, checklist subtasks, table formulas, chart fixes.
- **API & speed** — multi Base API presets, "Load models" picker, animated theme colour, decoupled icon colour.

## Next

- **First public release** — stable signed APK, public repo, Play Store listing.
- **Groovier ideas from review** — drag a note onto a group, 30-day trash, global undo, quick capture on the feed, Clock hub page, offline Persian time parser, table CSV/Excel export, `[[` autocomplete while typing.
- **Widgets** — home-screen note widgets and a Quick Settings tile.
- **Polish** — automated tests, exercised release (R8) build, accessibility pass.

### Planned next

- **Automated tests for the database and alarms** — instrumented tests for Room migrations, FTS4 search, and exact-alarm scheduling and recovery after reboot.
- **Faster local models on weak phones** — further optimisation of on-device GGUF execution (thread caps, KV-cache budgets, quantisation) tuned per device tier.
- **Database corruption recovery** — automatic detection, backup-restore prompts and a repair path, so notes are never lost if the database is damaged.
- **Security testing of backup & keys** — an independent review of the encrypted ZIP backup and Keystore key management.
- **Published model benchmarks** — measured tokens/sec, RAM and latency of the recommended local models on real phones, published alongside the model list.
- **AI Orchestrator & API docs** — precise documentation of the provider API, fallback chains and the orchestrator's routing rules.

Ideas are tracked in the open; the app stays free and non-commercial.
