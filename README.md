# background-activity

BackgroundActivity combines macOS’s energy-aware scheduler with app-activation and immediate-start triggers. Periodic work can defer to system conditions, then catch up when the user returns to the app.

```swift
.package(url: "https://github.com/kageroumado/background-activity", from: "1.0.0")
```

## Highlights

- Combine system-scheduled work with a catch-up run on app activation.
- Let battery, thermal state, and CPU load influence periodic scheduling.
- Use the same tasks for immediate, periodic, and activation-only execution.

<details>
<summary>Features and API reference</summary>

### What it does

Tasks fire on three triggers:

1. **System-scheduled** at a configurable interval, with tolerance so the OS can defer, batch, or skip work based on battery, thermal state, and CPU load.
2. **On app activation** if at least `interval` has elapsed since the last successful run. Catches the common case where the system deferred your tasks while the user was away, so they don't see stale state when they switch back.
3. **Immediately on `start()`**, so launch state is fresh.

### Usage

```swift
import BackgroundActivity

let observer = AppActivationObserver()
let activity = BackgroundActivity(
    identifier: "com.example.app.hourly",
    interval: 3_600,                  // 1 hour
    tolerance: 600,                   // ±10 min — let the system batch
    activationObserver: observer,     // optional; enables activation triggers
)

activity.registerTask { await archive.clearExpiredItems() }
activity.registerTask { await indexer.indexNewDocuments() }

activity.start()
```

`stop()` to tear down. `runNow()` to force a run (useful for a "Run Now" button in settings).

### Activation-only mode

Pass `interval: 0` to skip the system scheduler entirely. Tasks then run only on `start()`, `runNow()`, and activations.

```swift
let activity = BackgroundActivity(
    identifier: "com.example.app.onActivation",
    interval: 0,
    activationObserver: observer,
)
```

### Test hooks

Both types expose synchronous test entry points so you can exercise them without driving `NSWorkspace` notifications.

```swift
let observer = AppActivationObserver(bundleIdentifier: nil)
observer._simulateActivation()
await activity.runNow()
```

The package's own test suite uses these — see `BackgroundActivityTests` for examples.

</details>

## Notes

- Swift Package Manager product: `BackgroundActivity`.
- macOS 14.
