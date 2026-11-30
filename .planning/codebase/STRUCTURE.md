---
last_mapped_commit: 2c6c792099df20c29938a484e08f27f6ab1c74c6
last_mapped_at: 2026-11-30
---
# Codebase Structure

**Analysis Date:** 2026-11-30

## Directory Layout

```text
remindian/
├── Obsync/                         # Swift app source
│   ├── Models/                     # Codable domain/config/state types
│   ├── Protocols/                  # Source and destination ports
│   ├── Services/                   # Coordination and infrastructure
│   │   ├── Sources/                # Markdown/task source adapters
│   │   └── Destinations/            # External destination adapters
│   ├── Views/                      # SwiftUI screens and panels
│   └── Assets.xcassets/            # Icons and integration artwork
├── RemindianTests/                 # XCTest coverage
├── ObsidianRemindersSync.xcodeproj/ # Xcode project/workspace
├── scripts/                        # Release/packaging helpers
├── screenshots/                    # README/release imagery
└── .planning/codebase/             # Mapper reference documents
```

## Directory Purposes

**`Obsync/Models/`:**
- Purpose: Shared task, profile, configuration, persistence and logging models.
- Contains: `SyncTask.swift`, `SyncConfiguration.swift`, `SyncState.swift`, `ProfileStore.swift`, `SyncLog.swift`.
- Key files: `Obsync/Models/SyncTask.swift`, `Obsync/Models/SyncConfiguration.swift`.

**`Obsync/Services/`:**
- Purpose: Application coordination, parsing, OS integration, persistence and operational support.
- Contains: `SyncManager.swift`, `SyncEngine.swift`, `ObsidianService.swift`, `FileWatcherService.swift`, `FileBackupService.swift`, `NotificationService.swift`.
- Key files: `Obsync/Services/SyncManager.swift`, `Obsync/Services/SyncEngine.swift`.

**`Obsync/Services/Sources/`:**
- Purpose: Implement task discovery and surgical writeback for supported Markdown/task formats.
- Contains: `ObsidianTasksSource.swift`, `TaskNotesSource.swift`, `GenericMarkdownSource.swift` and parser helpers.

**`Obsync/Services/Destinations/`:**
- Purpose: Implement destination authorization, reads, writes and list operations.
- Contains: `RemindersDestination.swift`, `Things3Destination.swift`, `TodoistDestination.swift`, `TickTickDestination.swift`, `LinearDestination.swift`, `AsanaDestination.swift`, `CalendarFeedDestination.swift`.

**`Obsync/Views/`:**
- Purpose: SwiftUI presentation layer.
- Contains: `ContentView.swift`, `MenuBarView.swift`, `SettingsView.swift`, `OnboardingView.swift`, `PinnedTasksView.swift`, preview/health/history/about screens.

**`RemindianTests/`:**
- Purpose: XCTest unit and regression coverage for parsers, persistence, sync behavior, integrations and safety guards.
- Contains: `SyncHealthTests.swift`, `PersistenceTests.swift`, `TaskParserTests.swift`, `SecurityHardeningTests.swift` and many focused regression suites.

## Key File Locations

**Entry Points:**
- `Obsync/ObsyncApp.swift`: `@main` SwiftUI app, app delegate, scenes and lifecycle.
- `Obsync/Services/SyncManager.swift`: runtime coordination entry point for sync actions.

**Configuration:**
- `Obsync/Models/SyncConfiguration.swift`: user-facing sync settings and Codable defaults.
- `Obsync/Models/ProfileStore.swift`: profile collection and active-profile persistence.
- `Obsync/Remindian.entitlements`: sandbox and capability declarations.
- `Obsync/Info.plist`: application metadata and permissions.

**Core Logic:**
- `Obsync/Services/SyncEngine.swift`: reconciliation algorithm.
- `Obsync/Models/SyncTask.swift`: canonical task representation and parsing helpers.
- `Obsync/Protocols/TaskSource.swift`, `Obsync/Protocols/TaskDestination.swift`: extension contracts.

**Testing:**
- `RemindianTests/`: co-located-by-feature XCTest files; add tests beside the relevant domain/service behavior.

## Naming Conventions

**Files:**
- Use PascalCase Swift type names with `.swift`, e.g. `SyncEngine.swift`, `TaskNotesSource.swift`, and `SettingsView.swift`.
- Test files use the production subject plus `Tests.swift` or a regression-focused suffix, e.g. `SyncStateIndexTests.swift`.

**Directories:**
- Use PascalCase semantic groups: `Models`, `Protocols`, `Services`, `Views`; adapter subdirectories are plural `Sources` and `Destinations`.

## Where to Add New Code

**New Feature:**
- Primary code: Put domain behavior in `Obsync/Models/` or `Obsync/Services/`, then expose UI in `Obsync/Views/` and coordinate through `Obsync/Services/SyncManager.swift`.
- Tests: Add focused XCTest coverage in `RemindianTests/` using the feature/service name.

**New Component/Module:**
- Implementation: Add a protocol in `Obsync/Protocols/` when behavior is an extension seam; add concrete source/destination adapters under the matching `Obsync/Services/` subdirectory and register factories in `SyncManager.swift`.

**Utilities:**
- Shared helpers: `Obsync/Services/`; keep parser-specific helpers with their source adapter and reusable value types in `Obsync/Models/`.

## Special Directories

**`Obsync/Assets.xcassets/`:**
- Purpose: App icons, accent color and destination logos.
- Generated: No (Xcode-managed asset catalog).
- Committed: Yes.

**`dist/`:**
- Purpose: Distribution/build artifacts when present.
- Generated: Yes.
- Committed: Treat as release output; do not add application source here.

**`.planning/codebase/`:**
- Purpose: GSD-generated architecture, structure, quality and integration reference documents.
- Generated: Yes.
- Committed: Yes when planning artifacts are committed.

---

*Structure analysis: 2026-11-30*
