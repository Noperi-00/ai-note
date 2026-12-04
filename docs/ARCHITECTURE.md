# Architecture

AI Note is a native Android app: **Kotlin + Jetpack Compose + Material 3**, Room database, and llama.cpp for on-device models.

```mermaid
flowchart TD
    UI["Compose UI\nNotes / AI / Settings"] --> VM["ViewModels\nNotes, Editor, AI Chat"]
    VM --> DB[("Room DB v6\nnotes, blocks, FTS4 search")]
    VM --> ALARM["Alarm hub\nExact alarms, Jalali dates"]
    VM --> AI["AI Orchestrator\nLocal-first router"]
    AI --> LLM["Local LLM (:llm process)\nllama.cpp, GGUF models"]
    AI --> API["API providers\nOpenAI-compatible, fallback chains"]
    AI --> DETECT["Device detection\nchip / RAM / storage"]
    DETECT --> HF["Hugging Face\nmodel download"]
    VM --> BACKUP["ZIP backup\nencrypted, offline"]
```

## Layers

- **UI** — Compose screens, per-block recomposition, adaptive performance profiles (chip tier, RAM, storage) so the app stays smooth at 60/90/120 fps on any phone.
- **Data** — Room is the source of truth; FTS4 for search; snapshots and trash live beside the notes.
- **AI** — a hybrid router: local GGUF first for privacy, API fallback chains when online or when the task needs it. Dual plan/execute, compressed memory, approval cards.
- **System** — exact alarms with `setAlarmClock`, `DeviceProtectedStorage` so alarms survive reboot, Shizuku (optional) only for precise phone-model detection at setup.
- **Security** — Keystore AES-256-GCM for API keys, no cleartext network, certificate pinning for Hugging Face and API hosts, FLAG_SECURE toggle, central log redaction.

## What stays on-device

Notes, alarms, chats, settings and local models. The only network calls are the ones you ask for: downloading a model from Hugging Face, fetching a link preview, or calling an AI API you configured.
