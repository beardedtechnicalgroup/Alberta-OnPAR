<p align="center">
  <img src="assets/alberta_onpar_logo.png" alt="Alberta OnPAR Logo" width="220" />
</p>

# Alberta OnPAR

![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B%20(API%2026%2B)-2E7D32?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white)
![UI](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Map](https://img.shields.io/badge/Maps-OSMDroid%206.1.20-81C784)
![Courses](https://img.shields.io/badge/Directory-122%20Courses-1E2921)

**Alberta OnPAR** is a native Android golf companion app built with Kotlin and Jetpack Compose for golfers playing across Alberta, the Kootenay Rockies (Southern BC), and Southern Saskatchewan. It combines a 122-course regional directory, an interactive OpenStreetMap course explorer, a live GPS yardage rangefinder, an 18-hole scorecard with WHS Score Differential calculation, and persistent local round history — all wrapped in a custom **Fairway Dark** Material 3 theme designed for high contrast outdoors.

---

## Screenshot Gallery

| Courses Directory | Interactive Course Map | Live Play Round & GPS | Profile & Round History |
| :---: | :---: | :---: | :---: |
| ![Courses Directory](screenshots/01-courses-directory.png) | ![Interactive Course Map](screenshots/02-alberta-course-map.png) | ![Live Play Round & GPS](screenshots/03-play-round-scorecard.png) | ![Profile & Round History](screenshots/04-profile-stats.png) |

---

## Key Capabilities

- **122-Course Western Canada Directory** — Covers 99 Alberta courses across 6 regions (*Rockies*, *Calgary & Area*, *Edmonton & Area*, *Central AB*, *South AB*, *North AB*) plus toggleable *Southern BC* (17 courses) and *Southern Saskatchewan* (6 courses), each with official Course Rating, Slope, GPS coordinates, and direct tee-time booking links.
- **Interactive OpenStreetMap Explorer** — Powered by OSMDroid with multi-touch pan/zoom, course markers, live user location pin, info windows, and a floating bottom course sheet for instant **Play Course** or **Book** actions.
- **Live GPS Rangefinder** — Uses Google Play Services `FusedLocationProviderClient` (`PRIORITY_HIGH_ACCURACY`) to display real-time **Front / Center / Back** yardages (±15 yds from center), plus a **Test Pin (~110y)** mode for verifying GPS tracking anywhere.
- **18-Hole Scorecard & WHS Differentials** — Track Par (3/4/5), Strokes, Putts, and Fairway accuracy (`L` / `Hit` / `R`, auto-disabled on Par 3s) with an 18-hole quick-jump strip, live score-to-par badges (*Albatross* through *Double+*), and automatic World Handicap System differential calculation: `(Score - Rating) × 113 / Slope`.
- **Golfer Profile & Offline Persistence** — Store your Golfer Name, Home Course, Current WHS Index, Target Handicap, Golf Canada ID, Season Milestone, Favorites, custom tee-time URLs, active round state, and completed round history locally via Android `SharedPreferences` — no account or internet required during play.

See [FEATURES.md](FEATURES.md) for the complete, file-grounded feature breakdown.

---

## Architecture & Tech Stack

| Layer | Technology / Library | Details |
| :--- | :--- | :--- |
| **Language** | Kotlin `2.2.10` | JVM Target 11, Compose Compiler plugin |
| **UI Framework** | Jetpack Compose (BOM `2026.02.01`) | Material 3 (`material3`), `material-icons-extended`, custom `AlbertaOnPARTheme` |
| **Mapping** | OSMDroid `6.1.20` | OpenStreetMap tile rendering via Compose `AndroidView` |
| **Location / GPS** | Play Services Location `21.2.0` | `FusedLocationProviderClient` with 2s / 1m high-accuracy updates |
| **Persistence** | Android `SharedPreferences` + `org.json` | Zero-dependency local JSON serialization in `PreferencesStore` |
| **Build System** | Gradle (AGP `9.5.1`) | `minSdk 26`, `compileSdk 37`, `targetSdk 37`, R8 optimization enabled for release |

---

## APK Installation & Building from Source

### Installing an APK on Android
1. Enable **Install unknown apps** for your file manager or browser in Android Settings.
2. Transfer or download a built APK onto your Android 8.0+ device and tap to install.
   - Pre-packaged APKs are stored in `Current APK/` (`Alberta OnPAR 2026.apk` and `Alberta OnPAR.apk`).
   - *Note:* If you want a fresh build containing the latest Kotlin source updates, build directly from source using Gradle or Android Studio below.

### Building from Source (Android Studio / Gradle)
1. **Prerequisites**: Android Studio (with Android SDK Platform 37) and JDK 11+.
2. **Open in Android Studio**: Open the `AlbertaOnPAR` directory, let Gradle sync, and click **Run** to deploy to a physical device or emulator.
3. **Command-Line Build**:
   ```powershell
   # Build Debug APK -> app/build/outputs/apk/debug/app-debug.apk
   .\gradlew.bat assembleDebug

   # Build Optimized Release APK -> app/build/outputs/apk/release/app-release-unsigned.apk
   .\gradlew.bat assembleRelease
   ```
   *(Sign `app-release-unsigned.apk` with your keystore via `apksigner` or Android Studio's **Build → Generate Signed App Bundle / APK** before sideloading a release build.)*

---

## Project Structure

```text
AlbertaOnPAR/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/albertaonpar/
│       │   ├── MainActivity.kt                  # App entry, 3-tab Scaffold, FusedLocation GPS lifecycle
│       │   ├── CourseRepository.kt              # Course model & 122 Western Canada golf courses
│       │   ├── data/
│       │   │   └── PreferencesStore.kt          # SharedPreferences + JSON persistence layer
│       │   ├── model/
│       │   │   └── GolfModels.kt                # HoleScore, GolferProfile, SavedRound, WHS math
│       │   └── ui/
│       │       ├── screens/
│       │       │   ├── PlayRoundScreen.kt       # GPS rangefinder, 18-hole scorecard & Finish dialog
│       │       │   ├── CoursesAndMapScreen.kt   # Directory list, filters, booking URLs & OSMDroid map
│       │       │   └── ProfileScreen.kt         # Golfer profile, handicap goals & round history
│       │       └── theme/
│       │           ├── Color.kt                 # Fairway Dark palette & semantic score colors
│       │           ├── Theme.kt                 # Material 3 darkColorScheme (AlbertaOnPARTheme)
│       │           └── Type.kt                  # Material 3 typography definitions
│       └── res/                                 # App icons, strings, XML backup/extraction rules
├── Current APK/                                 # Packaged APKs
├── gradle/
│   └── libs.versions.toml                       # Centralized Gradle version catalog
├── screenshots/                                 # Mobile UI screenshots (430×932 @ 2x)
├── build.gradle.kts
├── settings.gradle.kts
├── FEATURES.md
└── README.md
```

---

<p align="center">
  Built by <strong>Bearded Technical Group</strong>
</p>
