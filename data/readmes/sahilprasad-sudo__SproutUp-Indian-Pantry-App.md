# Sprout (SproutUp)

**AI-powered kitchen, pantry, and social cooking app for Indian households, built natively for iOS.**

## Overview

Planning groceries and deciding "what do I cook today?" is a daily chore. **Sprout** turns it into a conversation: type or speak your list in **Hinglish**, snap a photo of a handwritten *kirana parchi* or your fridge, and let AI build and organize your pantry list tuned for Indian kitchens.

## What's Currently in This Repository

This repository currently contains the core iOS foundation and AI layer (version `1.0`, build `1`, iOS `18.6+`):

- **App Shell & Views:**
  - `Sprout/MyApp.swift` and `Sprout/ContentView.swift` — SwiftUI app entry point.
  - `Sprout/Views/HomeView.swift` — initial home screen view.
- **Observable State (`Sprout/Models/SproutStore.swift`):**
  - `@Observable` `SproutStore` scaffold wired with `SwiftData`, `Observation`, and `FirebaseAuth`.
- **AI Prompt-Chaining Layer (`Sprout/AI/`):**
  - `LangChainCore.swift` — `LLMProvider` enum, `AIError`, `promptTemplate`, `ChatModel` protocol, and `jsonOutputParser` for typed JSON decoding.
  - `OpenAIService.swift` — OpenAI Chat Completions client using `gpt-4o-mini`.
  - `EnvLoader.swift` — loads API keys from environment variables (`GEMINI_API_KEY`, `GOOGLE_API_KEY`, and `OPEN_API_KEY`).
- **Swift Package Dependencies (`Package.resolved`):**
  - `firebase-ios-sdk` and `GoogleSignIn-iOS`.
- **Docs & Tooling:**
  - [ARCHITECTURE.md](ARCHITECTURE.md), [SETUP.md](SETUP.md), `env.example`, `_.gitignore`, and `cleanup.sh`.

## Planned & Full App Features (SproutUp)

- **AI list assistant:** Natural-language and Hinglish input parsed into structured items with quantities, categories, and emoji.
- **Dish to list:** Enter a dish (e.g., Paneer Butter Masala) and get the missing ingredients.
- **Cook with what I have:** Suggest meals from in-stock pantry staples.
- **Parchi / fridge scanner:** Vision model reads handwritten grocery slips or fridge photos.
- **Voice input:** On-device speech recognition tuned for `en-IN`.
- **Household-aware suggestions:** Tailored by household size and dietary preference.
- **Multiple lists, templates, and running-low tracking** with shareable list text.
- **Social cooking feed:** Post dish photos, like, comment, and share.
- **Cloud sync & accounts:** Firebase Auth, Cloud Firestore sync, and in-app account/data deletion.
- **Switchable AI provider:** Gemini or OpenAI behind a unified `ChatModel` protocol.

## Tech Stack

| Layer | Technology |
|---|---|
| UI | SwiftUI (`@Observable` store) |
| Local Persistence | SwiftData |
| Auth & Backend | Firebase Auth (`firebase-ios-sdk`), `GoogleSignIn-iOS` |
| AI | OpenAI (`gpt-4o-mini`) and Gemini via a custom LangChain-style chain |
| Deployment | iOS 18.6+, Swift 5.0, Swift Package Manager |

## Project Structure

```text
Sprout/
├── AI/
│   ├── EnvLoader.swift
│   ├── LangChainCore.swift
│   └── OpenAIService.swift
├── Assets.xcassets/
├── Models/
│   └── SproutStore.swift
├── Views/
│   └── HomeView.swift
├── ContentView.swift
└── MyApp.swift
```

Additional root files:

```text
ARCHITECTURE.md
SETUP.md
env.example
_.gitignore
cleanup.sh
Sprout.xcodeproj/
```

## Getting Started

See [SETUP.md](SETUP.md) and [ARCHITECTURE.md](ARCHITECTURE.md) for full details. Quick start:

1. Clone your repository and open `Sprout.xcodeproj` in Xcode.
2. Copy `env.example` to `.env` and add your API keys.
3. Add your `GoogleService-Info.plist` to the `Sprout/` folder.
4. Select an iOS 18.6+ simulator or device and run the `Sprout` scheme.

### Environment Variables

From `env.example` :

```env
OPENAI_API_KEY=your_openai_key_here
GOOGLE_API_KEY=your_gemini_key_here
```

> **Note:** `Sprout/AI/EnvLoader.swift` currently checks `OPEN_API_KEY` (without the `AI`), `GEMINI_API_KEY`, and `GOOGLE_API_KEY`. Make sure your `.env` key names match `EnvLoader.swift` or update `EnvLoader.swift` to read `OPENAI_API_KEY`.

## Roadmap

- [ ] Complete `SproutStore`, SwiftData models, and core views
- [ ] Add `GeminiService` alongside `OpenAIService`
- [ ] Move AI calls behind a server-side proxy (Firebase Cloud Functions) so no API keys ship in the app
- [ ] Unit tests for `LangChainCore` JSON parsing and `SproutStore`
- [ ] Localization (Hindi / Hinglish)

## Author

**Sahil Prasad** — iOS & Applied AI Developer
