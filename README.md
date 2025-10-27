# Antony Voice Assistant (Minimal Android demo)
This is a minimal Android Studio project demonstrating a voice-based chat interface that:
- Records speech using Android's RecognizerIntent
- Sends text to OpenAI Chat Completions (gpt-3.5-turbo) or your proxy
- Speaks the response via TextToSpeech

IMPORTANT: This project does **NOT** include an OpenAI API key. Do **NOT** hardcode your key into the app.

## Quick setup
1. Open this folder in Android Studio.
2. Configure your OpenAI key **safely**:
   - Option A (recommended): Run the included proxy server (see `proxy-server/`) and change `OPENAI_API_URL` in `MainActivity.kt` to your proxy URL.
   - Option B: Add your key to `secrets.properties` and configure Gradle to expose it to `BuildConfig` (you can implement this yourself).
3. Build & run on a device (grant microphone permission).

## Proxy server (simple Node.js server)
A tiny express proxy is included in `proxy-server/`. It keeps your OpenAI key server-side.

## Files included
- `app/` — Android app source (Kotlin)
- `proxy-server/` — Node.js proxy example
- `README.md` — this file

## Notes
- This is a minimal demo for testing the voice flow. For production: handle errors, network timeouts, streaming, and never embed secrets in distributed APKs.
