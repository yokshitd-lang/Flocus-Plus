# Flocus Plus — Android App (v1.1.0)

Offline-first Android WebView APK built from **Flocus Plus — Aesthetic Focus Dashboard**.

## Features Included
- **Home, Focus & Ambient Modes** with mobile swipe gestures (and safe horizontal scrolling on tabs)
- **Drift-free Focus Timers**: Pomodoro, Animedoro (50m), 52/17, Countdown, Stopwatch, `+5m` extend, PiP floating mini timer, Retro Split-Flap Flip Clock, **Auto-Start Next Phase**, and **Daily Goal 100% Celebration**
- **Custom Subjects**: Add and delete your own study/work tags with emojis — synced across the Focus bar, Flashcards, and Stats breakdown
- **54 Aesthetic Themes**: 30 animated mesh gradients, 12 live canvas particle worlds, 12 scenic silhouettes, custom image uploads (auto-compressed), dimness slider & film grain texture
- **Offline Soundscapes**: Layered rain (pink noise), brown noise, white noise, cafe murmur, hearth, **true stereo 40Hz Gamma binaural beats**, **Master Volume** slider, **Custom Saved Mixes**, and **Sleep Timer** (`15m–60m` with smooth fade-out)
- **Music & Streams**: Spotify, YouTube, and SoundCloud embeds (strictly validated)
- **Enhanced Active Recall Flashcards**: `All / Review / Mastered` deck filters, mastery progress bar, subject dropdown, shuffle, and reset mastery
- **Custom Quotes Library**: Add, pin, delete, copy, and share personal affirmations right from Home
- **Priorities & Daily Repeating Rituals**, **Scratchpad Notes**, **GOAT Mentality Hub**, and **Friends Arena** challenge codes + PNG cards
- **Analytics & Insights**: **7-Day Weekly Bar Chart**, **28-Day Streak Heatmap**, **Best Streak**, **Lifetime Focus Hours**, **Focus Score**, and **Share Daily Summary**
- **Apple Watch Memoji Studio** & multiple separate device profiles stored offline in IndexedDB (with `localStorage` fallback)
- **Native Android Bridge (`MainActivity.kt`)**:
  - `WebViewAssetLoader` serving assets on `https://appassets.androidplatform.net/assets/index.html`
  - **Ongoing Live Timer Notification** (quiet channel with **Pause / Resume / Reset** actions in the notification shade!)
  - **Native Android Share Sheet** (`Intent.ACTION_SEND`) for challenge codes, daily summaries & quotes
  - Completion notifications (`POST_NOTIFICATIONS`), haptic feedback, Keep Screen Awake in Flow (`FLAG_KEEP_SCREEN_ON`), immersive fullscreen toggle, `MediaStore` PNG/JSON saving, native file picker, and Back-button handling

## Downloading the APK
Every push to `main` runs **Build Flocus Plus APK** in GitHub Actions:
1. Open the **Actions** tab on this repository.
2. Select the latest green **Build Flocus Plus APK** run.
3. Download **`FlocusPlus-debug-apk`** from **Artifacts**, unzip it, and install `app-debug.apk` on your Android device (API 26 / Android 8.0+).

## Local Build
```bash
npx -y tailwindcss@3.4.17 \
  -c web-build/tailwind.config.js \
  -i web-build/input.css \
  -o app/src/main/assets/tailwind.css \
  --minify
gradle :app:assembleDebug
```
