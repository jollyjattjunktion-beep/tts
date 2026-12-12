# Preet Hindi TTS (Offline Android App)

Standalone offline Android app for your custom **`preet_hindi.onnx`** Piper voice—no Google Colab needed.

## Features
- **100% Offline Piper / Sherpa-ONNX 1.12.10** with `espeak-ng-data` bundled inside the APK (avoids the Sherpa-ONNX 2.x `espeak-ng` crash).
- **Hindi Cricket Auto-Cleaner:** Automatically strips `<#0.5#>`, `[pause 1s]`, `[confident]`, and markdown symbols, and converts `T20` → `टी-ट्वेंटी`, `ODI` → `ओडीआई`, `NRR` → `नेट रन रेट`, `PREET SPORTS` → `प्रीत स्पोर्ट्स`.
- **Speed Control:** Defaults to `0.94x` (matches Piper `length_scale = 1.06` for YouTube cricket analysis).
- **One-Tap WAV Export:** Saves generated audio directly to `Music/PreetHindiTTS/` on your phone.

## How to Build Your APK Automatically on GitHub (No Android Studio Needed)
1. Create a new GitHub repository (e.g. `PreetHindiTTS`).
2. Extract this ZIP and upload all files (including the `.github/workflows/build-apk.yml` folder) to the repository.
3. Open the **Actions** tab on GitHub → select **Build Preet Hindi TTS APK** → click **Run workflow** (or push to `main`).
4. Wait ~3 minutes for the green checkmark, then download **`PreetHindiTTS-debug-apk`** from **Artifacts**.
5. Install the `.apk` on your Android phone (ARM64, Android 8+).

## First-Time Model Setup Inside the App
1. Copy `preet_hindi.onnx` (from your `preet_hindi_voxsherpa.zip`) and `tokens.txt` (or `preet_hindi.onnx.json`) onto your phone.
2. Open **Preet Hindi TTS**, tap **Select .onnx Model**, and choose `preet_hindi.onnx`.
3. Tap **Select tokens.txt / .json** and choose `tokens.txt` (or `preet_hindi.onnx.json` — the app auto-extracts `tokens.txt` from JSON too).
4. Paste any Hindi script, tap **Generate Audio**, preview it, and tap **Save WAV**.
