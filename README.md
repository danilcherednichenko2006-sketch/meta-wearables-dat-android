# JARVIS — Android starter for Ray-Ban Meta Gen 2

This is the first buildable foundation, separate from Meta's sample apps.

## What is included
- Android app shell with a dark JARVIS-style interface.
- Russian speech input through Android `SpeechRecognizer`.
- Russian text-to-speech output through Android `TextToSpeech`.
- Basic local commands: time, date, and simple conversational fallback.
- A clean service boundary where the Meta Wearables Device Access Toolkit (MWDAT) glasses connection will be added next.

## Important limits of this first build
- This is **not yet connected to Ray-Ban Meta glasses**. MWDAT integration requires Meta app registration, the app ID/client configuration, permissions, and a tested device session. Those values cannot be guessed.
- Android speech recognition may use the phone's configured recognition provider and may require internet. It is not guaranteed to be fully offline.
- The first version does not include a cloud LLM. A truly capable online assistant needs an AI provider endpoint and usually an API key; "free" API access is limited and can change.
- Android may require the user to grant microphone permission and install/select a Russian speech/TTS voice.

## Build
Open this folder in Android Studio (recent stable version), allow Gradle sync, then run the `app` configuration on an Android phone.

The project uses:
- Android Gradle Plugin 8.11.1
- Kotlin 2.2.21
- Gradle 8.13
- minSdk 26 / targetSdk 35

If Android Studio asks to update Gradle or Android Gradle Plugin, do not accept automatic upgrades until the initial build succeeds.

## Next implementation milestone
1. Register a Meta Wearables app and obtain the official MWDAT Android configuration.
2. Add the MWDAT session and glasses speech invocation flow.
3. Route glasses microphone events into the same JARVIS command/AI pipeline.
4. Add safe phone actions with explicit confirmation for sensitive operations.
