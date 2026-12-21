# Changelog

All notable changes to **Souvenir (WesApp)** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.20.0] - 2026-12-21

### Changed
- Moved the Update Settings card above the release changelogs in the Updates & Changelog screen so configuration stays reachable instead of being buried under a long history.
- Rendered the embedded version history as collapsible sections: each version number + release date stays visible, with category/bullet details hidden until the header is tapped.
- Raised the minimum supported Android API level from 24 to 32.
- Fixed a startup crash on API 30+ (null WindowInsetsController) by calling `ThemeManager.configureSystemBars()` after `setContentView()` in the Updates, Settings and User Guide screens.

## [0.19.0] - 2026-12-21

### Added
- Added a real-time, accent-insensitive Music search bar beside the Filter button in SouvenirsView (matching title, artist, anecdote, WES location/number, and streaming platform as you type without losing focus).

## [0.18.1] - 2026-12-21

### Fixed
- Fixed a startup crash on some devices/emulators (API 30+) where `ThemeManager.configureSystemBars()` was called before the window content was set, so `getWindowInsetsController()` returned null. The system bar configuration now runs right after `setContentView()`.

## [0.18.0] - 2026-12-21

### Added
- Added a first-launch welcome dialog (`Bienvenue / Welcome`) greeting the user on open of the app with a short tour of the offline features, fully localised in French and English and shown once via SharedPreferences.

## [0.17.0] - 2026-12-21

### Changed
- Refactored Add actions across Map, Music, and Photos & Videos into a Material Floating Action Button (ic_add.xml) anchored at bottom-right, with an animated Photo/Video speed-dial menu for the Gallery.

## [0.16.1] - 2026-12-21

### Changed
- Refactored Photos & Videos gallery filters to match Music: replaced the horizontal WES chip strip with the Filter icon button, active-filter pills, and a dedicated Gallery Filter modal (WES trip + Photos/Videos type).

## [0.16.0] - 2026-12-21

### Changed
- Refactored Music tab filters: replaced the two horizontal filter strips with a Filter icon button (ic_filter.xml) and active-count badge opening a dedicated Filter modal for WES edition and music kind, plus 1-tap removable active filter pills.

## [0.15.4] - 2026-12-21

### Added
- Added demo YouTube streaming tracks (Bohemian Rhapsody & Dernière Danse) in SeedData and Server seed with automatic SQLite v7->v8 backfill so all 4 supported streaming platforms (Spotify, Deezer, Apple Music, YouTube) appear in demo mode.

## [0.15.3] - 2026-12-21

### Changed
- Moved the + Lieu button from above the map into a compact + icon button in the top app bar beside Sync, Help, and Settings, giving the map more vertical room.

## [0.15.2] - 2026-12-21

### Changed
- Removed the redundant Carte du monde checkbox above the map; the offline map now opens focused on France while seamlessly allowing free zoom-out and panning across the entire world.

## [0.15.1] - 2026-12-21

### Changed
- Replaced the Add Music Link search button with a spinning Refresh icon button and added a 1-tap Clipboard Paste icon button (ic_paste.xml) that pastes copied links and triggers online metadata fetch.

## [0.15.0] - 2026-12-21

### Added
- Added in-app French / English language switcher with vector country flags in Settings, English XML string resources, LocaleHelper, and full FR/EN localization across all tabs, dialogs, notifications, user guide, and auto-updater.

## [0.14.3] - 2026-12-21

### Changed
- Renamed the Streaming mode chip to Lien in the Add/Edit Music dialog so all three mode buttons stay on a single line.

## [0.14.2] - 2026-12-21

### Changed
- Moved the Choose Audio File button inside the File mode section of the Add/Edit Music dialog so it only appears when Fichier is selected.

## [0.14.1] - 2026-12-21

### Changed
- Renamed the Android application display name to Weekend Surprise across the launcher, share sheet, top app bar, settings, user guide, notifications, and update dialogs (keeping package com.wesapp for seamless upgrades).

## [0.14.0] - 2026-12-21

### Added
- Added first-class YouTube & YouTube Music streaming link support (youtube.com, youtu.be, m.youtube.com, music.youtube.com, Shorts) with brand badges/red accents, cross-URL duplicate detection, Share-to-Souvenir parsing, and automatic title/artist fetching via YouTube oEmbed.

## [0.13.3] - 2026-12-21

### Fixed
- Fixed Spotify artist/author extraction by adding language-independent /embed/ JSON parsing, music:musician_description meta tags, French Spotify <title> support, plus YouTube Music oEmbed and global Apple Music lookup fallback.

## [0.13.2] - 2026-12-21

### Fixed
- Updated UpdateActivity URL placeholder hint and added automatic SharedPreferences migration from legacy fiascototal/WesApp to WeekendSurprise/AndroidAppRelease.

## [0.13.1] - 2026-12-21

### Fixed
- Replaced random Picsum placeholder gallery images with 24 authentic Wikimedia Commons / Wikipedia photographs matching every exact French WES destination (Verdon, Dune du Pilat, Lyon, Mont-Saint-Michel, Strasbourg, Honfleur, Rocamadour, Bonifacio, Fort Boyard, Chamonix, Raclette, En-Vau, Etretat, Carcassonne, Biarritz, Colmar, Annecy, etc.).

## [0.13.0] - 2026-12-21

### Added
- Added 1-tap online title/artist lookup button ('Auto') for Spotify/Deezer/Apple Music links via MusicMetadataFetcher, Android Share-to-Souvenir (ACTION_SEND text/plain) pre-filling the Add Song dialog directly from music apps, and duplicate-song confirmation dialog showing existing WES number, title, and artist.

## [0.12.1] - 2026-12-21

### Added
- Bundled 4 free offline MP3 music samples (demo_music_01.mp3..demo_music_04.mp3, SoundHelix) in demo mode with zero-copy AssetFileDescriptor playback in MusicPlayerView, SQLite v7 backfill for existing demo installs, and MP3 header integrity test.

## [0.12.0] - 2026-12-21

### Added
- Upgraded offline Map view with 176-country Natural Earth world_map.json + high-detail France, free panning & zoom (+ / - / 1x + pinch), 'Carte du monde' checkbox for international WES trips, removed dashed connecting lines between WES pins, and replaced the bottom chip strip with a full-width swipeable WES card carousel showing peeking left/right card borders.

## [0.11.0] - 2026-12-21

### Changed
- Moved local & synced photo, video, and music storage out of app-private storage into Android public USB-accessible MediaStore folders (<Pictures|Movies|Music>/WES_Media/wes_#<number>_<name>/<person>/<photo|video|music>/) via MediaStorageHelper, with SQLite v6 uploaded_by tracking and path sanitization unit tests.

## [0.10.1] - 2026-12-21

### Added
- Added 24 real bundled offline demo photographs across WES #1 to #20 in the Photo Gallery (loaded via asset:// with an 8 MB LruCache thumbnail cache, automatic SQLite v4->v5 upgrade, and JPEG asset integrity test).

## [0.10.0] - 2026-12-21

### Added
- Upgraded Music tab with docked audio player (equalizer visualizer, album art, seekbar, -10s/+10s, prev/next, repeat) for local & remote audio files, auto-detected Spotify/Deezer/Apple Music streaming links, pure souvenir mentions, editable anecdotes on every track, SQLite v4 + server sync support, and unit/API tests.

## [0.9.0] - 2026-12-21

### Added
- Added comprehensive automated unit and integration test suites under android/tests/ (30 host-JVM cases) and server/tests/ (27 isolated API/unit cases), plus unified cross-platform scripts/run_tests.py.

## [0.8.3] - 2026-12-20

### Changed
- Replaced the redundant 'Dépôt' button in Settings with a quick refresh icon button that checks GitHub for updates immediately.

## [0.8.2] - 2026-12-20

### Added
- Created root release/ directory storing all generated versioned APKs as wes_app_v<version>.apk (e.g., release/wes_app_v0.8.2.apk).

## [0.8.1] - 2026-12-20

### Fixed
- Declared ACCESS_LOCAL_NETWORK in AndroidManifest.xml and added an explicit Network permission warning banner + 1-tap App Permissions shortcut in Settings for GrapheneOS and Android 16/17 devices.

## [0.8.0] - 2026-12-20

### Changed
- Replaced Windows-only PowerShell scripts with cross-platform Python 3 scripts (build.py, deploy.py, test.py, start_server.py, backup_server.py, bump_version.py, clean.py) supporting Linux, macOS, and Windows; moved all machine-specific paths to gitignored local.ini (with local.ini.example template) and added full multi-OS build setup docs.

## [0.7.2] - 2026-12-20

### Changed
- Updated auto-update check frequency presets to 5 min / 60 min / 1 jour / 1 sem. (supporting up to 30 days custom) with formatted French interval labels.

## [0.7.1] - 2026-12-20

### Added
- Added 'Paramètres de mise à jour' settings section at the bottom of the Update & Changelog screen to configure the GitHub project URL, auto-update toggle, and check frequency (presets + custom minutes).

## [0.7.0] - 2026-12-20

### Added
- Added interactive in-app User Guide ('GuideActivity') accessible from the '?' top-bar icon and Settings, featuring real annotated screenshots, numbered legends, fullscreen image zoom, and concrete WES examples (also embedded in doc/index.html).

## [0.6.0] - 2026-12-20

### Added
- Added GitHub Releases auto-update system: checks GitHub releases list automatically every 10 minutes (foreground & AlarmManager), alerts with a Toast + update prompt when a newer version is found, downloads & installs APKs via Android PackageInstaller, and provides a dedicated Update & Changelog screen.

## [0.5.0] - 2026-12-20

### Added
- Added master Friend Group & Phone Owner management in Settings ('Groupe d'amis'), plus customizable per-WES participant lists across Souvenirs, Budget (Tricount), and FastAPI sync.

## [0.4.1] - 2026-12-20

### Added
- Added dedicated 'Réseau serveur' section in Settings to configure remote server protocol (HTTP/HTTPS), IP/host, TCP port, USB local preset, and connection test.

## [0.4.0] - 2026-12-20

### Added
- **Python + FastAPI backend server (`server/`)** managing friend accounts, media storage (**photos, videos, and music**), multi-device WES synchronization, and consistent zip backups:
  - `server/app/routers/auth.py` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â account registration, login, session verification, logout, and friend directory with salted PBKDF2-SHA256 password hashing and hashed bearer tokens.
  - `server/app/routers/media.py` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â chunked multipart uploads for `photo`, `video`, and `music` stored in `server/storage/{photos,videos,music}/`, plus HTTP `Range` (206) streaming for video and audio seeking.
  - `server/app/routers/sync.py` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â `/api/health`, `/api/sync/snapshot`, and offline-first `/api/sync/push` merge endpoints covering WES editions, participants, Tricount expenses, 5-day planning, date polls, and media metadata.
  - `server/app/routers/backup.py` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â hot SQLite backup (`sqlite3.Connection.backup()`) + stored media `.zip` archive creation under `server/backups/`.
  - Automated FastAPI test suite (`server/tests/test_api.py`).
- **PowerShell server scripts**: `scripts/start-server.ps1` (creates `server/.venv`, installs requirements, configures `adb reverse tcp:8000 tcp:8000`, and starts Uvicorn) and `scripts/backup-server.ps1`.
- **Android offline-first sync & video gallery**:
  - `net/ApiClient.java` and `net/SyncManager.java` for bidirectional sync (uploading local photos/videos/music, merging shared friend data, caching remote photos offline).
  - Upgraded **Photos & VidÃƒÆ’Ã‚Â©os** gallery in `SouvenirsView` with `+ VidÃƒÆ’Ã‚Â©o` import and native `VideoView` playback (offline files & server streaming).
  - Top-bar `ÃƒÂ¢Ã¢â‚¬Â Ã‚Â» Sync` button in `MainActivity` and **Compte & Serveur WES** panel in `SettingsActivity` (login, registration, server URL, connection test, sync, and remote backup).

## [0.3.0] - 2026-12-20

### Added
- Full offline **Souvenir (WES ÃƒÂ¢Ã¢â€šÂ¬Ã‚Â¢ Weekend Surprise)** French-language Android application backed by local SQLite (`souvenir_wes.db`) and pre-seeded with 20 WES editions across France.
- **Souvenirs module**:
  - Interactive 100% offline vector **Carte de France** (+ Corsica) with pinch-to-zoom, pan, double-tap reset, numbered pins `#1..#20`, destination details, and `+ Lieu` creation.
  - **Musiques** library filtered by WES edition with anecdote notes and offline local audio file import + built-in `MediaPlayer` playback.
  - **Galerie Photos** with offline local photo import (copied to app-private storage), souvenir memory cards, WES filter strip, and fullscreen viewer.
- **Budget (Tricount) module**: track who paid what and when, split expenses among chosen participants, view per-person net balances, compute minimal settlements (*Qui doit rembourser qui*), mark debts settled, and manage participants.
- **Planning (4ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“5 jours) module**: day-by-day schedule (`Jour 1` to `Jour 5`), **Mode Surprise** masking & reveal toggle, and offline local reminder notifications (`AlarmManager` + `NotificationChannel` + `POST_NOTIFICATIONS` permission handling).
- **Sondages (Prochains WES) module**: create upcoming WES date polls with multiple candidate date ranges, switch active voter offline, vote `Oui / Peut-ÃƒÆ’Ã‚Âªtre / Non`, and automatically highlight the winning date.
- **ParamÃƒÆ’Ã‚Â¨tres (`SettingsActivity`)**: dynamic **Auto / Clair / Sombre** theme switching, notification toggle & lead-time settings with test notification button, active voter profile, and demo data reset / clear controls.

### Changed
- Renamed launcher and UI branding to **Souvenir** (`WES ÃƒÂ¢Ã¢â€šÂ¬Ã‚Â¢ Weekend Surprise`) in French.
- Updated `scripts/test.ps1`, `README.md`, and `doc/index.html` for the full Souvenir architecture.

## [0.2.0] - 2026-12-20

### Added
- Root `VERSION` file as the single source of truth for application versioning (`MAJOR.MINOR.PATCH`).
- `CHANGELOG.md` to track release and version history.
- `scripts/bump-version.ps1` helper script to bump `patch`, `minor`, or `major` versions while keeping `VERSION`, `android/AndroidManifest.xml`, `doc/index.html`, and `CHANGELOG.md` in sync.

### Changed
- `scripts/common.ps1` and `scripts/build.ps1` automatically read `VERSION` and inject `--version-name` and a monotonic `--version-code` (`MAJOR*10000 + MINOR*100 + PATCH`) during `aapt2 link`.
- `scripts/test.ps1` verifies the running app logs the exact active version from `VERSION`.

## [0.1.0] - 2026-12-20

### Added
- Initial WesApp Git repository structure (`android/`, `scripts/`, `doc/`, `README.md`, `.gitignore`).
- Native Android Hello World application (`com.wesapp`) with adaptive Light/Dark themes and vector launcher icons.
- Gradle-free automation scripts (`scripts/`) targeting the local Android SDK toolchain.
- Interactive offline HTML developer documentation in `doc/`.
