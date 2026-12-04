# Features

AI Note packs a full notes system, a reminder hub and a local AI assistant into three sections: **Notes, AI, Settings**. Everything works offline first.

## Block-based notes

Every note is made of blocks, not plain text:

- **Text** — fast typing, RTL Persian and English, `[[` autocomplete to link another note.
- **Checklist** — with subtasks, collapse/expand and parent progress (e.g. 2/3).
- **Table** — a simplified spreadsheet: add rows/columns, cell types (text, number, date, checkbox), live formulas (`=SUM(A1:A5)`) and column totals, CSV import/export.
- **Chart** — bar, line, pie/donut and treemap, linked to a table in one tap.
- **Drawing** — freehand with shape snap (line, ellipse) and searchable pin labels.
- **Mind map** — central node, child/sibling nodes, drag, pinch zoom/pan, collapse branches, branch colours.
- **Quote** — standalone quote block with RTL sidebar and optional author.
- **Voice memo** — record, waveform player with seek and duration.
- **Image / file / video** — attachments with local thumbnails, gallery and player; offline OCR text for images.
- **PDF** — view, annotate and extract with Android PdfRenderer.
- **Link card** — paste a URL and it becomes a preview card (title, image, reader text). Tap to expand inline, double-tap to open in the browser.

## Organisation

- **Groups** — create a group, move notes into it, drag a note onto a group like an app onto a folder. Each note and group has its own colour and description.
- **Pin only** — no tags, no ratings. Pinned items stay at the very top, everything else is newest first.
- **Search** — full-text search (FTS4) with Persian/Arabic normalisation, script-aware search and keyboard-flip recovery.
- **Snapshots** — 3–5 local versions of every note, restore any of them.

## Reminders (Clock hub)

- Per-note alarms with **Jalali dates**, repeat, sound/vibration and snooze.
- Full-screen note when the alarm rings. Exact alarms, works offline and after reboot.
- Set manually, or tell the AI: "remind me of this".

## AI assistant

- **One chat** for the whole app: asks, edits notes, creates reminders, summarises.
- **Three modes** — Local (offline GGUF models on your phone), API (OpenAI-compatible providers), Hybrid (local when offline, API when online).
- **Device-matched models** — the app detects your phone's chip, RAM and storage and recommends the best local models from Hugging Face, downloaded directly.
- **Your rules** — compressed memory only with your approval, per-scope permissions, approval cards before the AI changes anything.
- **Providers** — 10 presets (OpenAI, OpenRouter, DeepSeek, Groq, Together, Mistral, xAI, Gemini, Custom) plus a "Load models" button that fetches the model list from any Base API URL.

## Privacy & backup

- No account, no cloud, no ads. Notes never leave the device unless you export them.
- App lock (biometric + PIN), Keystore-encrypted API keys, password-protected encrypted ZIP backup (notes, alarms, chats, settings — API keys are never inside a backup).
- 30-day trash, swipe to archive, offline-first everything.

## Personalisation

Themes (Warm Moss, OLED black, Light, High Contrast), user-changeable theme colour, custom app-icon colour, fonts, spacing, animation intensity, haptics, gestures — simple defaults, full control in searchable settings.
