# AI Note — Versatile AI Note

![AI Note logo](assets/logo.webp)

> Offline-first notes, reminders, and a local AI assistant. English and Persian. Free and non-commercial.

**AI Note** is an Android app for people who want their notes to stay on their own phone: fast capture, block-based notes, Jalali dates, per-note alarms, and an AI assistant that runs on-device when possible.

## What it is

- **Notes, rethought** — block-based notes: text, checklists with subtasks, tables with formulas, charts linked to tables, drawing, mind maps, quotes, voice memos, PDFs and files.
- **Organised your way** — groups, pinning, drag to reorder, powerful search (including Persian script-aware search), snapshots of earlier versions.
- **Reminders that ring** — per-note alarms with Jalali dates, repeat, snooze and a full-screen note when they ring. Works offline, even after reboot.
- **A local AI assistant** — one AI chat for the whole app: it reads your notes (only with your permission), summarises, edits and reminds. Local GGUF models run fully offline on your phone; an API fallback is available when you are online.
- **Private by design** — no account, no cloud, no ads. Your notes never leave your device unless you export them. Encrypted ZIP backup included.

## Technology

Kotlin + Jetpack Compose + Material 3, Room with FTS4 search, llama.cpp for local models, Material You personalization, bilingual English / Persian with a language switch.

## Status

Pre-release. The first public release is being prepared; the source code is currently private while the release is prepared. This repository is the public introduction to the project.

## Screenshots

![Notes, private and smart](assets/screenshot-notes.png)
![Groups and pinning](assets/screenshot-groups.jpg)
![Jalali alarms](assets/screenshot-jalali.jpg)

## Docs

- [Features](docs/FEATURES.md) — everything the app does
- [Architecture](docs/ARCHITECTURE.md) — how it is built, with diagrams
- [Roadmap](docs/ROADMAP.md) — what is done, what is next
- [FAQ](docs/FAQ.md) — questions and answers

## Links

- Public introduction page: https://muse.ai/s/ai-note-public-project-page-pxc88xfixdxjxvxoxh/JfBzmDuH4L9mKrKYXiaSSEwflEw9QqWSSjBOxgnIM5E
- Creator: [Noperi-00](https://github.com/Noperi-00) — Telegram: https://t.me/Mr_Noperi_00

## Support

AI Note is free and non-commercial. If you want to support it:

- Daramet (rial): https://daramet.com/Noperi-00
- USDT (BSC): `0x5D423b248B299E1A97c7098Ef8DAfB0F130cC951`
- TRX (TRON): `TVds12A9ub6diULM7bWsLvU3WAg2kBSJfa`
- TON: `UQBChYa6MgPOBG9nhb__ndHGOpPyadZXrv06YKjWoU7tJnSp`

## License

GNU Affero General Public License v3.0 — see [LICENSE](LICENSE).
