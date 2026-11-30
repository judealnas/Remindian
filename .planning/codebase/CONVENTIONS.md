---
last_mapped_commit: 2c6c792099df20c29938a484e08f27f6ab1c74c6
last_mapped_at: 2026-11-30
---
# Coding Conventions

**Analysis Date:** 2026-11-30

## Naming Patterns

**Files:**
- Swift files use PascalCase matching the primary type, such as `Obsync/Services/SyncEngine.swift`, `Obsync/Models/SyncTask.swift`, and `RemindianTests/QuickAddParserTests.swift`.

**Functions:**
- Functions and methods use lowerCamelCase; test methods use `test_` followed by a descriptive snake_case phrase, for example `test_recurrence_englishIntervals()` in `RemindianTests/QuickAddParserTests.swift`.

**Variables:**
- Stored properties and local values use lowerCamelCase (`dueDate`, `targetList`, `working`). Constants are also lowerCamelCase, commonly declared as `private static let` in `Obsync/Services/QuickAddParser.swift`.

**Types:**
- Structs, classes, enums, and protocols use PascalCase. Nested enums group domain choices (`SyncTask.Priority` in `Obsync/Models/SyncTask.swift`); protocol abstractions live in `Obsync/Protocols/`.

## Code Style

**Formatting:**
- Swift source uses four-space indentation, braces on the declaration line, trailing commas in multiline argument lists, and one type per file in most cases. No repository formatter configuration was detected.

**Linting:**
- No committed SwiftLint or SwiftFormat configuration was detected. `Obsync/Models/SyncTask.swift` contains a narrowly scoped `swiftlint:disable:next force_try` comment, indicating lint-aware exceptions may be used when needed.

## Import Organization

**Order:**
1. Apple/Foundation frameworks (`Foundation`, `EventKit`, `SwiftUI`, etc.)
2. Test framework (`XCTest`)
3. Testable product import (`@testable import Remindian`)

**Path Aliases:**
- No custom Swift module/path aliases were detected. Tests access the app through the `Remindian` module in `RemindianTests/*.swift`.

## Error Handling

**Patterns:**
- Protocol operations expose `throws` and `async throws` (`Obsync/Protocols/TaskDestination.swift` and `Obsync/Protocols/TaskSource.swift`). Service-specific failures use `LocalizedError` enums, such as `AsanaError` and `CalendarFeedError` in `Obsync/Services/Destinations/`.
- Parsing and pure transformations commonly return optionals for absence (`QuickAddParser.parse` and `extractRecurrence` in `Obsync/Services/QuickAddParser.swift`). Programmer-invalid regular expressions use `try!` with an explanatory comment in `Obsync/Models/SyncTask.swift`.

## Logging

**Framework:** `debugLog()` and project logging services (`Obsync/Services/AuditLog.swift`, `Obsync/Services/SyncLog.swift`)

**Patterns:**
- Use `debugLog()` for diagnostic logging as prescribed by `CONTRIBUTING.md`; audit/history concerns belong in the dedicated logging services. Avoid introducing ad hoc logging in domain parsing code.

## Comments

**When to Comment:**
- Comments explain domain rules, compatibility behavior, safety constraints, performance choices, and regression history. Examples include recurrence normalization in `Obsync/Services/QuickAddParser.swift` and regex caching rationale in `Obsync/Models/SyncTask.swift`.

**JSDoc/TSDoc:**
- Swift documentation comments (`///`) are used for public/internal domain APIs and non-obvious behavior. Add them for parsing rules, sync safety, compatibility decoding, and protocol contracts; ordinary straightforward code generally relies on naming.

## Function Design

**Size:** Keep orchestration in services and extract parsing, validation, and conversion helpers. `Obsync/Services/QuickAddParser.swift` separates `parse`, recurrence extraction, normalization, and rule construction.

**Parameters:** Prefer labeled parameters that communicate domain intent (`createTask(from:inList:config:)` in `Obsync/Protocols/TaskDestination.swift`). Use value types for task/config data and dependency protocols for external systems.

**Return Values:** Return domain values or optionals for expected absence; throw for I/O, authorization, and destination failures. Async destination operations use `async throws`, while source file operations use synchronous `throws` in `Obsync/Protocols/TaskSource.swift`.

## Module Design

**Exports:** Keep implementation details `private`; expose protocol requirements and narrow service APIs. Destination implementations conform to `TaskDestination`; source implementations conform to `TaskSource`.

**Barrel Files:** No barrel/export aggregation files were detected. Add new code beside its domain peers under `Obsync/Models`, `Obsync/Services`, `Obsync/Services/Sources`, `Obsync/Services/Destinations`, or `Obsync/Views`.

---

*Convention analysis: 2026-11-30*
