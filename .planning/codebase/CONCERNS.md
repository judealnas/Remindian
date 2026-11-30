---
last_mapped_commit: 2c6c792099df20c29938a484e08f27f6ab1c74c6
last_mapped_at: 2026-11-30
---
# Codebase Concerns

**Analysis Date:** 2026-11-30

## Tech Debt

**Oversized coordination and parsing modules:**
- Issue: Several production files combine orchestration, persistence, reconciliation, parsing, and UI-adjacent behavior. `Obsync/Services/ObsidianService.swift` (1,795 lines), `Obsync/Services/SyncEngine.swift` (1,737 lines), `Obsync/Services/SyncManager.swift` (1,590 lines), `Obsync/Views/SettingsView.swift` (1,776 lines), and `Obsync/Services/Sources/TaskNotesSource.swift` (1,309 lines) are high-change surfaces.
- Files: `Obsync/Services/ObsidianService.swift`, `Obsync/Services/SyncEngine.swift`, `Obsync/Services/SyncManager.swift`, `Obsync/Views/SettingsView.swift`, `Obsync/Services/Sources/TaskNotesSource.swift`
- Impact: Changes cross multiple responsibilities and are difficult to review or isolate; regressions can affect scan, writeback, state, and UI flows together.
- Fix approach: Extract stable seams around vault scanning, surgical writeback, sync reconciliation, configuration persistence, and view sections, preserving the existing protocols and test seams.

**Duplicated persistence and migration paths:**
- Issue: `SyncManager` persists both profile data and a legacy active `config.json` backstop, while `ProfileStore` and `SyncConfiguration` each own persistence/decoding behavior. This creates multiple sources of truth and migration-sensitive ordering.
- Files: `Obsync/Services/SyncManager.swift`, `Obsync/Models/ProfileStore.swift`, `Obsync/Models/SyncConfiguration.swift`
- Impact: A partial save or migration failure can leave profiles and the active configuration diverged; future settings changes must preserve several formats.
- Fix approach: Define one transactional persistence boundary, version migrations explicitly, and make the legacy file a read-only migration input or a clearly generated projection.

## Known Bugs

**Silent scan and maintenance failures:**
- Symptoms: Some scan, log, cleanup, duplicate-removal, and vault-cleanup operations convert thrown errors into empty arrays, `false`, or ignored results. Source inspection shows the failure is not always surfaced to the caller.
- Files: `Obsync/Services/SyncManager.swift`, `Obsync/Services/Sources/TaskNotesSource.swift`, `Obsync/Services/AuditLog.swift`, `Obsync/Services/FileBackupService.swift`
- Trigger: File permissions, unavailable vaults, malformed files, or failed filesystem operations.
- Workaround: Review the sync log and run the health check; no runtime reproduction was performed for this mapping.

## Security Considerations

**Security-scoped bookmark lifecycle:**
- Risk: Vault and TaskNotes executable access is reconstructed from `UserDefaults` bookmark blobs. Stale, missing, or failed bookmark resolution can silently fall back to readability checks or temporary access, and the path is also stored as configuration state.
- Files: `Obsync/Services/SyncManager.swift`, `Obsync/Services/Sources/TaskNotesSource.swift`, `Obsync/Models/SyncConfiguration.swift`
- Current mitigation: Bookmark resolution checks stale state, logs failures, and the UI can prompt for vault selection; file writes use `SecureFile` in sync-state persistence.
- Recommendations: Centralize bookmark resolution, make access failures explicit before sync/writeback, validate resolved URLs against the selected vault, and test stale/revoked bookmark transitions.

**External updater trust boundary:**
- Risk: Update checking fetches release metadata over the network and then presents update actions. Source inspection shows a timeout and error handling, but this audit did not verify signature or artifact-integrity enforcement.
- Files: `Obsync/Services/UpdaterService.swift`
- Current mitigation: Network request timeout and `do/catch` handling are present.
- Recommendations: Verify signed update artifacts or an authenticated release channel before installation; document the trust model and test malformed metadata.

## Performance Bottlenecks

**Repeated full-vault enumeration:**
- Problem: Full scans enumerate vault contents and parse Markdown/task files, while sync and cleanup paths can perform additional scans and reads.
- Files: `Obsync/Services/ObsidianService.swift`, `Obsync/Services/SyncManager.swift`, `Obsync/Services/Sources/TaskNotesSource.swift`
- Cause: Directory enumeration and parsing are performed on demand; the service also maintains file-change and writeback coordination state.
- Improvement path: Reuse watcher-backed indexes, bound scan scope before parsing, and measure scan duration/file counts in health diagnostics.

## Fragile Areas

**Concurrent file watcher and writeback coordination:**
- Files: `Obsync/Services/FileWatcherService.swift`, `Obsync/Services/ObsidianService.swift`, `Obsync/Services/SyncEngine.swift`
- Why fragile: The design relies on registering self-modifications and comparing file attributes/hashes to distinguish app writes from external edits. Timing between watcher delivery, editor writes, and atomic replacement is inherently sensitive.
- Safe modification: Preserve the self-write registration and file-modification guards; add tests for rapid external edits, atomic replacement, rename/move, and watcher events arriving after a write.
- Test coverage: Regression tests exist for file-modification skipping and line relocation, but native watcher timing and real external-editor behavior were not executed in this mapping.

**Multi-destination reconciliation:**
- Files: `Obsync/Services/SyncEngine.swift`, `Obsync/Services/Destinations/RemindersDestination.swift`, `Obsync/Services/Destinations/Things3Destination.swift`, `Obsync/Services/Destinations/TodoistDestination.swift`, `Obsync/Services/Destinations/TickTickDestination.swift`, `Obsync/Services/Destinations/AsanaDestination.swift`, `Obsync/Services/Destinations/LinearDestination.swift`
- Why fragile: A single sync cycle combines matching, completion/metadata writeback, new-task inbox writeback, duplicate handling, and state hashing across heterogeneous APIs.
- Safe modification: Keep destination implementations behind `TaskDestination`, update one destination at a time, and verify dry-run, partial failure, retry, and state-save behavior.
- Test coverage: Destination-specific tests are present for several integrations; cross-destination partial-failure behavior is not evident from the repository scan.

## Scaling Limits

**Single-process, local-file synchronization:**
- Current capacity: The application scans local vault trees and keeps sync state in local files/Application Support or the vault.
- Limit: Large vaults, many profiles, or frequent watcher events increase enumeration, parsing, and reconciliation work in one desktop process.
- Scaling path: Add incremental indexing and debounce/coalesce watcher events, then persist per-file metadata to avoid reparsing unchanged content.

## Dependencies at Risk

**Apple platform and destination APIs:**
- Risk: The project targets macOS 13 and Swift 5 while integrating EventKit, security-scoped bookmarks, file-system events, and multiple third-party service APIs; behavior and permissions vary across OS releases and destination schemas.
- Impact: API permission or schema changes can break sync access or mapping without compile-time detection for remote contracts.
- Migration plan: Isolate platform adapters, pin and validate remote API schemas, and maintain integration-contract tests for each destination.

## Missing Critical Features

**Operational failure reporting consistency:**
- Problem: Error handling is implemented at several layers, but broad `try?` usage and fallback empty results make it difficult to distinguish “no tasks” from “scan failed” in all paths.
- Blocks: Reliable user diagnosis of partial syncs and automated support triage.

## Test Coverage Gaps

**Native integration and filesystem timing:**
- What's not tested: This mapping did not execute tests; source inspection does not establish native EventKit authorization, sandbox bookmark persistence, FSEvents timing, updater integrity, or real third-party API behavior.
- Files: `RemindianTests/SyncEngineReconnectFailureTests.swift`, `RemindianTests/SymlinkedVaultTests.swift`, `RemindianTests/FileModSkipRegressionTests.swift`, `RemindianTests/SecurityHardeningTests.swift`, `Obsync/Services/FileWatcherService.swift`, `Obsync/Services/UpdaterService.swift`
- Risk: Source-level unit coverage may pass while permission, timing, network, or OS integration failures remain invisible.
- Priority: High

---

*Concerns audit: 2026-11-30*
