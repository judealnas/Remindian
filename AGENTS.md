# Project guidance

- Communicate efficiently and clearly; avoid ambiguous terms and unexplained jargon.
- When referencing research papers, provide links and prefer peer-reviewed sources, then arXiv preprints.
- Number suggested next-prompt options.
- Treat `remindian-core` as the effective main branch.
- Create phase branches as `gsd/phase-{phase}-{slug}` from `remindian-core`. Until that branch is published, use the local `remindian-core` ref; do not fall back to `origin/main` or push merely to satisfy a workflow's remote-base assumption.
- The generated codebase sections below describe the original macOS implementation. Consult `.planning/ROADMAP.md` and `.planning/REQUIREMENTS.md` for the approved portability work.

<!-- GSD:project-start source:PROJECT.md -->

## Project

**Remindian Core**

Remindian syncs tasks between an Obsidian vault and external task services. This project will make its macOS dependencies optional so people can run the same sync engine from the macOS app, a native Windows or Linux command line, or a Linux container.

**Core Value:** A task edited in the vault or completed in TickTick reaches its existing counterpart reliably, including after restart or a change of host.

### Constraints

- Require native Windows operation without WSL. Docker runs the Linux executable.
- Require a readable and writable vault for profiles that write back. In HTTP mode the mount and plugin API must identify the same vault. Persist profile state in the container deployment.
- Keep source identity separate from host paths. For TaskNotes, prefer a unique stable ID when present and otherwise use the normalized, case-preserving vault-relative path. Retain existing destination mappings when adopting an ID. [TaskNotes v5 migration guide](https://tasknotes.dev/obsidian/migration-v4-to-v5/#stable-task-ids)
- Preserve Obsidian Tasks checkbox mappings and base profile configuration semantics. Keep Apple-specific integrations available on macOS.

<!-- GSD:project-end -->

<!-- GSD:stack-start source:codebase/STACK.md -->

## Technology Stack

## Languages

- Swift 5.0 - Native macOS application, models, services, destinations, sources, and SwiftUI views in `Obsync/`.
- Shell (POSIX sh) - Homebrew cask publication helper in `scripts/update-casks.sh`.
- XML property lists - Xcode metadata and entitlements in `Obsync/Info.plist` and `Obsync/Remindian.entitlements`.

## Runtime

- macOS 13.0+ - Declared by `ObsidianRemindersSync.xcodeproj/project.pbxproj` and documented in `README.md`.
- Xcode project build settings - No Swift Package Manager manifest or third-party package dependency detected.
- Lockfile: Not applicable.

## Frameworks

- SwiftUI - Menu-bar application UI and settings in `Obsync/Views/` and `Obsync/ObsyncApp.swift`.
- Foundation / Combine - Persistence, file/network APIs, observable state, and async workflows throughout `Obsync/`.
- EventKit - Apple Reminders access in `Obsync/Services/RemindersService.swift` and `Obsync/Services/Destinations/RemindersDestination.swift`.
- AppKit / AppleScript - macOS integration, Things 3 automation, windows, and global hotkeys in `Obsync/Services/Destinations/Things3Destination.swift` and `Obsync/Services/HotKeyService.swift`.
- Xcode XCTest - Unit and regression tests in `RemindianTests/`.
- Xcode project (`ObsidianRemindersSync.xcodeproj`) - Application and unit-test targets; universal macOS binary settings are documented in `README.md`.

## Key Dependencies

- Apple SDKs (SwiftUI, Foundation, EventKit, AppKit, Security, UserNotifications, AppIntents, ServiceManagement, Carbon) - Native UI, reminders, notifications, secure callbacks, login items, shortcuts, and hotkeys; imported by files under `Obsync/`.
- URLSession - REST, GraphQL, local TaskNotes HTTP, OAuth, and GitHub release requests in `Obsync/Services/`.
- No external Swift packages detected.
- JSON/Codable and local files - Configuration, profiles, sync state, backups, logs, and calendar-feed output in `Obsync/Models/` and `Obsync/Services/`.

## Configuration

- User configuration is persisted locally as JSON and `UserDefaults` through `Obsync/Models/SyncConfiguration.swift`, `Obsync/Models/ProfileStore.swift`, and `Obsync/Services/SyncManager.swift`.
- Vault access uses user-selected security-scoped bookmarks; destination credentials are entered in the UI and persisted with configuration.
- `ObsidianRemindersSync.xcodeproj/project.pbxproj` - targets, deployment target, Swift version, bundle identifiers, entitlements, and build settings.
- `Obsync/Info.plist` - bundle metadata, URL scheme, permissions, and version (`5.6.0`, build `24`).
- `Obsync/Remindian.entitlements` - sandbox, file bookmarks, network, calendars, Apple Events, and Things 3 automation permissions.

## Platform Requirements

- macOS 13.0+ and Xcode 15.0+, per `README.md`; access to Apple Reminders/Things 3 requires the corresponding macOS permissions and applications.
- Signed or downloaded universal macOS app; Homebrew cask publication is supported by `scripts/update-casks.sh` and the README’s `santofer/tap/remindian` distribution path.

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

## Naming Patterns

- Swift files use PascalCase matching the primary type, such as `Obsync/Services/SyncEngine.swift`, `Obsync/Models/SyncTask.swift`, and `RemindianTests/QuickAddParserTests.swift`.
- Functions and methods use lowerCamelCase; test methods use `test_` followed by a descriptive snake_case phrase, for example `test_recurrence_englishIntervals()` in `RemindianTests/QuickAddParserTests.swift`.
- Stored properties and local values use lowerCamelCase (`dueDate`, `targetList`, `working`). Constants are also lowerCamelCase, commonly declared as `private static let` in `Obsync/Services/QuickAddParser.swift`.
- Structs, classes, enums, and protocols use PascalCase. Nested enums group domain choices (`SyncTask.Priority` in `Obsync/Models/SyncTask.swift`); protocol abstractions live in `Obsync/Protocols/`.

## Code Style

- Swift source uses four-space indentation, braces on the declaration line, trailing commas in multiline argument lists, and one type per file in most cases. No repository formatter configuration was detected.
- No committed SwiftLint or SwiftFormat configuration was detected. `Obsync/Models/SyncTask.swift` contains a narrowly scoped `swiftlint:disable:next force_try` comment, indicating lint-aware exceptions may be used when needed.

## Import Organization

- No custom Swift module/path aliases were detected. Tests access the app through the `Remindian` module in `RemindianTests/*.swift`.

## Error Handling

- Protocol operations expose `throws` and `async throws` (`Obsync/Protocols/TaskDestination.swift` and `Obsync/Protocols/TaskSource.swift`). Service-specific failures use `LocalizedError` enums, such as `AsanaError` and `CalendarFeedError` in `Obsync/Services/Destinations/`.
- Parsing and pure transformations commonly return optionals for absence (`QuickAddParser.parse` and `extractRecurrence` in `Obsync/Services/QuickAddParser.swift`). Programmer-invalid regular expressions use `try!` with an explanatory comment in `Obsync/Models/SyncTask.swift`.

## Logging

- Use `debugLog()` for diagnostic logging as prescribed by `CONTRIBUTING.md`; audit/history concerns belong in the dedicated logging services. Avoid introducing ad hoc logging in domain parsing code.

## Comments

- Comments explain domain rules, compatibility behavior, safety constraints, performance choices, and regression history. Examples include recurrence normalization in `Obsync/Services/QuickAddParser.swift` and regex caching rationale in `Obsync/Models/SyncTask.swift`.
- Swift documentation comments (`///`) are used for public/internal domain APIs and non-obvious behavior. Add them for parsing rules, sync safety, compatibility decoding, and protocol contracts; ordinary straightforward code generally relies on naming.

## Function Design

## Module Design

<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

## System Overview

```text

```

## Component Responsibilities

| Component | Responsibility | File |
|-----------|----------------|------|
| App shell | Creates SwiftUI scenes, menu bar, settings, URL callback handling, and lifecycle setup | `Obsync/ObsyncApp.swift` |
| Coordinator | Owns published UI state, active profile/configuration, source/destination factories, timers and sync orchestration | `Obsync/Services/SyncManager.swift` |
| Sync engine | Compares source and destination tasks, applies filtering, creates/updates/deletes, handles writeback, conflicts, backups and state | `Obsync/Services/SyncEngine.swift` |
| Unified domain model | Carries task identity, metadata, source tracking and destination identifiers | `Obsync/Models/SyncTask.swift` |
| Source contract | Defines scan, stable ID, surgical edits and new-task operations | `Obsync/Protocols/TaskSource.swift` |
| Destination contract | Defines authorization, fetch, CRUD, metadata and list operations | `Obsync/Protocols/TaskDestination.swift` |
| Persistence/configuration | Stores profiles, sync mappings, logs and user preferences | `Obsync/Models/ProfileStore.swift`, `Obsync/Models/SyncConfiguration.swift`, `Obsync/Models/SyncState.swift`, `Obsync/Models/SyncLog.swift` |
| Source adapters | Parse and surgically update Obsidian Tasks, TaskNotes and generic Markdown | `Obsync/Services/Sources/` |
| Destination adapters | Bridge Apple Reminders, Things, Todoist, TickTick, Linear, Asana and calendar feeds | `Obsync/Services/Destinations/` |

## Pattern Overview

- `SyncManager` is a `@MainActor` singleton and `ObservableObject`; views consume it through `environmentObject`.
- `TaskSource` and `TaskDestination` isolate format/service-specific behavior from `SyncEngine`.
- `SyncTask` is the canonical cross-system representation; `SyncState` persists stable mappings between source IDs and destination IDs.
- Configuration is profile-aware and Codable; the active profile is mirrored into the coordinator's `config` for existing bindings.

## Layers

- Purpose: Menus, settings, onboarding, preview, health, history and pinned-task UI.
- Location: `Obsync/Views/`
- Contains: SwiftUI views and view-local presentation state.
- Depends on: `SyncManager`, models and services.
- Used by: `Obsync/ObsyncApp.swift` scenes.
- Purpose: Lifecycle, timers, profile switching, permission requests, agenda refresh, and dispatching sync work.
- Location: `Obsync/Services/SyncManager.swift`
- Contains: Main-actor observable state and source/destination factories.
- Depends on: configuration, adapters, `SyncEngine`, watchers and notifications.
- Used by: app delegate and all primary views.
- Purpose: Normalize tasks and reconcile source truth with destination state.
- Location: `Obsync/Models/`, `Obsync/Services/SyncEngine.swift`
- Contains: `SyncTask`, filters, matching, conflict choices, sync results and persistence seams.
- Depends on: source/destination protocols and backup/state services.
- Used by: `SyncManager` and tests.
- Purpose: Parse files, call external APIs/frameworks, watch files, back up files, and provide OS integration.
- Location: `Obsync/Services/`, `Obsync/Services/Sources/`, `Obsync/Services/Destinations/`
- Contains: EventKit, REST, OAuth, AppleScript/URL, filesystem and notification integrations.
- Depends on: Foundation, EventKit and configuration.
- Used by: protocol factories and coordinator.

## Data Flow

### Primary Request Path

### File-Watcher Flow

## Key Abstractions

- Purpose: Stable extension points for adding a source or destination without changing reconciliation logic.
- Examples: `Obsync/Services/Sources/ObsidianTasksSource.swift`, `Obsync/Services/Destinations/TodoistDestination.swift`.
- Pattern: Protocol ports with concrete adapters selected by factories in `SyncManager`.
- Purpose: Canonical task DTO and source/destination identity carrier.
- Examples: `Obsync/Models/SyncTask.swift`, `Obsync/Models/SyncState.swift`.
- Pattern: Codable value model with optional source and destination metadata.

## Entry Points

- Location: `Obsync/ObsyncApp.swift`
- Triggers: macOS launch and menu-bar interaction.
- Responsibilities: Instantiate app delegate/coordinator, expose window/settings/menu-bar scenes, route OAuth URLs.
- Location: `Obsync/Services/SyncManager.swift`
- Triggers: UI actions, timers, launch, file watcher and shortcuts.
- Responsibilities: Select active profile, manage permissions and invoke synchronization.

## Architectural Constraints

- **Threading:** SwiftUI coordination is `@MainActor`; sync work is asynchronous and guarded by an `NSLock` in `SyncEngine` to prevent concurrent operations.
- **Global state:** `SyncManager.shared`, service singletons such as `FileBackupService.shared` and `OAuthCallbackHandler.shared` are process-wide.
- **Circular imports:** No module-level cycle is evident; adapters depend on protocols/models, while the coordinator depends on adapters.
- **Source authority:** Obsidian/source task content is the source of truth; destination updates and opt-in writeback follow explicit configuration.

## Anti-Patterns

### Bypassing the adapter protocols

### Mutating source text by reconstruction

## Error Handling

- Validate configuration and vault access before reconciliation.
- Use dry-run/preview and deletion limits before irreversible destination changes.
- Back up files before source writeback and retain sync diagnostics in `SyncLog`.

## Cross-Cutting Concerns

<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `$gsd-fast` for a trivial task inline, with no subagents and no PLAN.md
- `$gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `$gsd-debug` for investigation and bug fixing
- `$gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `$gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
