# OverlayLogger

An in-app Android logger overlay library. See your logs directly on the device screen — no USB cable, no Logcat, no extra tools required. Built for debug builds, designed to stay completely out of release builds.

---

## Screenshots

| LOGS — Live stream | LOGS — Network expanded |
|---|---|
| ![Logs tab showing live log stream with level filter chips and color-coded entries](assets/screenshots/screenshot1.png) | ![Logs tab with an expanded network entry showing full response headers and body](assets/screenshots/screenshot2.png) |

| INSPECT — SharedPreferences | MEMORY — Profiler graph |
|---|---|
| ![Inspect tab showing SharedPreferences key-value pairs across two pref files](assets/screenshots/screenshot3.png) | ![Memory tab showing real-time Java and Native heap graph over 60-second rolling window](assets/screenshots/screenshot4.png) |

---

## Features

**Logging**
- Floating overlay that shows live logs on top of your app
- Six log levels — DEBUG, INFO, WARN, ERROR, ASSERT, NETWORK — each color coded
- Filter logs by level or search by keyword
- Drag to resize the overlay panel
- Crash capture — uncaught exceptions are logged before the app dies
- Tap any log entry to expand full stack trace or network details
- Long-press any log entry to copy it to clipboard

**Integrations**
- OkHttp network interceptor — logs every HTTP request and response automatically
- Timber bridge — one line routes all existing Timber logs into the overlay

**Inspect Tab**
- Live SharedPreferences inspector — see all key-value pairs across all pref files
- Long-press any key-value to copy it

**Memory Tab**
- Real-time memory graph (Android Studio Profiler style)
- Two rolling lines — Java heap (teal) and Native heap (indigo)
- Updates every second, scrolls over 60-second history

**Export**
- Share logs as a text file via email, Slack, Drive, or any app
- Copy all logs to clipboard in one tap

**Release Safety**
- Zero overhead when disabled — no threads, no callbacks, no allocations
- `safeMode` option forces hard-disable on non-debug builds automatically

---

## Requirements

| | Minimum |
|---|---|
| Android API | 24 (Android 7.0) |
| Kotlin | 1.9+ |

---

## Installation

This library is distributed via **GitHub Packages**. Because it is a private package, GitHub requires you to authenticate before downloading it. You will need a **GitHub Personal Access Token** with `read:packages` permission.

> You use your **own** GitHub account to generate this token — you do not need any special access or approval from the library author.

---

### Step 1 — Generate a GitHub Token

1. Go to **https://github.com/settings/tokens**
2. Click **Generate new token (classic)**
3. Give it any name (e.g. `overlaylogger-read`)
4. Set an expiration (90 days recommended)
5. Tick **only** `read:packages` — nothing else needed
6. Click **Generate token**
7. Copy the token — you won't be able to see it again

---

### Step 2 — Store your token in `local.properties`

Open the `local.properties` file in the **root of your project** (same folder as `settings.gradle.kts`). This file is already gitignored by Android Studio — it will never be committed to git.

Add these two lines:

```properties
# local.properties
gpr.user=your_github_username
gpr.token=ghp_xxxxxxxxxxxxxxxxxxxx
```

Replace `your_github_username` with your GitHub username and `ghp_xxxxxxxxxxxxxxxxxxxx` with the token you just copied.

> ⚠️ Never put your token in `gradle.properties` inside the project — that file **is** committed to git and your token will be exposed publicly.

---

### Step 3 — Add the repository

In your project's `settings.gradle.kts`, add the GitHub Packages repository inside `dependencyResolutionManagement`:

```kotlin
import java.util.Properties

// Load local.properties
val localProps = Properties().apply {
    val f = File(rootDir, "local.properties")
    if (f.exists()) load(f.inputStream())
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven {
            name = "GitHubPackages"
            url  = uri("https://maven.pkg.github.com/sahil77vishwakarma/overlayLogger")
            credentials {
                username = localProps.getProperty("gpr.user")
                password = localProps.getProperty("gpr.token")
            }
        }
    }
}
```

---

### Step 4 — Add the dependency

In your app module's `build.gradle.kts`:

```kotlin
dependencies {
    debugImplementation("io.github.sahil77vishwakarma:overlaylogger:1.1.0")
}
```

> Using `debugImplementation` ensures the library is **never included** in your release APK.

---

### Step 5 — Sync

Click **Sync Now** in Android Studio or run `./gradlew sync`.

---

## Setup

### Initialise in your Application class

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()

        RuntimeLogger.init(
            application = this,
            config = LogConfig(
                enabled        = BuildConfig.DEBUG,
                maxLogs        = 500,
                captureCrashes = true,
                safeMode       = true   // hard-disables on release even if enabled = true
            )
        )
    }
}
```

Register your Application class in `AndroidManifest.xml`:

```xml
<application
    android:name=".MyApp"
    ... >
```

---

## Logging

Replace `android.util.Log` calls with `RLog`. The API is identical:

```kotlin
RLog.d("MainActivity", "Screen loaded")
RLog.i("Auth", "User signed in")
RLog.w("Network", "Slow response: ${duration}ms")
RLog.e("Payment", "Charge failed", exception)
```

All calls also forward to Logcat automatically, so existing tooling is unaffected.

### Log Levels

| Method | Level | Color | Notes |
|---|---|---|---|
| `RLog.d()` | DEBUG | Blue | |
| `RLog.i()` | INFO | White | |
| `RLog.w()` | WARN | Yellow | Optional throwable |
| `RLog.e()` | ERROR | Red | Optional throwable |
| `RLog.wtf()` | ASSERT | Bright Red | Optional throwable |
| — | NETWORK | Cyan | Set automatically by `RLogNetworkInterceptor` |

### Expandable Entries

Any entry that has a throwable or network details shows a **▶** arrow. Tap it to expand the full stack trace or request/response body. Tap again to collapse.

### Copy on Long Press

Long-press any log entry in the overlay to copy it to clipboard instantly.

---

## Configuration

```kotlin
LogConfig(
    enabled        = BuildConfig.DEBUG,  // master switch
    maxLogs        = 500,                // max entries kept in memory
    defaultTag     = "MyApp",            // fallback tag
    captureCrashes = true,               // log uncaught exceptions
    safeMode       = true                // force-disable on non-debug builds
)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `enabled` | `Boolean` | `true` | Master switch. Pass `BuildConfig.DEBUG`. |
| `maxLogs` | `Int` | `500` | Oldest entries dropped when cap is reached. |
| `defaultTag` | `String` | `"RLog"` | Used when no tag is provided. |
| `captureCrashes` | `Boolean` | `true` | Installs an `UncaughtExceptionHandler`. |
| `safeMode` | `Boolean` | `false` | Forcibly disables on non-debuggable builds regardless of `enabled`. |

---

## OkHttp Network Interceptor

Add `RLogNetworkInterceptor` to your OkHttp client to automatically log every HTTP request and response:

```kotlin
val client = OkHttpClient.Builder()
    .addInterceptor(RLogNetworkInterceptor())
    .build()
```

Each network call appears as a cyan **N** entry in the overlay showing method, path, status code, and duration:

```
GET /api/users  ✓ 200  (124ms)
```

Tap the entry to expand and see:
- Full URL
- Request headers (sensitive headers like Authorization are stripped automatically)
- Request body
- Response headers
- Response body

**Optional configuration:**
```kotlin
// Limit how many characters of the body are logged (default 4000)
RLogNetworkInterceptor(maxBodySize = 2000)

// Disable body logging entirely
RLogNetworkInterceptor(maxBodySize = 0)
```

> Requires OkHttp in your app's dependencies. The library does not bundle OkHttp.

---

## Timber Integration

If your project uses Timber, plant `RLogTimberTree` once and all existing `Timber.d/i/w/e()` calls automatically appear in the overlay — no other code changes needed:

```kotlin
// In Application.onCreate(), after RuntimeLogger.init()
Timber.plant(RLogTimberTree())
```

> Requires Timber in your app's dependencies. The library does not bundle Timber.

---

## Overlay Tabs

The overlay has three tabs:

### LOGS
Live log stream. Filter by level using the chips at the top, or type in the search bar to filter by tag or message.

### INSPECT
Shows all SharedPreferences files and their current key-value pairs. Tap **↻ Refresh** after making changes to see updated values. Long-press any row to copy the key-value pair.

### MEMORY
Real-time memory graph updated every second:
- **Teal line** — Java heap (memory used by your Kotlin/Java code)
- **Indigo line** — Native heap (memory used by C++ libraries like OkHttp, SQLite, Skia)

The graph scrolls over a 60-second rolling window. Sampling starts when you open the tab and stops automatically when you switch away — no battery drain in the background.

---

## Overlay Controls

```kotlin
RuntimeLogger.show()      // show the overlay
RuntimeLogger.hide()      // hide without losing logs
RuntimeLogger.isEnabled() // check if library is active
```

---

## Release Safety

When `enabled = false` or `debugImplementation` is used:

- The overlay is never created
- All `RLog` calls are immediate no-ops — zero allocations
- No background threads are started
- No `ActivityLifecycleCallbacks` are registered
- The crash handler is never installed
- The memory graph never runs

With `safeMode = true`, the library performs an additional runtime check. Even if a developer accidentally passes `enabled = true`, the library detects it is running on a non-debuggable build and shuts itself down with a Logcat warning.

---

## License

Private — all rights reserved. This library is not open source.
Unauthorised use, copying, or distribution is prohibited.
