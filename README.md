# AI Wallpaper Studio

**Describe a wallpaper in plain words and get a 1080×1920 phone wallpaper in seconds.** An Android app built with Kotlin and Jetpack Compose that generates wallpapers with Google Gemini, or for free with FLUX, then sets them, saves them, rotates them and refreshes them daily on its own.

![Kotlin](https://img.shields.io/badge/Kotlin-2.1-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?logo=jetpackcompose&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-2.5_Flash_Image-8E75B2?logo=googlegemini&logoColor=white)
![Android](https://img.shields.io/badge/Android-8.0%2B_(API_26)-3DDC84?logo=android&logoColor=white)

<!-- Add screenshots here: docs/screens/generator.png, result.png, history.png, schedule.png -->

## Features

- **Two AI engines, switchable in settings**
  - **Google Gemini** (`gemini-2.5-flash-image`) with your own API key
  - **FLUX via Pollinations**: free, no key needed, with prompt enhancement turned on
- **4 style presets** that shape the prompt: AMOLED (true-black for OLED screens), Anime, Minimal, Nature
- **10 one-tap prompt templates**: Lofi Study, Cyberpunk Tokyo, Space Nebula, Sakura Dream and more
- **Set as wallpaper or save to gallery** in one tap
- **Daily wallpaper**: picks a fresh image every day at the hour you choose (WorkManager)
- **Auto-rotation**: switches to a random wallpaper from your history every N hours
- **Home-screen widget** with a Generate button, so you get a new wallpaper without opening the app
- **History**: every wallpaper is stored locally (Room) so you can reuse or delete it
- **Secure key storage**: the API key is kept in `EncryptedSharedPreferences`, never in plain text

## How it works

```text
Prompt + style ──► WallpaperRepository ──► Gemini API (Retrofit)   ─┐
                                      └──► Pollinations FLUX (free) ┴─► image ──► Room history
                                                                              ├─► set wallpaper / save to gallery
WorkManager: DailyWallpaperWorker (every 24 h) · RotationWorker (every N h) ───┘   └─► home-screen widget
```

The architecture is MVVM: Compose screens (Onboarding, Generator, Result, History, Schedule) → ViewModels → a repository over Retrofit/OkHttp, Room and encrypted preferences, wired through a simple `AppContainer`.

## Tech stack

Kotlin 2.1 · Jetpack Compose (Material 3) · Navigation Compose · Room · Retrofit + OkHttp · Coil · WorkManager · AndroidX Security Crypto · min SDK 26, target SDK 35

## Run it

1. Clone the repo and open it in **Android Studio**.
2. Let Gradle sync, then run on a device or emulator (Android 8.0+).
3. On first launch, either paste a [Gemini API key](https://aistudio.google.com/apikey) or pick **Free FLUX** to start without one.

## What I learned

- Designing a provider interface so a paid and a free image model are interchangeable, with a fallback when one fails
- Scheduling reliable background work on Android with WorkManager (daily and periodic jobs)
- Keeping user secrets safe on-device with encrypted storage

## Roadmap

- [ ] Screenshots and a short demo video
- [ ] Lock-screen and home-screen wallpapers set separately
- [ ] Upscaling for tablets and foldables

---

Built by [Sangam Suman](https://github.com/Sangam-Suman). If you like it, a ⭐ helps others find it.
