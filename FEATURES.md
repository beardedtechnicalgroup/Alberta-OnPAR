# Alberta OnPAR — Feature Specification

Comprehensive feature breakdown grounded directly in the Android Kotlin + Jetpack Compose codebase (`com.example.albertaonpar`).

---

## 1. Navigation & Core App Shell (`MainActivity.kt`)
- **Three-Tab Material 3 Bottom Navigation**:
  - **Play** — Live GPS rangefinder & 18-hole scorecard (`PlayRoundScreen`).
  - **Courses** — Searchable directory & interactive OpenStreetMap view (`CoursesAndMapScreen`).
  - **Profile** — Golfer profile, WHS handicap targets, and saved round history (`ProfileScreen`).
- **Runtime Location Permission Handling**:
  - Automatically requests `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` on launch via `ActivityResultContracts.RequestMultiplePermissions`.
  - Gracefully degrades when permission is denied, providing an in-app **Enable Location for Yardages** recovery prompt on the Play screen.
- **High-Accuracy Live GPS Lifecycle**:
  - Integrates `FusedLocationProviderClient` with `Priority.PRIORITY_HIGH_ACCURACY`, 2-second update intervals, and 1-meter minimum displacement.
  - Seeds immediately from `lastLocation` and automatically unregisters callbacks in `DisposableEffect` on dispose.
- **OSMDroid Configuration**:
  - Sets dedicated `AlbertaOnPAR_GolfApp_Android` user-agent header on app startup for compliant OpenStreetMap tile requests.

---

## 2. Course Directory & Regional Catalog (`CourseRepository.kt`, `CoursesAndMapScreen.kt`)
- **122 Curated Western Canada Courses** with official **Course Rating**, **Slope**, **GPS coordinates**, and **booking URLs**:
  - **Canadian Rockies** (8): Fairmont Banff Springs, Fairmont Jasper Park Lodge, Kananaskis (Mt Kidd & Mt Lorette), Silvertip Resort, Stewart Creek, Canmore, Hinton.
  - **Calgary & Area** (26): Mickelson National, Heritage Pointe, Blue Devil, Valley Ridge, McKenzie Meadows, Inglewood, Shaganappi Point, Maple Ridge, Confederation Park, Bearspaw, Silver Springs, D'Arcy Ranch, River's Edge, Speargrass, Redwood Meadows, Springbank Links, Apple Creek, Woodside, The Links of GlenEagles, Sirocco, Cottonwood, Priddis Greens (Hawk & Raven), McCall Lake, Fox Hollow, Highwood.
  - **Edmonton & Area** (18): Victoria, Riverside, Rundle Park, The Quarry, Lewis Estates, Blackhawk, The Ranch, Stony Plain, Northern Bear, Broadmoor, RedTail Landing, Leduc, Cougar Creek, Jagare Ridge, The Legends, The Links at Spruce Grove, Mill Woods, Windermere.
  - **Central AB** (18): Wolf Creek (Old & Links), River Bend, Alberta Springs, Innisfail, Sylvan Lake, Olds, Lacombe, Whispering Pines, Black Bull, Pine Hills, Camrose, Sundre, Hanna, Stettler, Wainwright, Vermilion, Drayton Valley.
  - **South AB** (21): Paradise Canyon, Henderson Lake, Desert Blume, Medicine Hat, Dinosaur Trail, Crowsnest Pass, Waterton Lakes, Picture Butte, Land-O-Lakes, Indian Hill, Evergreen, Raymond (Hell's Creek), Magrath, Lee Creek Valley, Taber, Fort Macleod, Pincher Creek, The Bridges at Claresholm, Vulcan, Nanton, Brooks.
  - **North AB** (8): The Dunes, Grande Prairie, Athabasca, Cold Lake, Fort McMurray, Miskanaw, Whitecourt, Edson.
  - **Southern BC — Kootenay Rockies** (17, toggleable): Cranbrook, Wildstone, Shadow Mountain, Bootleg Gap, Trickle Creek, Kimberley, Fernie, Fairmont Hot Springs (Mountainside & Riverside), Eagle Ranch, Copper Point, Greywolf, Radium, The Springs at Radium, Creston, Sparwood, Golden.
  - **Southern Saskatchewan** (6, toggleable): Chinook, Elmwood, Maple Creek, Rock Creek, Hillcrest, Lynbrook.
- **Instant Search & Multi-Faceted Filtering**:
  - Real-time search by course name or city with one-tap clear button.
  - Persistent **Southern BC** and **Southern Sask** include/exclude checkboxes (automatically resets region filter to `All` if an active province is unchecked).
  - Horizontal region `FilterChip` bar including a live **Favorites (`count`)** chip.
- **Smart Proximity & Favorite Sorting**:
  - Calculates live great-circle distance in kilometers (`Location.distanceBetween`) from the golfer's current GPS position.
  - Pins favorited courses to the top, then sorts by nearest distance.
  - Highlights the currently active course with an elevated surface, `FairwayGreenBright` border, and `ACTIVE` badge.
- **One-Tap Tee-Time Booking & Custom URL Overrides**:
  - Opens any course's tee-time booking website via Android `ACTION_VIEW` intent.
  - Includes an **Edit Booking URL** dialog per course so golfers can override default URLs with direct Chronogolf, GolfNow, or club member booking portals.

---

## 3. Interactive OpenStreetMap View (`CoursesAndMapScreen.kt`)
- **Segmented List / Map Toggle Pill** in the Courses Directory header.
- **OSMDroid Tile Map (`InteractiveAlbertaMapView`)**:
  - Renders OpenStreetMap tiles (`tile.openstreetmap.de`, zoom levels 0–19) with multi-touch pinch-to-zoom and pan controls.
  - Centers automatically on the user's live GPS location (with Calgary `51.0447, -114.0719` fallback).
  - Plots every currently filtered course as an interactive `Marker` displaying course name, city, and rating/slope snippet, plus a `"You Are Here"` user marker.
- **Floating Bottom Course Sheet**:
  - Tapping any map marker reveals an elevated floating card with course details, dismiss button, **Play Course** (sets active course and switches to Play tab), and **Book** action.

---

## 4. Live Play Round, GPS Rangefinder & Scorecard (`PlayRoundScreen.kt`, `GolfModels.kt`)
- **Top Course & Score Bar**:
  - Displays active course name (tap to switch courses), city, rating/slope, a live **Running Score Pill** (total strokes + color-coded to-par indicator), and a quick-book calendar button.
- **Hole Navigation & 18-Hole Quick-Jump Strip**:
  - Previous/Next hole arrows plus an auto-scrolling horizontal 18-hole strip showing hole number, strokes, and semantic border/text colors for under-par and over-par holes.
  - Live hole result badge (`Albatross`, `Eagle`, `Birdie`, `Par`, `Bogey`, `Double`, `+3+`) with semantic color coding.
  - Quick **Par 3 / Par 4 / Par 5** selector per hole.
- **GPS Rangefinder Card**:
  - Live GPS status pill (`GPS Live`, `Acquiring GPS...`, or `GPS Disabled`).
  - Large high-contrast **CENTER** yardage readout alongside **FRONT** (`center - 15y`, clamped at `0`) and **BACK** (`center + 15y`) distances converted from meters (`× 1.09361`).
  - **Test Pin (~110y)** button to drop a simulated pin ~100m north of the user's current position for testing, with a **Course Pin** reset button.
- **Per-Hole Stat Controls**:
  - **Strokes** stepper (minimum 1) and **Putts** stepper (minimum 0) with circular Material 3 buttons.
  - **Fairway Accuracy** filter chips (`L`, `Hit`, `R`), automatically switching to a `Par 3` / `N/A on Par 3` indicator on Par 3 holes.
- **Finish Round Summary & Reset Confirmation**:
  - **Finish Round** modal computes Total Score, To-Par, Total Putts, Fairways Hit / Opportunities (Par 4 & Par 5 holes only), and **WHS Score Differential** (`(totalScore - rating) × 113.0 / slope`).
  - One-tap **Save Round** persists the round to Profile history and offers **Start New Round** or **Done**.
  - **Reset** confirmation dialog prevents accidental clearing of the active 18-hole scorecard.

---

## 5. Golfer Profile & Round History (`ProfileScreen.kt`, `PreferencesStore.kt`)
- **Golfer Identity Card**:
  - Initial-letter circular avatar, Golfer Name, Home Club, optional Golf Canada ID, and Edit Profile dialog supporting all fields (`name`, `homeClub`, `handicap`, `targetHandicap`, `golfCanadaId`, `seasonGoal`).
- **Handicap & Season Goal Tracking**:
  - Dual stat badge cards for **Current Index** (WHS Index) and **Target Goal** (Season Target).
  - Dedicated **Season Milestone** card highlighting the golfer's personal season quote.
- **Aggregate Statistics & Saved Round History**:
  - Summary banner displaying total **Rounds**, **Avg Score**, and **Best Diff** (lowest WHS differential).
  - Chronological list of saved rounds with date, course name, total putts, fairways hit/opportunities, total score & to-par, WHS differential, and per-round delete button.
- **Complete Local Persistence (`PreferencesStore.kt`)**:
  - Persists profile fields, favorite course set, custom booking URLs, province filter toggles, active course, active hole (1–18), active 18-hole scorecard JSON, and saved round history JSON in private Android `SharedPreferences` (`alberta_onpar_prefs`).

---

## 6. Design System (`Color.kt`, `Theme.kt`, `Type.kt`)
- **Custom Fairway Dark Palette**:
  - Deep turf backgrounds (`#0E1310`, `#171E19`, `#1E2921`, `#131915`) paired with `#2B3A2F` borders and crisp `#F5F7F5` / `#A7B3AA` typography.
  - Brand accents: `FairwayGreen` (`#2E7D32`), `FairwayGreenBright` (`#81C784`), `SkyAccent` (`#64B5F6`), `GoldAccent` (`#FFB74D`), and `FavoriteRed` (`#FF5252`).
  - Score semantic colors: `ScoreUnderPar` (`#66BB6A`), `ScoreEvenPar` (`#E0E0E0`), `ScoreOverPar` (`#FFB74D`), `ScoreDoublePlus` (`#EF5350`).
