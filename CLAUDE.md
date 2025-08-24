# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

TapTapTime is a watchOS-only Rubik's cube timer app that starts/stops via wrist bump detection. The project is currently in planning phase with a complete specification document but no implemented code yet.

## Architecture

This is a watchOS app built with Swift/SwiftUI following a modular architecture:

### Core Modules
- **AppState**: Main state container with @Published properties and dependency injection
- **MotionService**: Accelerometer data streaming via CoreMotion
- **BumpDetector**: Processes motion data to detect wrist bumps with configurable sensitivity
- **SolveTimer**: Monotonic timing with formatted display updates
- **SolveStore**: JSON persistence for solve history (last 50 solves)
- **RuntimeKeeper**: Manages WKExtendedRuntimeSession for background operation

### Project Structure
```
TapTapTimeWatchApp/
├── App/           # AppState, main app entry point
├── UI/            # SwiftUI views (Main, History, Settings)
├── Motion/        # Motion detection and processing
├── Timer/         # Timing logic and formatters
├── Storage/       # Data persistence and models
├── Runtime/       # Background session management
└── Resources/     # Assets and resources
```

### State Machine
- **Idle**: Default state, can arm timer
- **Armed**: Motion detection active, waiting for first bump
- **Solving**: Timer running, waiting for stop bump

## Development Setup

**Project Status**: No Xcode project exists yet - this is a greenfield Swift/watchOS project that needs to be created.

### When Project Exists
- Open `TapTapTime.xcworkspace` or `TapTapTime.xcodeproj` in Xcode
- Target platform: watchOS 11 (minimum watchOS 10)
- Swift 5.10+ with SwiftUI and Combine

### Build Commands
```bash
# Build for watchOS simulator
xcodebuild -scheme TapTapTimeWatchApp -destination 'platform=watchOS Simulator,name=Apple Watch Series 9 (45mm)' build

# Run tests
xcodebuild -scheme TapTapTimeWatchApp -destination 'platform=watchOS Simulator,name=Apple Watch Series 9 (45mm)' test

# Build for device
xcodebuild -scheme TapTapTimeWatchApp -destination generic/platform=watchOS build
```

### Code Quality
- SwiftLint with basic rules (force unwrap, trailing whitespace)
- Build setting: `OTHER_SWIFT_FLAGS = -enable-bare-slash-regex off`
- Release optimization: `-Osize` for watchOS size constraints

## Key Implementation Details

### Motion Detection Algorithm
- Sample rate: 100Hz (fallback 50Hz)
- Impulse detection: `max(window) - baseline >= threshold`
- Stability gate: Rolling standard deviation < 0.15g over 400ms
- Sensitivity thresholds: Low (2.6g), Med (2.2g), High (1.8g)

### Performance Requirements
- Bump detection latency: ≤100ms
- Battery usage: ≤5% over 10 minutes armed/solving
- UI update rate: 12Hz for smooth timer display

### Critical Constants
Located in `Constants.swift`:
- Motion sampling: 100Hz with 0.6s refractory period
- Stability window: 400ms with 250ms baseline
- Guard periods: 1.0s start-stop guard
- History limit: 50 solves maximum

## Testing Strategy

### Unit Tests (Required)
- `RingBufferTests`: Circular buffer correctness
- `BumpDetectorTests`: Motion algorithm validation with synthetic data
- `TimerAccuracyTests`: Timing precision within ±5ms
- `SolveStoreTests`: Persistence and JSON serialization

### Manual QA Checklist
- Latency perceived as immediate (<0.1s)
- Haptic feedback timing and intensity
- History persistence across app launches
- Navigation button disable logic during active states
- Battery consumption validation

## Implementation Milestones

1. **Skeleton & State**: Project structure, AppState, SolveTimer, basic MainView
2. **Motion & Detection**: MotionService, RingBuffer, BumpDetector integration
3. **Persistence & Views**: SolveStore, HistoryView, SettingsView with @AppStorage
4. **Runtime & Polish**: RuntimeKeeper, haptics, error handling, navigation logic
5. **Tests & Tuning**: Unit tests, CSV replay harness, threshold calibration

## Privacy & Permissions

- Requires motion data access with usage description: "Used to detect wrist bumps to start/stop the timer"
- Uses WKExtendedRuntimeSession during Armed/Solving states
- No network access or external data sharing