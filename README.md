# Para Po!

> **Proximity-based commuter stop-alert Android application with cellular fingerprinting and sensor dead-reckoning fallback.**  
> *CS 312 Final Project — Group 13 (Batangas State University)*

![Platform](https://img.shields.io/badge/Platform-Android%2010%2B%20(API%2029%2B)-3DDC84?style=flat-square&logo=android&logoColor=white)
![Target SDK](https://img.shields.io/badge/Target%20SDK-36%20%7C%20Compile%2037-2E7D32?style=flat-square)
![Kotlin](https://img.shields.io/badge/Kotlin-2.4.10-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![AGP](https://img.shields.io/badge/AGP-9.5.0%20%7C%20Gradle%209.6.0-02303A?style=flat-square&logo=gradle&logoColor=white)
![Version](https://img.shields.io/badge/Version-0.1.0-orange?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Offline--First-informational?style=flat-square)

---

**"Para po!"** is the everyday Filipino phrase used to ask a jeepney or bus driver to pull over. Commuters who doze off on long rides often miss their stop—and ordinary GPS-only alarms fail in tunnels, under elevated railways, inside steel-roofed buses, or when aggressive Android battery managers kill background apps.

**Para Po!** solves this completely on-device with no backend server: it tracks road-polyline distance in a foreground service, adapts its trigger distance to vehicle speed, learns serving cell-tower fingerprints along repeat routes, falls back to route-bound dead reckoning when GPS drops, and wakes the commuter through a multi-stage escalation ladder.

---

## Table of Contents

- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Screens & Navigation Map](#screens--navigation-map)
- [How the Positioning & Alert Engine Works](#how-the-positioning--alert-engine-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration & Tunable Constants](#configuration--tunable-constants)
- [Permissions & Privacy](#permissions--privacy)
- [Local Storage & CSV Export Schema](#local-storage--csv-export-schema)
- [Testing & Verification](#testing--verification)
- [Troubleshooting & Known Notes](#troubleshooting--known-notes)

---

## Key Features

### Speed-Adaptive Proximity Alerts
- **Road-Polyline Snapping (`DistanceEngine`)**: Computes remaining distance along the actual road geometry rather than straight-line distance.
- **EMA Speed Smoothing**: Filters instantaneous GPS speed with an Exponential Moving Average (`α = 0.3`) to avoid jitter.
- **Vehicle-Specific Lead Times**: Adjusts the alert threshold dynamically based on mode of transport—**Jeepney** (`240 s`), **Bus** (`300 s`), or **Train** (`360 s`)—clamped between `1,000 m` and the configured maximum alert distance (`3,000 m` default).
- **Anti-False-Alert Guard**: Requires `2` consecutive qualifying updates (`HITS_REQUIRED = 2`) while actively moving toward the destination (`≥ 30 m` progress over a `20 s` window at `≥ 1.0 m/s`).

### 3-Tier Resilient Positioning
1. **Live GPS (`FusedLocationSource`)**: Uses Google Play Services `FusedLocationProviderClient` paired with a direct `LocationManager.GPS_PROVIDER` fallback (deduplicated at `400 ms`) so offline commutes still receive hardware fixes.
2. **Learned Cell-Tower Fingerprint Matching (`CellTracker` + `FingerprintStore`)**: Reads the serving cell via `TelephonyManager.requestCellInfoUpdate()` (API 29+) and learns `MCC-MNC-areaCode-cellId-TECH` fingerprints whenever GPS accuracy is `≤ 30 m`. On repeat trips, cell transitions estimate route progress even with zero GPS signal.
3. **Route-Bound Dead Reckoning (`FallbackEngine` + `MotionMonitor`)**: When GPS is lost for `> 10 s` (no fix with accuracy `≤ 50 m`), projects progress along the cached polyline (`dr = lastProgress + v_last * Δt`). An accelerometer `MotionMonitor` pauses dead-reckoning drift when the vehicle is stationary.

### Escalating Wake-Up Alarm Ladder (`AlertManager`)
- **`t = 0 s`**: Immediate repeating vibration pattern (every `3 s`) + high-priority alert notification (+ optional emergency SMS if enabled in Settings).
- **`t = 10 s`**: Alarm audio playback on `STREAM_ALARM`.
- **`t = 20 s`**: Full-screen lock-screen wake-up activity (`AlertActivity` with `showOnLockScreen="true"` and `turnScreenOn="true"`).
- **Explicit Dismissal**: Alarm continues until the commuter taps **"GISING NA AKO"** or cancels the trip.

### Offline-First Routing & Geocoding (`RouteRepository`)
- **Route Fetching & Local Cache**: Downloads road routes from **OpenRouteService (ORS)** and caches GeoJSON responses locally under `filesDir/routes/`. Cached routes work fully offline.
- **Keyless Development Fallbacks**: If `ORS_API_KEY` or `MAPTILER_KEY` are omitted or left as placeholders in `local.properties`, the app automatically uses public **OSRM** for routing and **OpenStreetMap Nominatim** (`countrycodes=ph`) for geocoding/reverse-geocoding.
- **Offline / Train Fallback**: When no cached route is available (or when **Train** mode is selected, since ORS has no rail profile), remaining distance uses Haversine straight-line distance multiplied by `ROAD_FACTOR` (`1.25×`).

### Battery-Aware Sampling & Watchdog Reliability
- **3-Tier `AdaptiveSampler`**: Automatically scales location polling intervals between `1.5 s` (near destination), `5 s` (far, screen on), and `10 s` (far, screen off).
- **Foreground `TripService`**: Runs with `foregroundServiceType="location"` and displays live remaining distance, ETA, and position source (`GPS`, `CELL`, or `DEAD RECKONING`) in the notification shade.
- **60-Second `WatchdogReceiver`**: Persists `active_trip.json` and schedules `AlarmManager` wakeups every `60 s` to revive `TripService` if aggressive OEM battery savers kill the process mid-trip.

### Local-Only Accounts, Profile & Mascot
- **Zero-Server Auth (`AuthGate`)**: Stores one local account in `auth.json` with a username, salted PBKDF2-HMAC-SHA256 password hash (`120,000` iterations, 16-byte random salt), and a 4-digit unlock PIN. Supports **"Keep signed in"** for PIN-only launch, PIN recovery via password login, and a destructive **"Forgot password?"** flow that wipes local data.
- **Profile & Circular Photo Crop (`ProfileStore`)**: Edit username, password, home address, email, and crop a circular `512×512` transparent PNG avatar (`profile_photo.png`) with EXIF orientation handling.
- **Sulo Mascot**: Custom mascot artwork (`sulo_calm`, `sulo_setup`, `sulo_s5`, `sulo_excited`, `sulo_arrived`) across onboarding, setup, live tracking, alerts, and arrival summary.

### Trip History & Evaluation CSV Export
- Logs completed trips to `trips.json` with `ON_TIME` / `LATE` result badges, GPS outage duration, position source, fingerprints learned, and battery start/end percentage.
- One-tap export from **My Trips** (`S8`) writes `parapo_trips.csv` for quantitative evaluation.

---

## System Architecture

```mermaid
flowchart TD
    subgraph UI ["User Interface (Jetpack Compose)"]
        S1["S1 Splash"] --> S2["S2 Login / S2b Signup"]
        S2 --> S10["S10 Permissions Wizard"]
        S10 --> S3["S3 Home"]
        S3 --> S4["S4 Trip Setup"]
        S4 --> S5["S5 Live Tracker"]
        S5 --> S6["S6 Alert Screen / AlertActivity"]
        S6 --> S7["S7 Summary"]
        S3 -.-> S8["S8 My Trips"]
        S3 -.-> S9["S9 Settings"]
        S3 -.-> PR["Profile & Photo Crop"]
    end

    subgraph ServiceLayer ["Core Trip & Alert Layer"]
        TC["TripController (State Machine)"]
        TS["TripService (Foreground Location Service)"]
        WD["WatchdogReceiver (60s AlarmManager)"]
        AM["AlertManager (Escalation Ladder)"]
    end

    subgraph Positioning ["Positioning & Routing Engine"]
        LS["FusedLocationSource / GPX Replay"]
        AS["AdaptiveSampler"]
        DE["DistanceEngine (Snap & EMA Trigger)"]
        RR["RouteRepository (ORS / OSRM + MapTiler / Nominatim)"]
        CT["AndroidCellTracker (TelephonyManager)"]
        FS["FingerprintStore (R2 Cell Learning)"]
        FE["FallbackEngine + MotionMonitor"]
    end

    subgraph StorageLayer ["Local Storage (filesDir & Export)"]
        JSON["auth.json, profile.json, settings.json, trips.json, active_trip.json"]
        CACHE["routes/*.json & fingerprints/*.json"]
        CSV["TripLogCsv (parapo_trips.csv)"]
    end

    S4 -->|Start Trip| TC
    TC --> TS
    TS -.-> WD
    TC --> LS
    LS --> AS
    LS --> DE
    LS --> FS
    CT --> FE
    FS --> FE
    FE --> DE
    DE --> TC
    RR --> CACHE
    TC -->|Remaining <= Trigger| AM
    AM --> S6
    TC --> JSON
    S8 --> CSV
    S9 --> JSON
```

### Trip State Machine (`TripPhase`)

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> ARMED : TripController.start()
    ARMED --> TRACKING : Route loaded & sampler started
    TRACKING --> ALERTING : remaining <= trigger && movingToward (2 hits)
    ALERTING --> COMPLETED : User taps "GISING NA AKO"
    TRACKING --> IDLE : Trip cancelled
    COMPLETED --> IDLE : Return Home
```

---

## Screens & Navigation Map

Navigation is managed in [`ParaPoApp.kt`](app/src/main/java/com/parapo/ui/ParaPoApp.kt) using route constants in [`Routes.kt`](app/src/main/java/com/parapo/ui/Routes.kt). The bottom navigation bar is visible exclusively on **Home (`S3`)**, **Live (`S5`)**, **My Trips (`S8`)**, and **Settings (`S9`)**.

| ID | Route | Screen File | Bottom Bar | Purpose |
| :--- | :--- | :--- | :---: | :--- |
| **S1** | `splash` | [`SplashScreen.kt`](app/src/main/java/com/parapo/ui/SplashScreen.kt) | No | Checks account/PIN state and active trip; routes to Signup, Login, Permissions, or Live Tracker. |
| **S2** | `login` | [`LoginScreen.kt`](app/src/main/java/com/parapo/ui/LoginScreen.kt) | No | Username + password login or 4-digit PIN unlock (when *Keep signed in* is enabled). |
| **S2b** | `signup` | [`SignupScreen.kt`](app/src/main/java/com/parapo/ui/SignupScreen.kt) | No | First-launch local account registration and 4-digit PIN creation. |
| **S10** | `permissions` | [`PermissionsScreen.kt`](app/src/main/java/com/parapo/ui/PermissionsScreen.kt) | No | Guided 4-step permission checklist (Precise Location, Background Location, Notifications & Full-Screen Intent, Battery Unrestricted). |
| **S3** | `home` | [`HomeScreen.kt`](app/src/main/java/com/parapo/ui/HomeScreen.kt) | Yes | Commuter dashboard with greeting, active trip banner, cached route status, quick presets, and profile avatar. |
| **S4** | `trip_setup` | [`TripSetupScreen.kt`](app/src/main/java/com/parapo/ui/TripSetupScreen.kt) | No | Interactive osmdroid map, origin/destination search bar, tap-to-pin reverse geocoding, vehicle selector (`JEEPNEY`, `BUS`, `TRAIN`), and alert distance slider. |
| **S5** | `live` | [`LiveTrackerScreen.kt`](app/src/main/java/com/parapo/ui/LiveTrackerScreen.kt) | Yes | Live map polyline, remaining distance, ETA, current speed, sampling tier, and color-coded source badge (`GPS` / `Cell fallback` / `Dead reckoning`). |
| **S6** | `alert` | [`AlertScreen.kt`](app/src/main/java/com/parapo/ui/AlertScreen.kt) + [`AlertActivity.kt`](app/src/main/java/com/parapo/alert/AlertActivity.kt) | No | Full-screen arrival alarm (also launched over lock screen) with **"GISING NA AKO"** dismissal button. |
| **S7** | `summary` | [`SummaryScreen.kt`](app/src/main/java/com/parapo/ui/SummaryScreen.kt) | No | Post-arrival summary showing alert distance, GPS outage time, fallback status, and fingerprints learned. |
| **S8** | `trips` | [`TripsScreen.kt`](app/src/main/java/com/parapo/ui/TripsScreen.kt) | Yes | Historical trip log with `ON_TIME` / `LATE` badges and **Export CSV** action. |
| **S9** | `settings` | [`SettingsScreen.kt`](app/src/main/java/com/parapo/ui/SettingsScreen.kt) | Yes | Sliders & toggles for alert distance, safety margin, escalation delays, road factor, DR trust limit, and optional emergency SMS. |
| — | `profile` | [`ProfileScreen.kt`](app/src/main/java/com/parapo/ui/ProfileScreen.kt) | No | Local profile editor (address, email, username, password change, and circular avatar photo cropper). |

---

## How the Positioning & Alert Engine Works

### 1. Monotonic Route Snapping & Distance (`DistanceEngine`)
- Builds cumulative Haversine distances (`cumulativeM`) along the route polyline.
- Projects incoming coordinates onto segments within a local search window (`[lastProgress - 200 m, lastProgress + 5000 m]`) using flat-Earth tangent-plane projection.
- Enforces monotonic forward progression with a `50 m` jitter tolerance:
  ```text
  progress  = max(bestProgress, lastProgress - 50 m)
  remaining = max(0, lengthM - progress) * scale
  ```
  where `scale = 1.0` for a cached road route and `scale = 1.25` (`ROAD_FACTOR`) for straight-line fallback.

### 2. Speed-Adaptive Trigger Distance (`DistanceEngine`)
- Smooths speed via Exponential Moving Average (`α = 0.3`):
  ```text
  v_smooth = 0.3 * v_current + 0.7 * v_prev
  ```
- Computes the dynamic trigger distance:
  ```text
  baseTrigger = clamp(v_smooth * leadTimeSeconds(mode), 1000 m, alertDistanceM)
  trigger     = baseTrigger + (safetyMarginM * marginMultiplier)   // added only in fallback
  ```
- **Moving-Toward Validation**: `isMovingToward` requires `progressGained >= 30 m` inside the last `20 s` and `v_smooth >= 1.0 m/s`. An alert fires only after `2` consecutive qualifying evaluations (`HITS_REQUIRED = 2`).

### 3. Adaptive GPS Sampling (`AdaptiveSampler`)

| Tier | Condition | Update Interval | Min Interval | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **`NEAR`** | `remaining <= 2 * trigger` | `1,500 ms` | `1,000 ms` | `PRIORITY_HIGH_ACCURACY` |
| **`FAR_SCREEN_ON`** | `remaining > 2 * trigger` & screen on | `5,000 ms` | `3,000 ms` | `PRIORITY_HIGH_ACCURACY` |
| **`FAR_SCREEN_OFF`** | `remaining > 2 * trigger` & screen off | `10,000 ms` | `5,000 ms` | `PRIORITY_HIGH_ACCURACY` |

### 4. Cellular Fingerprinting & Dead Reckoning (`CellTracker`, `FingerprintStore`, `FallbackEngine`, `MotionMonitor`)
- **Cell Identification**: Normalizes LTE, NR (5G), WCDMA, and GSM serving cells into `MCC-MNC-areaCode-cellId-TECH` (e.g., `515-02-4021-18274931-LTE`).
- **R2 Fingerprint Learning**: While GPS accuracy is `≤ 30 m`, observations are recorded whenever the serving cell changes or every `200 m` of route progress, updating running mean, min, max progress, average RSSI, and sample count in `fingerprints/<routeId>.json` (where `routeId` rounds coordinates to 3 decimals / ~110 m).
- **GPS Outage Recovery**: If no GPS fix with accuracy `≤ 50 m` arrives for `> 10 s`, the 1-second watchdog ticker computes:
  ```text
  dr = clamp(lastProgress + effectiveSpeed * elapsedS, lastProgress, routeLengthM)
  ```
  - `effectiveSpeed` becomes `0.0` if `MotionMonitor` detects no linear acceleration `> 0.35 m/s²` in the last `12 s` (prevents drift while stopped in traffic).
  - If the current `cellKey` exists in `fingerprints`, its `meanProgressM` is clamped to `[lastProgress, 1.5 * dr - 0.5 * lastProgress]` (`PositionSourceKind.CELL`) to reject reused/distant cell IDs; otherwise `dr` is used (`PositionSourceKind.DEAD_RECKONING`).
  - If an outage exceeds `180 s` (`DEAD_RECKONING_TRUST_S`), `lowConfidence` is flagged and `safetyMarginMultiplier` doubles (`2×`, adding `+1000 m` by default).

### 5. Alert Escalation Ladder (`AlertManager`)

| Elapsed Time | Stage (`EscalationStep`) | Action |
| :--- | :--- | :--- |
| `t = 0 s` | `VIBRATING` | Repeating vibration every `3 s` + alert notification (+ optional emergency SMS if configured) |
| `t = 10 s` | `SOUND` | Plays system alarm ringtone on `AudioManager.STREAM_ALARM` (respects S9 `soundEnabled` & `soundAfterS`) |
| `t = 20 s` | `FULL_SCREEN` | Launches `AlertActivity` over lock screen with screen-on wake (respects S9 `fullScreenEnabled` & `fullScreenAfterS`) |

---

## Tech Stack

| Component | Technology / Version |
| :--- | :--- |
| **Language & JVM** | Kotlin `2.4.10`, Java `17` |
| **Build System** | Android Gradle Plugin `9.5.0`, Gradle `9.6.0` |
| **Android SDK** | `minSdk = 29` (Android 10), `targetSdk = 36`, `compileSdk = 37` |
| **UI Toolkit** | Jetpack Compose (BOM `2026.09.00`), Material 3, Material Icons Extended, Activity Compose `1.10.1`, Navigation Compose `2.9.0` |
| **Lifecycle** | AndroidX Lifecycle Runtime & ViewModel Compose `2.9.0` |
| **Maps & Location** | `osmdroid-android` `6.1.20`, Google Play Services Location `21.3.0` |
| **Async & Serialization** | `kotlinx-coroutines-android` `1.10.2`, `kotlinx-serialization-json` `1.8.1` |
| **Networking & Storage** | OkHttp `4.12.0`, `HttpURLConnection`, AndroidX DataStore Preferences `1.1.7`, local JSON/CSV files |
| **Testing** | JUnit `4.13.2` |

---

## Project Structure

```text
Para-Po-/
├── app/
│   ├── build.gradle.kts                  # App module config, BuildConfig keys, dependencies
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml       # Permissions, TripService, AlertActivity, WatchdogReceiver
│       │   ├── res/                      # Drawables (Sulo mascot poses, splash logo, wave bg) & values
│       │   └── java/com/parapo/
│       │       ├── MainActivity.kt       # App entry point, deep-link route handling from notifications
│       │       ├── alert/
│       │       │   ├── AlertActivity.kt  # Lock-screen full-screen alarm activity
│       │       │   └── AlertManager.kt   # EscalationSchedule + vibration, alarm audio, SMS, notifications
│       │       ├── auth/
│       │       │   └── AuthGate.kt       # PBKDF2-HMAC-SHA256 account, PIN, and data-wipe management
│       │       ├── cell/
│       │       │   ├── CellTracker.kt    # ServingCell extraction via TelephonyManager (API 29+)
│       │       │   └── FingerprintStore.kt # R2 cell fingerprint learning & JSON persistence
│       │       ├── distance/
│       │       │   └── DistanceEngine.kt # Polyline snapping, Haversine, EMA speed, adaptive trigger
│       │       ├── fallback/
│       │       │   └── FallbackEngine.kt # GPS-loss detection, cell matching, DR, MotionMonitor
│       │       ├── location/
│       │       │   ├── AdaptiveSampler.kt# 3-tier sampling policy (Near / Far-On / Far-Off)
│       │       │   └── LocationSource.kt # FusedLocationSource + GPX Replay/Parser engine
│       │       ├── route/
│       │       │   └── RouteRepository.kt# ORS/OSRM routing, MapTiler/Nominatim search & route cache
│       │       ├── storage/
│       │       │   ├── Models.kt         # AuthData, Settings, Route, Fingerprint, TripLog
│       │       │   ├── ProfileStore.kt   # Local profile JSON & 512x512 round PNG avatar cropper
│       │       │   ├── Storage.kt        # SettingsStore & TripLogStore
│       │       │   └── TripLogCsv.kt     # CSV formatter & exporter (parapo_trips.csv)
│       │       ├── trip/
│       │       │   ├── TripController.kt # App-wide StateFlow trip state machine & sensor fusion loop
│       │       │   └── TripService.kt    # Foreground location service + active_trip.json snapshot
│       │       ├── ui/                   # Compose screens (S1–S10, Profile), components/, theme/
│       │       ├── util/
│       │       │   ├── Constants.kt      # All tunable thresholds & VehicleMode enum
│       │       │   ├── PermissionHelper.kt # Runtime permission & battery exemption checks
│       │       │   └── PlaceNamer.kt     # Local place naming helpers
│       │       └── watchdog/
│       │           └── WatchdogReceiver.kt # 60s AlarmManager service recovery receiver
│       └── test/java/com/parapo/         # JVM unit, integration, and TC-01..TC-13 evaluation tests
├── gradle/
│   ├── libs.versions.toml                # Centralized dependency & plugin versions
│   └── wrapper/                          # Gradle 9.6.0 wrapper
├── build.gradle.kts                      # Root Gradle plugin declarations
├── settings.gradle.kts                   # Project name ("ParaPo") and :app module
├── local.properties.example              # Template for sdk.dir and API keys (never commit local.properties)
├── IMPLEMENTATION_PLAN.md                # 7-phase build checklist & architecture notes
└── README.md
```

---

## Getting Started

### Prerequisites

- **JDK 17** installed and on `PATH` (or configured via `JAVA_HOME`).
- **Android SDK** with:
  - `platform-tools` (`adb`)
  - `platforms;android-37` (or `platforms;android-36`) and matching `build-tools`
- **Target Device**: Physical Android phone running **Android 10 (API 29) or higher** with **Developer options** and **USB debugging** enabled (recommended for real GPS + cellular testing), or an Android emulator.

### 1. Clone and Configure `local.properties`

```bash
git clone <repository-url>
cd Para-Po-
cp local.properties.example local.properties
```

On Windows PowerShell:

```powershell
Copy-Item local.properties.example local.properties
```

Edit `local.properties` (this file is git-ignored—**never commit it**):

| Property | Required? | Description |
| :--- | :---: | :--- |
| `sdk.dir` | Yes | Absolute path to your Android SDK (e.g., `C\:\\Android` on Windows or `/Users/<you>/Library/Android/sdk` on macOS). |
| `ORS_API_KEY` | Optional | [OpenRouteService](https://openrouteservice.org/) API key for road routing. If blank or left as `your_openrouteservice_key_here`, the app falls back to keyless **OSRM**. |
| `MAPTILER_KEY` | Optional | [MapTiler](https://www.maptiler.com/) API key for Philippine place search & reverse geocoding. If blank or left as `your_maptiler_key_here`, the app falls back to keyless **OpenStreetMap Nominatim**. |

### 2. Build & Install via Command Line (VS Code / Terminal)

Verify your device is connected:

```bash
adb devices
```

Build the debug APK and install it on a connected device:

- **Windows (PowerShell / CMD):**
  ```powershell
  .\gradlew.bat assembleDebug
  .\gradlew.bat installDebug
  ```
- **macOS / Linux:**
  ```bash
  ./gradlew assembleDebug
  ./gradlew installDebug
  ```

The compiled debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

### 3. Build & Run via Android Studio

1. Open the `Para-Po-` root directory in Android Studio.
2. Ensure Gradle JDK is set to **Java 17** and allow Gradle sync to finish.
3. Select the `app` run configuration and run on a physical device or emulator (API 29+).

---

## Configuration & Tunable Constants

Compile-time defaults live in [`Constants.kt`](app/src/main/java/com/parapo/util/Constants.kt) so tuning never requires touching positioning logic. User-adjustable overrides are stored in `settings.json` via **Settings (`S9`)**.

| Constant | Default Value | Editable in S9? | Purpose |
| :--- | :--- | :---: | :--- |
| `DEFAULT_ALERT_DISTANCE_M` | `3000` m | Yes | Maximum distance before stop when alert can trigger |
| `MIN_TRIGGER_M` | `1000` m | No | Lower floor for speed-adaptive trigger distance |
| `DEFAULT_SAFETY_MARGIN_M` | `500` m | Yes | Extra buffer added during Cell / Dead Reckoning fallback |
| `LEAD_TIME_JEEPNEY_S` | `240` s (4 min) | No | Speed-adaptive lead time for Jeepney trips |
| `LEAD_TIME_BUS_S` | `300` s (5 min) | No | Speed-adaptive lead time for Bus trips |
| `LEAD_TIME_TRAIN_S` | `360` s (6 min) | No | Speed-adaptive lead time for Train trips |
| `SPEED_EMA_ALPHA` | `0.3` | No | EMA smoothing factor for GPS speed |
| `ROAD_FACTOR` | `1.25` | Yes | Multiplier for straight-line distance when no road route exists |
| `HITS_REQUIRED` | `2` | No | Consecutive qualifying updates needed before alerting |
| `MOVING_TOWARD_MIN_PROGRESS_M` | `30` m | No | Minimum forward progress required inside `MOVING_TOWARD_WINDOW_S` |
| `MOVING_TOWARD_WINDOW_S` | `20` s | No | Sliding window for moving-toward check |
| `MOVING_TOWARD_MIN_SPEED_MPS` | `1.0` m/s | No | Minimum smoothed speed to arm alert & display ETA |
| `GPS_LOST_ACCURACY_M` | `50` m | No | Maximum accuracy radius considered a good GPS fix |
| `GPS_LOST_TIMEOUT_S` | `10` s | No | Seconds without a good fix before entering fallback |
| `DEAD_RECKONING_TRUST_S` | `180` s (3 min) | Yes | Outage threshold before marking Low Confidence & doubling margin |
| `FINGERPRINT_ACCURACY_M` | `30` m | No | GPS accuracy threshold required to learn cell fingerprints |
| `FINGERPRINT_STEP_M` | `200` m | No | Minimum route progress between same-cell fingerprint updates |
| `VIBRATE_REPEAT_S` | `3` s | No | Vibration pulse period while alerting |
| `SOUND_AFTER_S` | `10` s | Yes | Delay before alarm sound starts (can be toggled off in S9) |
| `FULLSCREEN_AFTER_S` | `20` s | Yes | Delay before full-screen lock-screen alert launches (can be toggled off in S9) |
| `PBKDF2_ITERATIONS` | `120_000` | No | PBKDF2-HMAC-SHA256 work factor for passwords & PINs |
| `ROUTE_DOWNLOAD_TIMEOUT_S` | `10` s | No | HTTP connect/read timeout for route & geocoding calls |

---

## Permissions & Privacy

### Declared Manifest Permissions ([`AndroidManifest.xml`](app/src/main/AndroidManifest.xml))

| Permission | Category | Purpose |
| :--- | :--- | :--- |
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | Required | Live GPS tracking, route snapping, and serving cell readings |
| `ACCESS_BACKGROUND_LOCATION` | Required | Continuous tracking while the phone is locked or app is backgrounded |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_LOCATION` | Required | Keeps `TripService` running reliably with a persistent status notification |
| `POST_NOTIFICATIONS` | Required | Live trip progress notification and arrival alerts (Android 13+) |
| `USE_FULL_SCREEN_INTENT` | Required | Displays `AlertActivity` over the lock screen at `t = 20 s` |
| `SCHEDULE_EXACT_ALARM` | Recommended | Enables exact 60-second `WatchdogReceiver` recovery alarms |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Recommended | Prevents OEM battery savers from suspending tracking mid-ride |
| `INTERNET` / `ACCESS_NETWORK_STATE` | Normal | Route download, map tiles, and online place search (offline-capable once cached) |
| `VIBRATE` | Normal | Immediate `t = 0 s` tactile arrival alert |
| `SEND_SMS` | Optional | Emergency arrival SMS (off by default; `telephony` hardware not required) |

### Privacy & Security Posture
- **100% On-Device Persistence**: Accounts, PINs, routes, cell fingerprints, settings, and trip logs never leave the device (`android:allowBackup="false"`).
- **Cleartext Disabled**: `android:usesCleartextTraffic="false"` enforces HTTPS for all network calls.
- **Salted Credential Hashing**: Usernames/passwords and 4-digit PINs are hashed via `PBKDF2WithHmacSHA256` with `120,000` iterations and unique 16-byte random salts.

---

## Local Storage & CSV Export Schema

All application data is stored privately inside `context.filesDir`:

| Path | Managed By | Contents |
| :--- | :--- | :--- |
| `auth.json` | `AuthGate` | Local username, salted PBKDF2 password hash, PIN hash, and *Keep signed in* flag |
| `profile.json` | `ProfileStore` | Home address and email |
| `profile_photo.png` | `ProfileStore` | Circular `512×512` transparent PNG avatar |
| `settings.json` | `SettingsStore` | User-tuned alert distance, safety margin, escalation timings, SMS config |
| `trips.json` | `TripLogStore` | Completed `TripLog` history (newest first) |
| `active_trip.json` | `TripService` | Active trip snapshot used by `WatchdogReceiver` for process recovery |
| `routes/<lat_lon_key>.json` | `RouteRepository` | Cached GeoJSON road polylines for offline reuse |
| `fingerprints/<routeId>.json` | `FingerprintStore` | Learned `Fingerprint` entries (`cellKey`, `meanProgressM`, `minM`, `maxM`, `rssiAvg`, `count`) |

### Evaluation CSV Export (`parapo_trips.csv`)

Exported via **My Trips (`S8`)** using [`TripLogCsv.kt`](app/src/main/java/com/parapo/storage/TripLogCsv.kt) to `getExternalFilesDir(null)/parapo_trips.csv`:

```csv
tripId,startedAt,mode,triggerM,firedAtRemainingM,errorM,source,gpsLostS,batteryStartPct,batteryEndPct
```

- `errorM` is computed as `alertFiredAtRemainingM - triggerM`.
- `source` records `GPS`, `GPS+CELL`, or `DEAD_RECKONING`.

---

## Testing & Verification

### Run Unit & Evaluation Tests

- **Windows:**
  ```powershell
  .\gradlew.bat testDebugUnitTest
  ```
- **macOS / Linux:**
  ```bash
  ./gradlew testDebugUnitTest
  ```

### Test Suites (`app/src/test/java/com/parapo/`)

| Test Class | Scope |
| :--- | :--- |
| `Phase2UnitTest` | PBKDF2 password/PIN hashing, salt uniqueness, `TripLogCsv` formatting |
| `Phase3UnitTest` | Polyline snapping, winding vs straight-line distance, speed-adaptive triggers, `AdaptiveSampler`, `GpxParser` |
| `Phase4UnitTest` | GPS loss detection, cell fingerprint matching & outlier clamping, dead reckoning, stationary `MotionMonitor`, null cell handling |
| `Phase5UnitTest` | Escalation ladder timings & toggles, `ActiveTripSnapshot` round-trip, `TripService` notification formatting |
| `Phase1To3IntegrationTest` | End-to-end integration across auth/storage, `DistanceEngine`, and GPX replay |
| `Phase7FullEvaluationTest` | Full 13-scenario verification matrix (`TC-01` through `TC-13`) + CSV evaluation export |

### Verification Matrix (`TC-01` to `TC-13`)

| ID | Scenario Verified |
| :--- | :--- |
| **TC-01** | Normal straight route at `36 km/h` fires alert within `±300 m` of `3,000 m`. |
| **TC-02** | Winding route uses full polyline distance instead of straight-line Haversine. |
| **TC-03** | Speed variation (`10 km/h` vs `60 km/h`) adapts trigger distance between `1,000 m` and `3,000 m`. |
| **TC-04** | GPS outage (`60–120 s`) on a learned route uses cell fingerprint matching (`±500 m`). |
| **TC-05** | GPS outage on an unlearned route falls back smoothly to route-bound dead reckoning. |
| **TC-06** | GPS outage `> 180 s` flags Low Confidence and doubles safety margin (`2×`). |
| **TC-07** | Alert escalation progresses `0 s` (Vibrate) → `10 s` (Sound) → `20 s` (Full Screen) until dismissed. |
| **TC-08** | Screen-off adaptive `10 s` sampling policy verified in JVM suite (physical 1-hour drain logged during field runs). |
| **TC-09** | Moving away from destination suppresses false alerts (`isMovingToward` check). |
| **TC-10** | Offline with no cached route uses straight-line × `1.25` fallback cleanly. |
| **TC-11** | Process kill mid-trip restores `ActiveTripSnapshot` via `WatchdogReceiver`. |
| **TC-12** | Denied/revoked permissions are handled gracefully without crashing. |
| **TC-13** | Null or stale `TelephonyManager` cell info degrades gracefully to dead reckoning. |

*(Includes a built-in **GPX Replay / Parser** engine in [`LocationSource.kt`](app/src/main/java/com/parapo/location/LocationSource.kt) for deterministic simulated trips.)*

---

## Troubleshooting & Known Notes

- **Alerts delayed or service killed in background**: Complete all 4 steps in the **Permissions Wizard (`S10`)**, especially *Background Location ("Allow all the time")* and *Battery Unrestricted*. `WatchdogReceiver` polls every `60 s` to revive `TripService`, though aggressive OEM task killers (e.g., Xiaomi/OPPO/Samsung Deep Sleep) may still require whitelisting the app manually.
- **Train mode shows straight line**: Intentional—OpenRouteService does not provide a rail routing profile, so `TripController` routes Train trips using straight-line × `1.25` (`ROAD_FACTOR`).
- **Missing API keys**: Leaving `ORS_API_KEY` or `MAPTILER_KEY` unset works out of the box via public **OSRM** and **Nominatim** endpoints, though public servers enforce rate limits and require an internet connection until a route is cached.
- **Full-screen lock-screen alert doesn't pop up on Android 14+**: Ensure **"Notifications & Full-Screen Alerts"** (`USE_FULL_SCREEN_INTENT`) is granted in `S10` or Android System Settings.
- **Build & Phase History**: See [`IMPLEMENTATION_PLAN.md`](IMPLEMENTATION_PLAN.md) for the complete 7-phase implementation breakdown.
