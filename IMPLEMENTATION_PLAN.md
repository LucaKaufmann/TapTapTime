# TapTapTime Implementation Plan

## Project Overview

TapTapTime is a watchOS-only Rubik's cube timer that uses wrist bump detection to start/stop timing. This plan details the implementation phases for building the complete app from scratch.

## Best Practices Integration

Based on 2024 watchOS development best practices:

### Architecture Principles
- **Single Shared CMMotionManager**: Create one instance for the entire app lifecycle
- **WKExtendedRuntimeSession**: Use `.selfCare` policy for background operation during Armed/Solving states
- **SwiftUI + Combine**: Modern reactive UI with minimal view updates
- **Swift Testing**: Use new Swift Testing framework alongside XCTest for comprehensive coverage
- **Battery Optimization**: Minimize motion recording duration, use efficient O(1) algorithms

### Performance Targets
- **Latency**: ≤100ms bump detection response time
- **Battery**: ≤5% usage over 10 minutes of active use
- **Accuracy**: Timer precision within ±5ms
- **Reliability**: <1 false trigger per 5 minutes when armed

## Implementation Phases

### Phase 1: Project Foundation & Core State (Day 1)

**Objective**: Establish project structure, core state management, and basic UI shell

#### 1.1 Xcode Project Setup
- [ ] Create new watchOS app project in Xcode
- [ ] Configure project settings:
  - Target: watchOS 11, minimum watchOS 10
  - Swift 5.10+, SwiftUI framework
  - Build setting: `OTHER_SWIFT_FLAGS = -enable-bare-slash-regex off`
  - Release optimization: `-Osize`
- [ ] Add required capabilities and permissions:
  - Motion usage description in Info.plist
  - WKExtendedRuntimeSession entitlement
- [ ] Create folder structure matching specification:
  ```
  TapTapTimeWatchApp/
  ├── App/
  ├── UI/
  ├── Motion/
  ├── Timer/
  ├── Storage/
  ├── Runtime/
  └── Resources/
  ```

#### 1.2 Constants & Models
- [ ] Create `Constants.swift` with motion detection parameters
- [ ] Define `TimerStatus` enum (idle, armed, solving)
- [ ] Create `Solve` model with Codable conformance
- [ ] Add `Sensitivity` enum for settings

#### 1.3 Core State Management
- [ ] Implement `AppState` as @MainActor ObservableObject
- [ ] Add @Published properties for status, history, display
- [ ] Add @AppStorage properties for settings persistence
- [ ] Wire up basic reactive data flow

#### 1.4 Basic Timer Logic
- [ ] Implement `SolveTimer` class with ObservableObject
- [ ] Add monotonic timing using DispatchTime
- [ ] Create time formatting functions (MM:SS.hh)
- [ ] Implement timer display updates at 12Hz
- [ ] Add arm(), cancel(), start(), stop() methods

#### 1.5 Main UI Shell
- [ ] Create `MainView` with timer display
- [ ] Add status chip and primary button
- [ ] Implement navigation toolbar with History/Settings buttons
- [ ] Add Digital Crown disabling (.focusable(false), .scrollDisabled(true))
- [ ] Wire state changes to UI updates

**Deliverables**: 
- Working Xcode project that builds successfully
- Basic timer UI that can be armed/cancelled manually
- State management foundation ready for motion integration

### Phase 2: Motion Detection System (Day 2)

**Objective**: Implement sophisticated motion detection with battery-optimized algorithms

#### 2.1 Motion Service Foundation
- [ ] Create `MotionService` protocol and implementation
- [ ] Set up single shared CMMotionManager instance
- [ ] Implement AsyncStream<CMAcceleration> for data flow
- [ ] Add start/stop methods with configurable sample rate (100Hz/50Hz fallback)
- [ ] Implement proper error handling for motion unavailable/denied

#### 2.2 Efficient Ring Buffer
- [ ] Implement generic `RingBuffer<T>` struct
- [ ] Add lock-free circular buffer operations
- [ ] Implement `append(_:)` with O(1) complexity
- [ ] Add `recentValues(count:)` and `forEach(_:)` methods
- [ ] Optimize for high-frequency motion data (100Hz)

#### 2.3 Advanced Bump Detection
- [ ] Create `BumpDetectorConfig` struct with sensitivity parameters
- [ ] Implement `BumpDetector` with protocol abstraction
- [ ] Add efficient norm calculation: `sqrt(ax² + ay² + az²)`
- [ ] Implement O(1) rolling mean baseline calculation
- [ ] Create O(1) sliding-window standard deviation for stability check
- [ ] Add impulse detection algorithm with peak analysis
- [ ] Implement refractory period and guard timing
- [ ] Add `update(config:)` for live sensitivity changes

#### 2.4 State Machine Integration
- [ ] Wire motion detection to AppState
- [ ] Implement state transitions: Idle ↔ Armed ↔ Solving
- [ ] Add pre-start stability gate (400ms, <0.15g stddev)
- [ ] Implement start-stop guard (1.0s minimum)
- [ ] Add automatic timeout handling (15 minutes)

#### 2.5 Haptic Feedback System
- [ ] Implement haptic patterns:
  - Arm: `.click`
  - Start: `.success`
  - Stop: `.failure` or `.directionDown` heavy
- [ ] Add haptics enable/disable via settings
- [ ] Wire haptics to state transitions

**Deliverables**:
- Fully functional motion detection system
- Accurate bump detection with configurable sensitivity
- Battery-optimized algorithms with O(1) operations
- Haptic feedback integrated with state changes

### Phase 3: Data Persistence & UI Views (Day 3)

**Objective**: Complete UI implementation and local data storage

#### 3.1 Solve Storage System
- [ ] Implement `SolveStore` protocol and class
- [ ] Create JSON file persistence in Application Support directory
- [ ] Add bounded list management (50 solve maximum)
- [ ] Implement atomic write operations with error handling
- [ ] Add solve append with automatic list trimming
- [ ] Create load/save with proper error recovery

#### 3.2 History View Implementation
- [ ] Create `HistoryView` with SwiftUI List
- [ ] Display solves in reverse chronological order (newest first)
- [ ] Format solve display: time + date/time subcaption
- [ ] Implement read-only list (no editing/deletion)
- [ ] Add empty state handling
- [ ] Optimize for watchOS list performance

#### 3.3 Settings View Implementation
- [ ] Create `SettingsView` with @AppStorage bindings
- [ ] Add sensitivity segmented control (Low/Med/High)
- [ ] Implement haptics toggle switch
- [ ] Wire live sensitivity updates to BumpDetector
- [ ] Add immediate settings persistence
- [ ] Follow watchOS UI guidelines for settings

#### 3.4 Navigation System Enhancement
- [ ] Implement toolbar button disable logic
- [ ] Disable History/Settings buttons when status is armed/solving
- [ ] Add visual dimming for disabled buttons
- [ ] Ensure navigation state consistency
- [ ] Test navigation flow thoroughly

**Deliverables**:
- Complete UI with all three main views
- Persistent solve history with JSON storage
- Functional settings with live updates
- Proper navigation state management

### Phase 4: Runtime Management & Polish (Day 4)

**Objective**: Implement background runtime and production-ready features

#### 4.1 Extended Runtime Session
- [ ] Create `RuntimeKeeper` class with WKExtendedRuntimeSessionDelegate
- [ ] Implement session lifecycle management
- [ ] Use `.selfCare` scheduling policy as specified
- [ ] Add `ensureActive()` for Armed/Solving states
- [ ] Implement `endIfIdle()` for Idle state
- [ ] Handle session invalidation gracefully
- [ ] Add automatic recovery from unexpected session end

#### 4.2 App Lifecycle Integration
- [ ] Wire runtime management to state transitions
- [ ] Start MotionService when entering Armed/Solving
- [ ] Stop MotionService when returning to Idle
- [ ] Handle app backgrounding during solving state
- [ ] Implement state reconciliation on app resume
- [ ] Add partial solve saving on unexpected termination

#### 4.3 Error Handling & User Feedback
- [ ] Implement non-blocking toast notifications
- [ ] Add storage error handling ("Couldn't save history")
- [ ] Handle motion permission denied state
- [ ] Show inline messages for motion unavailable
- [ ] Ensure app continues running despite non-critical errors
- [ ] Add logging for debugging (local only)

#### 4.4 Polish & Optimization
- [ ] Fine-tune haptic timing and intensity
- [ ] Optimize UI update frequency (12Hz for smooth display)
- [ ] Implement proper Dynamic Type support
- [ ] Add VoiceOver accessibility labels
- [ ] Optimize battery usage patterns
- [ ] Test and tune default sensitivity thresholds

**Deliverables**:
- Background runtime session management
- Production-ready error handling
- Polished user experience with accessibility
- Optimized performance and battery usage

### Phase 5: Testing & Validation (Day 5)

**Objective**: Comprehensive testing suite and validation against requirements

#### 5.1 Unit Test Implementation
- [ ] `RingBufferTests`:
  - Test append wrap-around behavior
  - Verify `recentValues` correctness
  - Test edge cases (empty, full, overflow)
- [ ] `BumpDetectorTests`:
  - Create synthetic motion data generators
  - Test rest noise filtering
  - Verify single impulse detection
  - Test refractory period enforcement
  - Validate start guard stability requirements
- [ ] `TimerAccuracyTests`:
  - Test duration calculation precision (±5ms)
  - Verify monotonic timing behavior
  - Test app lifecycle timing continuity
- [ ] `SolveStoreTests`:
  - Test bounded list management (50 solve limit)
  - Verify JSON serialization roundtrip
  - Test error handling for storage failures

#### 5.2 Integration Testing
- [ ] Create CSV motion file replay test helper
- [ ] Implement motion simulation framework
- [ ] Test complete user workflows:
  - Arm → bump → start → bump → stop → save
  - Settings changes with live sensitivity updates
  - History persistence across app restarts
- [ ] Test error scenarios and recovery

#### 5.3 Performance & Quality Validation
- [ ] Validate latency requirements (≤100ms bump response)
- [ ] Test battery usage over 10-minute sessions
- [ ] Verify timer accuracy within ±5ms
- [ ] Test false trigger rates in Armed state
- [ ] Validate haptic feedback timing and patterns

#### 5.4 Manual QA & Device Testing
- [ ] Deploy to physical Apple Watch for real-world testing
- [ ] Execute complete manual QA checklist:
  - Immediate latency perception
  - Correct haptic feedback
  - History persistence across launches
  - Navigation button disable logic
  - Battery consumption validation
- [ ] Test edge cases:
  - Unexpected app termination during solving
  - Motion permission changes
  - Storage write failures
  - Extended runtime session invalidation

#### 5.5 Code Quality & Documentation
- [ ] Run SwiftLint with configured rules
- [ ] Add comprehensive code documentation
- [ ] Create developer documentation for algorithms
- [ ] Verify all constants are properly externalized
- [ ] Final code review and cleanup

**Deliverables**:
- Complete test suite with high coverage
- Validated performance against all requirements
- Production-ready app ready for App Store submission
- Comprehensive documentation for maintenance

## AI Agent Implementation Guidelines

### Phase Dependencies
- **Phase 1**: Independent, can start immediately
- **Phase 2**: Depends on Phase 1 completion (AppState, basic UI)
- **Phase 3**: Depends on Phase 2 (motion integration needed for testing)
- **Phase 4**: Depends on Phase 3 (all core features must exist)
- **Phase 5**: Depends on Phase 4 (complete app needed for testing)

### Critical Success Factors
1. **Algorithm Efficiency**: O(1) operations for motion processing are mandatory
2. **Battery Optimization**: Continuous monitoring of resource usage
3. **State Machine Integrity**: Robust state transitions with error recovery
4. **Testing Rigor**: Comprehensive validation of timing and motion algorithms
5. **Platform Compliance**: Follow watchOS Human Interface Guidelines

### Risk Mitigation
- **Motion Detection Accuracy**: Extensive testing with synthetic data before device testing
- **Battery Life**: Continuous profiling and optimization throughout development
- **State Management**: Comprehensive unit tests for all state transitions
- **Platform Constraints**: Regular testing on physical hardware
- **Algorithm Performance**: Benchmark critical paths early and often

### Quality Gates
Each phase must pass validation before proceeding:
- **Code Quality**: SwiftLint passes, no force unwraps
- **Functionality**: All requirements implemented and tested
- **Performance**: Meets latency and battery targets
- **Testing**: Appropriate test coverage for phase scope
- **Documentation**: Clear code documentation for complex algorithms

This plan provides a systematic approach to building TapTapTime while incorporating modern watchOS development best practices and ensuring production-ready quality.