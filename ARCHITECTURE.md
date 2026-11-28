# RITIKA AI — Architecture

Kotlin · Jetpack Compose · Material 3 · MVVM · Coroutines/Flow · Retrofit · DataStore · Room

## Layers

```
ui/            Compose screens + ViewModels (state in, events out)
domain/        Use-cases, command parser (offline intents → actions)
data/          Gemini API client, Room DB, DataStore settings, secure key storage
platform/      Android wrappers: TTS, SpeechRecognizer, intents, battery, connectivity
service/       Floating overlay, accessibility service, wake-word (opt-in)
```

## Package layout (target)

```
com.ritika.ai
├── RitikaApp.kt, MainActivity.kt
├── ui/
│   ├── theme/            Color, Type, Theme                       [Phase 1 ✔]
│   ├── home/             HomeScreen, RitikaOrb, HomeViewModel     [Phase 1 ✔]
│   ├── chat/             Streaming chat UI                        [Phase 2]
│   ├── apps/             App launcher                             [Phase 4]
│   ├── coding/           Editor, highlighting, export             [Phase 6]
│   ├── notes/ planner/   Notes, reminders, planner                [Phase 7]
│   └── settings/         AI, voice, permissions, app settings     [Phase 7]
├── data/
│   ├── gemini/           REST client, streaming, models           [Phase 2]
│   ├── db/               Room: messages, notes, memory, reminders [Phase 2/7]
│   └── settings/         DataStore + EncryptedSharedPreferences   [Phase 2]
├── platform/
│   ├── voice/            TtsController, SpeechController          [Phase 3]
│   └── actions/          AppLauncher, YouTube, Phone, Device      [Phase 4/5]
├── domain/command/       Offline command parser ("YouTube kholo") [Phase 4]
└── service/              Overlay button, Accessibility            [Phase 7]
```

## Key decisions

- **API key**: entered in Settings, stored with EncryptedSharedPreferences (Android Keystore-backed). Never in source or BuildConfig.
- **Gemini**: REST via Retrofit/OkHttp, server-sent-event streaming (`streamGenerateContent?alt=sse`). For production, put a backend proxy in front so no permanent key ships in the APK.
- **Commands before AI**: a local parser handles clear commands (open app, YouTube search, battery, time) offline; everything else goes to Gemini.
- **Sensitive actions** (calls, accessibility, screen capture) always show a confirmation dialog first.
- **Accessibility / overlay / wake word** are opt-in, user-enabled in system settings, and only started after explicit consent.

## Phases

1. Project structure + basic UI ← *done in this batch*
2. Gemini integration (settings store, API client, streaming, chat history)
3. Voice (SpeechRecognizer, TTS, voice mode)
4. App launcher + phone actions
5. YouTube integration
6. Coding assistant
7. Settings, permissions, notes/reminders, floating button
8. Tests + debug APK + Termux guide
