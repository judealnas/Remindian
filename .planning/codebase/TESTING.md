---
last_mapped_commit: 2c6c792099df20c29938a484e08f27f6ab1c74c6
last_mapped_at: 2026-11-30
---
# Testing Patterns

**Analysis Date:** 2026-11-30

## Test Framework

**Runner:**
- XCTest, configured through the `RemindianTests` target in `ObsidianRemindersSync.xcodeproj/project.pbxproj`.
- Config: `ObsidianRemindersSync.xcodeproj/project.pbxproj`; no separate `xctestplan`, Swift Package manifest, or standalone runner config was detected.

**Assertion Library:**
- XCTest assertions (`XCTAssertEqual`, `XCTAssertTrue`, `XCTAssertNil`, `XCTAssertThrowsError`, `XCTUnwrap`) imported from `XCTest`.

**Run Commands:**

```bash
xcodebuild test -project ObsidianRemindersSync.xcodeproj -scheme Remindian -destination 'platform=macOS'

# Open ObsidianRemindersSync.xcodeproj in Xcode and run the RemindianTests target for interactive/watch-style development.

```

## Test File Organization

**Location:**
- Tests are kept in the separate `RemindianTests/` directory and are compiled into the test target; they are not co-located with production files.

**Naming:**
- Files end in `Tests.swift`, usually naming the unit or behavior under test (`RemindianTests/AgendaBuilderTests.swift`, `RemindianTests/QuickAddParserTests.swift`). Regression suites identify the affected release/bug class (`RemindianTests/V5_9_0_RegressionTests.swift`, `RemindianTests/AgeFilterWritebackRegressionTests.swift`).

**Structure:**

```
RemindianTests/
├── *Tests.swift                 # XCTestCase suites
└── ...
Obsync/
├── Models/                      # value/configuration logic exercised by unit tests
├── Services/Sources/             # parser/source behavior
└── Services/Destinations/        # destination adapters and conversion behavior
```

## Test Structure

**Suite Organization:**

```swift
import XCTest
@testable import Remindian

final class QuickAddParserTests: XCTestCase {
    func test_priorityLevels() {
        XCTAssertEqual(QuickAddParser.parse("Ship it !!!").priority, .high)
    }
}
```

**Patterns:**
- Suites are `final class ...: XCTestCase`; methods are isolated, behavior-focused, and conventionally prefixed `test_`.
- Tests arrange small local values or private helper factories, then assert exact domain fields. `RemindianTests/SyncHealthTests.swift` groups cases with `// MARK:` sections and uses helper methods such as `healthyInput()` and `titles(_:)`.
- Time-dependent tests inject a reference date or calendar where the production API permits it (`RemindianTests/AgendaBuilderTests.swift`); tests that intentionally use the current clock document tolerant bounds (`RemindianTests/QuickAddParserTests.swift`).

## Mocking

**Framework:** XCTest only; no dedicated mocking library or generated mocks were detected.

**Patterns:**

```swift
var input = healthyInput()
input.globalFilter = "#task"
input.scannedTaskCount = 120
input.eligibleTaskCount = 0
let report = SyncHealth.evaluate(input)
XCTAssertEqual(report.criticalCount, 1)
```

**What to Mock:**
- Prefer plain value fixtures and protocol seams (`TaskSource` / `TaskDestination` in `Obsync/Protocols/TaskSource.swift` and `Obsync/Protocols/TaskDestination.swift`) for external systems. Keep tests for parsers, configuration, and health evaluation deterministic and side-effect free.

**What NOT to Mock:**
- Do not mock pure parsers or value transformations; test their actual output. Tests should not assume GUI behavior or main-thread startup behavior: `CLAUDE.md` explicitly notes that unit tests do not exercise the main thread or GUI.

## Fixtures and Factories

**Test Data:**

```swift
private func task(_ title: String, due: Int?) -> SyncTask { ... }
let input = healthyInput()
```

**Location:**
- Fixtures are generally private helper methods or inline values in each suite, not shared fixture files. Configuration round-trip payloads and synthetic task collections are defined in `RemindianTests/ConfigurationTests.swift` and related suites.

## Coverage

**Requirements:** No coverage target or enforced threshold was detected in repository configuration. The broad suite covers parsers, sync state/configuration, writeback regressions, destination adapters, security hardening, and vault cleanup through files under `RemindianTests/`.

**View Coverage:**

```bash
xcodebuild test -project ObsidianRemindersSync.xcodeproj -scheme Remindian -enableCodeCoverage YES -destination 'platform=macOS'
```

## Test Types

**Unit Tests:**
- Dominant test type: deterministic XCTest cases for models, parsers, configuration encoding/decoding, filtering, deduplication, recurrence, health reports, and writeback transformations (`RemindianTests/*.swift`).

**Integration Tests:**
- Selected suites exercise file backup/restore, vault cleanup, URI handling, OAuth callback parsing, and destination-specific behavior (`RemindianTests/FileBackupRestoreTests.swift`, `RemindianTests/VaultCleanupTests.swift`, `RemindianTests/TickTickOAuthServerTests.swift`). External authorization and live services are not assumed by the unit suite.

**E2E Tests:**
- No automated GUI/E2E framework was detected. Follow `CLAUDE.md` and `CONTRIBUTING.md`: startup, sync triggers, and windows require a real `/Applications/Remindian.app` and a real Obsidian vault before release.

## Common Patterns

**Async Testing:**

```swift
func test_something() async throws {
    let result = try await destination.fetchAllTasks()
    XCTAssertEqual(result.count, expected)
}
```

- Async production APIs are declared in `Obsync/Protocols/TaskDestination.swift`; use XCTest async tests and `try await` for adapter behavior when needed.

**Error Testing:**

```swift
XCTAssertThrowsError(try operation()) { error in
    XCTAssertEqual(error as? ExpectedError, .someCase)
}
```

- Error assertions should verify the typed domain error or meaningful `LocalizedError` content. Regression tests should reproduce the safety failure and assert the protective outcome, as in `RemindianTests/MassDeletionGuardTests.swift` and `RemindianTests/SafeModeTests.swift`.

---

*Testing analysis: 2026-11-30*
