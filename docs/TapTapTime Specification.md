Of course. Here is the complete and final specification for the app, now named "TapTapTime".

***

# TapTapTime (watchOS) — Development Specification

## 0) Summary

A watch-only timer for Rubik’s cube solves that starts and stops via a sharp wrist bump. The app will feature one main screen, local history storage, and basic settings. Version 1 will not include data export or an iOS companion app.

## 1) Targets & Tooling

*   **Platforms**:
    *   Target: watchOS 11
    *   Minimum: watchOS 10
*   **Languages/Frameworks**:
    *   Swift 5.10+
    *   SwiftUI
    *   Combine (for light reactive programming)
    *   CoreMotion (for accelerometer data)
*   **Runtime**:
    *   `WKExtendedRuntimeSession` to ensure the app continues running while in the "Armed" or "Solving" state.

*   **Project Layout (Xcode workspace)**:
    ```bash
    TapTapTime/
    ├── TapTapTimeWatchApp/                 # watchOS app target
    │   ├── App/
    │   │   ├── TapTapTimeApp.swift
    │   │   └── AppState.swift
    │   ├── UI/
    │   │   ├── MainView.swift
    │   │   ├── HistoryView.swift
    │   │   └── SettingsView.swift
    │   ├── Motion/
    │   │   ├── MotionService.swift
    │   │   ├── BumpDetector.swift
    │   │   └── RingBuffer.swift
    │   ├── Timer/
    │   │   ├── SolveTimer.swift
    │   │   └── Formatters.swift
    │   ├── Storage/
    │   │   ├── SolveStore.swift
    │   │   └── Models.swift
    │   ├── Runtime/
    │   │   └── RuntimeKeeper.swift
    │   └── Resources/
    │       └── Assets.xcassets
    └── TapTapTimeWatchAppTests/
        ├── BumpDetectorTests.swift
        ├── RingBufferTests.swift
        ├── SolveStoreTests.swift
        └── TimerAccuracyTests.swift
    ```

## 2) Permissions & Capabilities

*   **Privacy Usage Strings** (watchOS `Info.plist`):
    *   `NSMotionUsageDescription`: "Used to detect wrist bumps to start/stop the timer."
*   **Entitlements**:
    *   None beyond the defaults are required.
*   **Background Modes**:
    *   A `WKExtendedRuntimeSession` will be used while the timer is in the "Armed" or "Solving" state and will be stopped when "Idle".

## 3) Functional Requirements (v1)

*   A single screen will display the timer, its status, and one button for "Arm/Cancel".
*   **Wrist bump detection**:
    *   The first valid bump after a stability gate will start the timer.
    *   The next valid bump (after a 1.0-second guard) will stop the timer and save the solve.
*   Haptic feedback will be provided on arm, start, and stop actions.
*   A read-only list of the last 50 solves will be available on the watch.
*   Settings will include options for sensitivity (Low/Med/High) and toggling haptics.

## 4) Non-Functional Requirements

*   **Latency**: The start/stop trigger latency should be less than or equal to 100 ms after the physical bump.
*   **Battery**: The app should consume no more than 5% battery over 10 minutes of "Armed/Solving" usage on a recent watch model.
*   **Reliability**:
    *   No false triggers while in the "Idle" state.
    *   No more than one false start per 5 minutes while gently moving in the "Armed" state.
*   **Resilience**: If the runtime session ends unexpectedly, the app should automatically stop and save the partial time.

## 5) Constants

A `Constants.swift` file will serve as a single source of truth for all constants:

```swift
enum Constants {
  enum Motion {
    static let sampleHz: Double = 100   // fallback to 50 if needed
    static let refractorySec: TimeInterval = 0.6
    static let preStartStableMs: Int = 400
    static let startStopGuardSec: TimeInterval = 1.0
    static let impulseWindowMs: Int = 40
    static let baselineWindowMs: Int = 250 // For rolling mean
    // Sensitivity thresholds (g)
    static let threshLow:  Double = 2.6
    static let threshMed:  Double = 2.2
    static let threshHigh: Double = 1.8
  }
  enum Limits {
    static let historyMax = 50
    static let uiTickHz: Double = 12
    static let safetyTimeoutMin: Double = 15
  }
}
```

## 6) App State & State Machine

*   **States**:
    ```swift
    enum TimerStatus: String { case idle, armed, solving }
    ```
*   **Transitions**:
    ```scss
    Idle --(Tap Arm)--> Armed [stability gate active]
    Armed --(Valid bump)--> Solving [start time = now; guard refractory]
    Armed --(Tap Cancel)--> Idle
    Solving --(Valid bump after ≥1.0s)--> Idle + Save result
    Solving --(Timeout 15m)--> Idle + Save result
    ```

## 7) UI Specification (SwiftUI)

*   **MainView**:
    *   **Timer label**: `MM:SS.hh`, monospaced, and large (e.g., `.system(size: 48, weight: .semibold, design: .monospaced)`).
    *   **Status chip**: A small caption indicating "Idle", "Armed", or "Solving".
    *   **Primary button**:
        *   "Arm" when the state is "Idle".
        *   "Cancel" when the state is "Armed".
        *   Hidden when "Solving".
    *   **Digital Crown**: The Digital Crown will have no effect and should be explicitly disabled on `MainView`. Use `.focusable(false)` and `.scrollDisabled(true)` on the root container.

*   **Navigation**:
    *   A toolbar with buttons for "History" and "Settings".
    *   **Important**: These toolbar buttons must be **disabled** (visually dimmed and non-interactive) when `status` is `armed` or `solving`.

*   **HistoryView**:
    *   A list of the last N solves, with the most recent at the top.
    *   Each row will display the solve time (`MM:SS.hh`) and a subcaption with the date and time.
    *   The list is read-only, with no editing or deletion functionality.

*   **SettingsView**:
    *   A segmented control for sensitivity (Low/Med/High).
    *   A toggle for haptics. Settings will be persisted using `@AppStorage`.

*   **Haptics Mapping**:
    *   **Arm**: `.click`
    *   **Start**: `.success`
    *   **Stop**: `.failure` (or `.directionDown` heavy)

## 8) Core Modules & APIs

### 8.1 MotionService

*   **Purpose**: To configure and stream accelerometer values on a background queue.
    ```swift
    protocol MotionServiceType {
      func start(sampleHz: Double)
      func stop()
      var accelStream: AsyncStream<CMAcceleration> { get }
    }

    final class MotionService: MotionServiceType {
      // uses CMMotionManager.startAccelerometerUpdates(to:)
    }
    ```

### 8.2 RingBuffer

*   **Purpose**: A lock-free circular buffer for recent double values.
    ```swift
    struct RingBuffer<T> {
      init(capacity: Int)
      mutating func append(_ value: T)
      func recentValues(count: Int) -> [T]
      func forEach(_ body: (T) -> Void)
      var count: Int { get }
    }
    ```

### 8.3 BumpDetector

*   **Purpose**: Consumes the accelerometer stream and produces bump events.
    ```swift
    enum BumpEvent { case impulseDetected(timestamp: DispatchTime) }

    struct BumpDetectorConfig {
      let sampleHz: Double
      let gThreshold: Double // chosen from sensitivity
      let impulseWindowMs: Int
      let refractorySec: TimeInterval
      let preStartStableMs: Int
    }

    protocol BumpDetectorType {
      func reset()
      func processSample(_ a: CMAcceleration, now: DispatchTime,
                         phase: TimerStatus, isStartGuardActive: Bool) -> BumpEvent?
      func update(config: BumpDetectorConfig) // For live sensitivity changes
    }

    final class BumpDetector: BumpDetectorType {
      // Maintains ring buffer of |a| norms, peak detection,
      // pre-start stability check: rolling stddev under 0.15g
    }
    ```
*   **Algorithms**:
    *   `norm = sqrt(ax*ax + ay*ay + az*az)` (in g).
    *   **Baseline**: A rolling **mean** of the last `baselineWindowMs` (250 ms) of norms. Calculated in O(1) by maintaining a running sum over a ring buffer.
    *   **Impulse**: An impulse is detected if `max(normWindow) - baseline >= gThreshold` within `impulseWindowMs`.
    *   **Stability**: The device is stable if the rolling **standard deviation** of the last `preStartStableMs` (400 ms) of norms is `< 0.15g`. This must be calculated efficiently using a sliding-window variance algorithm with O(1) updates (maintaining running `sum` and `sum of squares`).

### 8.4 SolveTimer

*   **Purpose**: Monotonic timing and formatted display updates.
    ```swift
    final class SolveTimer: ObservableObject {
      @Published private(set) var display: String = "00:00.00"
      private(set) var status: TimerStatus = .idle
      private var startT: DispatchTime?
      private var tickCancellable: AnyCancellable?

      func arm()
      func cancel()
      func start(now: DispatchTime)
      func stop(now: DispatchTime) -> Int /* durationMs */
    }
    ```

### 8.5 SolveStore

*   **Purpose**: Persist the last 50 solves as a JSON file.
    ```swift
    struct Solve: Identifiable, Codable, Equatable {
      var id = UUID()
      var startedAt: Date
      var durationMs: Int
    }

    protocol SolveStoreType {
      func load() throws -> [Solve]
      func append(_ solve: Solve) throws -> [Solve] // returns full list (bounded)
    }

    final class SolveStore: SolveStoreType {
      // File URL in Application Support/TapTapTime/solves.json
    }
    ```

### 8.6 RuntimeKeeper

*   **Purpose**: Encapsulate `WKExtendedRuntimeSession`.
    ```swift
    protocol RuntimeKeeperType {
      func ensureActive()
      func endIfIdle()
    }

    final class RuntimeKeeper: NSObject, WKExtendedRuntimeSessionDelegate {
      // Use WKExtendedRuntimeSession.SchedulingPolicy.selfCare
    }
    ```

### 8.7 AppState (Composition Root)

*   **Purpose**: Holds singletons and wires data flows.
    ```swift
    @MainActor
    final class AppState: ObservableObject {
      @Published var status: TimerStatus = .idle
      @AppStorage("settings.sensitivity") var sensitivity: Sensitivity = .med
      @AppStorage("settings.hapticsEnabled") var hapticsEnabled: Bool = true
      @Published var history: [Solve] = []
      @Published var display: String = "00:00.00"

      // services...

      // guards...
    }
    ```

## 9) Data Formatting

*   **Display**: `MM:SS.hh` where `hh` = hundredths.
*   **Storage JSON (example)**:
    ```json
    [
      { "id":"…", "startedAt":"2025-08-24T06:35:12Z", "durationMs": 14230 },
      { "id":"…", "startedAt":"2025-08-24T06:31:04Z", "durationMs": 15780 }
    ]
    ```

## 10) App Lifecycle Rules

*   Entering `Armed` or `Solving` → `runtime.ensureActive()`; start `MotionService`.
*   Returning to `Idle` → stop `MotionService`, `runtime.endIfIdle()`.
*   If app becomes inactive while `Solving`, continue ticking with monotonic start time; reconcile on resume.
*   If runtime session invalidates → auto-stop, save partial, set status to `Idle`.

## 11) Error Handling

*   **Storage write/read failures**: Show non-blocking toast (“Couldn’t save history”), keep running.
*   **Motion unavailable/permission denied**: disable Arm; show inline message.

## 12) Accessibility & Localization

*   **Dynamic type**: timer font scales within safe range; status/button respect system size.
*   **VoiceOver**: concise labels (“Timer, Idle”, “Arm button”, “Cancel button”, “History button, disabled”).
*   **v1 localization**: English only; strings in `Localizable.strings`.

## 13) CI & Project Settings

*   **SwiftLint** (basic rules: force unwrap, trailing whitespace).
*   **Unit tests target** enabled by default (`TapTapTimeWatchAppTests`).
*   **Build settings**: `OTHER_SWIFT_FLAGS = -enable-bare-slash-regex off`; optimize for size `-Osize` for Release.

## 14) Testing Plan

*   **Unit Tests**:
    *   `RingBufferTests`: Append wrap-around; `recentValues` correctness.
    *   `BumpDetectorTests`: Feed synthetic streams for rest noise, single impulse, refractory period, and start guard.
    *   `TimerAccuracyTests`: Duration within ±5 ms.
    *   `SolveStoreTests`: Bounded list correctness; JSON roundtrip.
*   **Integration / Simulation**:
    *   Add a test helper to replay CSV motion files.
*   **Manual QA Checklist**:
    *   Latency perceptible as immediate (< 0.1s).
    *   Haptics fire correctly.
    *   History persists across relaunch.
    *   Battery check after 10 minutes armed/solving.
    *   Navigation buttons are correctly disabled when armed/solving.

## 15) Task Breakdown (for the AI agent)

*   **Milestone 1 — Skeleton & State (0.5d)**: Project structure, `AppState`, `SolveTimer`, basic `MainView`.
*   **Milestone 2 — Motion & Detection (1d)**: `MotionService`, `RingBuffer`, `BumpDetector`, wire to `AppState`.
*   **Milestone 3 — Persistence & Views (0.5d)**: `SolveStore`, `HistoryView`, `SettingsView` with `@AppStorage`.
*   **Milestone 4 — Runtime & Polish (0.5d)**: `RuntimeKeeper`, haptics, error toasts, disable navigation logic.
*   **Milestone 5 — Tests & Tune (0.5–1d)**: Unit tests, CSV replay harness, tune default threshold.

## 16) Implementation Notes & Snippets

(Unchanged from original spec)

## 17) Telemetry (local only)

(Unchanged from original spec)

## 18) Definition of Done

*   App installs and opens to the timer.
*   Arm → bump → start; bump ≥1.0s later → stop & save.
*   History shows latest at top; persists across relaunch.
*   Settings change sensitivity and haptics live, and persist.
*   Navigation to History/Settings is disabled when armed or solving.
*   All unit tests pass; manual QA checklist passes.

## 19) Implementation Decisions Summary

This section summarizes key decisions made to clarify the original specification.

*   **Navigation During Active States**: Navigation to History and Settings is **disabled** when the timer is `Armed` or `Solving`.
*   **Digital Crown**: The Digital Crown has **no effect** on the main timer view.
*   **Impulse Baseline Algorithm**: A **rolling mean** over a 250 ms window will be used.
*   **Stability Check Algorithm**: An efficient **sliding-window standard deviation** (O(1) update) will be used.
*   **Settings Persistence**: Settings will be persisted using `UserDefaults` via the `@AppStorage` property wrapper.
*   **Live Sensitivity Updates**: The `BumpDetector` will be updated **live** via an `update(config:)` method without re-instantiation.
*   **Runtime Session Policy**: The `WKExtendedRuntimeSession` will use the `.selfCare` scheduling policy.