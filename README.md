# Flocus Plus — Android App

Offline-first Android WebView APK built from **Flocus Plus — Aesthetic Focus Dashboard**.

## Features Included
- **Home, Focus & Ambient Modes** with mobile swipe gestures (and safe horizontal scrolling on tabs)
- **Drift-free Focus Timers**: Pomodoro, Animedoro (50m), 52/17, Countdown, Stopwatch, `+5m` extend, PiP floating mini timer, and Retro Split-Flap Flip Clock
- **54 Aesthetic Themes**: 30 animated mesh gradients, 12 live canvas particle worlds, 12 scenic silhouettes, custom image uploads (auto-compressed), dimness slider & film grain texture
- **Offline Soundscapes**: Layered rain (pink noise), brown noise, white noise, cafe murmur, hearth, and **true stereo 40Hz Gamma binaural beats**
- **Music & Streams**: Spotify, YouTube, and SoundCloud embeds (strictly validated)
- **Active Recall Flashcards**, **Priorities & Daily Repeating Rituals**, **Scratchpad Notes**, **GOAT Mentality Hub**, **28-Day Streak Heatmap**, **Focus Score**, and **Friends Arena** challenge codes + PNG cards
- **Apple Watch Memoji Studio** & multiple separate device profiles stored offline in IndexedDB (with `localStorage` fallback)
- **Native Android Bridge (`MainActivity.kt`)**:
  - `WebViewAssetLoader` serving assets on `https://appassets.androidplatform.net/assets/index.html` (real HTTPS origin for reliable IndexedDB and Spotify/YouTube embeds)
  - Native Android notifications (`POST_NOTIFICATIONS` + notification channel)
  - Haptic feedback (`vibrate`)
  - Keep screen awake during active focus sprints (`FLAG_KEEP_SCREEN_ON`)
  - Immersive fullscreen toggle
  - Native `MediaStore` file saving (Pictures/FlocusPlus for PNG cards/Memoji, Downloads/FlocusPlus for JSON backups)
  - Native file picker (`onShowFileChooser`) for wallpapers, avatar photos & backup restore
  - Hardware/gesture Back button closes modals/drawers/clear mode before exiting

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
