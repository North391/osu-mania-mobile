# osu-mania-mobile

A high-performance, offline-first **4K osu!mania-style rhythm game** built natively for Android with Kotlin and custom `Canvas` rendering.

## Tech Stack

- **Language:** Kotlin
- **UI & Graphics:** Android XML Layouts, Custom `View` / `Canvas`, GPU-accelerated `ViewPropertyAnimator`
- **Audio:** Media3 ExoPlayer
- **Concurrency & Storage:** Kotlin Coroutines (`Dispatchers.IO`), in-memory preload cache, Jetpack DataStore / SharedPreferences
- **Architecture:** Modular separate Activities (`SplashActivity`, `MainMenuActivity`, `SongSelectActivity`, `SongSummaryActivity`, Gameplay)

## Project Structure (Key Components)

- `com.example.mania4k.skin` — `SkinIniParser.kt`, skin models, and `.osk` asset resolution
- `GamePreloadCache` — Lightweight singleton cache for pre-sorted beatmaps and active downsampled artwork
- `TouchFxOverlayView` — Non-blocking multi-pointer tap burst & continuous drag trail overlay
- Custom Gameplay `Canvas` View — 4K playfield, LN rendering, receptors, and timing bar

## Getting Started

1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
