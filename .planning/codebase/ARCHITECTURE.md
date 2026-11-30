---
last_mapped_commit: 2c6c792099df20c29938a484e08f27f6ab1c74c6
last_mapped_at: 2026-11-30
---
<!-- refreshed: 2026-11-30 -->

# Architecture

**Analysis Date:** 2026-11-30

## System Overview

```text
┌─────────────────────────────────────────────────────────────┐
│ macOS SwiftUI application / menu-bar shell                  │
│ `Obsync/ObsyncApp.swift`, `Obsync/Views/`                   │
├──────────────────────┬──────────────────────┬───────────────┤
│ Settings and UI       │ App lifecycle        │ User actions  │
│ `Obsync/Views/`       │ `ObsyncApp.swift`    │ shortcuts/menu│
└──────────────┬───────┴──────────────┬───────┴───────┬───────┘
               ▼                      ▼               ▼
┌─────────────────────────────────────────────────────────────┐
│ Main coordinator and domain model                           │
│ `Obsync/Services/SyncManager.swift`                        │
│ `Obsync/Services/SyncEngine.swift`, `Obsync/Models/`        │
└──────────────┬──────────────────────────────┬───────────────┘
               ▼                              ▼
┌─────────────────────────────┐  ┌───────────────────────────┐
│ Task source adapters         │  │ Destination adapters       │
│ `Obsync/Services/Sources/`   │  │ `Obsync/Services/          │
│ `Obsync/Protocols/`          │  │ Destinations/`             │
└──────────────┬──────────────┘  └──────────────┬────────────┘
               ▼                              ▼
       Obsidian vault files              EventKit / HTTP / URL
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

**Overall:** SwiftUI MVVM-like presentation over protocol-based ports and adapters, with a centralized coordinator and synchronization engine.

**Key Characteristics:**
- `SyncManager` is a `@MainActor` singleton and `ObservableObject`; views consume it through `environmentObject`.
- `TaskSource` and `TaskDestination` isolate format/service-specific behavior from `SyncEngine`.
- `SyncTask` is the canonical cross-system representation; `SyncState` persists stable mappings between source IDs and destination IDs.
- Configuration is profile-aware and Codable; the active profile is mirrored into the coordinator's `config` for existing bindings.

## Layers

**Presentation:**
- Purpose: Menus, settings, onboarding, preview, health, history and pinned-task UI.
- Location: `Obsync/Views/`
- Contains: SwiftUI views and view-local presentation state.
- Depends on: `SyncManager`, models and services.
- Used by: `Obsync/ObsyncApp.swift` scenes.

**Application coordination:**
- Purpose: Lifecycle, timers, profile switching, permission requests, agenda refresh, and dispatching sync work.
- Location: `Obsync/Services/SyncManager.swift`
- Contains: Main-actor observable state and source/destination factories.
- Depends on: configuration, adapters, `SyncEngine`, watchers and notifications.
- Used by: app delegate and all primary views.

**Domain/synchronization:**
- Purpose: Normalize tasks and reconcile source truth with destination state.
- Location: `Obsync/Models/`, `Obsync/Services/SyncEngine.swift`
- Contains: `SyncTask`, filters, matching, conflict choices, sync results and persistence seams.
- Depends on: source/destination protocols and backup/state services.
- Used by: `SyncManager` and tests.

**Adapters and infrastructure:**
- Purpose: Parse files, call external APIs/frameworks, watch files, back up files, and provide OS integration.
- Location: `Obsync/Services/`, `Obsync/Services/Sources/`, `Obsync/Services/Destinations/`
- Contains: EventKit, REST, OAuth, AppleScript/URL, filesystem and notification integrations.
- Depends on: Foundation, EventKit and configuration.
- Used by: protocol factories and coordinator.

## Data Flow

### Primary Request Path

1. A menu, settings action, timer, watcher, or app launch invokes `SyncManager` (`Obsync/Services/SyncManager.swift`).
2. The manager creates/rebuilds a source and destination adapter from `SyncConfiguration` and invokes `SyncEngine.performSync` (`Obsync/Services/SyncEngine.swift`).
3. The source scans tasks (`Obsync/Services/Sources/ObsidianTasksSource.swift`, `TaskNotesSource.swift`, or `GenericMarkdownSource.swift`); the destination fetches mapped tasks.
4. The engine matches stable identities, applies filters and conflict rules, then performs destination CRUD and opt-in source writeback.
5. Backups, sync mappings and logs are persisted by `FileBackupService`, `SyncState` and `SyncLog`; the result is published back to SwiftUI.

### File-Watcher Flow

1. `FileWatcherService` observes configured vault changes.
2. `SyncManager` debounces/reloads and schedules a sync when auto-sync is enabled.
3. The same engine path runs, preserving source-line metadata through surgical edits.

**State Management:** User configuration and profile state are Codable files; sync mappings are persisted in Application Support or the configured vault `.remindian` location. Transient UI and operation state lives in `SyncManager` published properties.

## Key Abstractions

**TaskSource / TaskDestination:**
- Purpose: Stable extension points for adding a source or destination without changing reconciliation logic.
- Examples: `Obsync/Services/Sources/ObsidianTasksSource.swift`, `Obsync/Services/Destinations/TodoistDestination.swift`.
- Pattern: Protocol ports with concrete adapters selected by factories in `SyncManager`.

**SyncTask:**
- Purpose: Canonical task DTO and source/destination identity carrier.
- Examples: `Obsync/Models/SyncTask.swift`, `Obsync/Models/SyncState.swift`.
- Pattern: Codable value model with optional source and destination metadata.

## Entry Points

**SwiftUI application:**
- Location: `Obsync/ObsyncApp.swift`
- Triggers: macOS launch and menu-bar interaction.
- Responsibilities: Instantiate app delegate/coordinator, expose window/settings/menu-bar scenes, route OAuth URLs.

**Sync coordinator:**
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

**What happens:** Format or service-specific logic is placed in the engine or views.
**Why it's wrong:** It couples reconciliation/UI to one integration and defeats extension seams.
**Do this instead:** Add a `TaskSource` or `TaskDestination` implementation under `Obsync/Services/Sources/` or `Obsync/Services/Destinations/` and register it in `SyncManager` factories.

### Mutating source text by reconstruction

**What happens:** A whole Markdown file or task line is regenerated for a small metadata change.
**Why it's wrong:** It can destroy user formatting and unrelated metadata.
**Do this instead:** Use the surgical methods exposed by `TaskSource`, implemented through `ObsidianService` and the source adapter.

## Error Handling

**Strategy:** Throw from adapter and persistence boundaries; collect operation errors in `SyncEngine.SyncResult`; publish user-facing status/error state through `SyncManager`.

**Patterns:**
- Validate configuration and vault access before reconciliation.
- Use dry-run/preview and deletion limits before irreversible destination changes.
- Back up files before source writeback and retain sync diagnostics in `SyncLog`.

## Cross-Cutting Concerns

**Logging:** `Obsync/Services/AuditLog.swift` and `SyncLog` provide diagnostic and sync-history records.
**Validation:** Configuration and source parsers validate user-entered fields; engine preflight checks paths, filters and permissions.
**Authentication:** EventKit authorization handles Reminders; OAuth callback/token handling supports TickTick and API integrations (`Obsync/Services/OAuthCallbackHandler.swift`).

---

*Architecture analysis: 2026-11-30*
