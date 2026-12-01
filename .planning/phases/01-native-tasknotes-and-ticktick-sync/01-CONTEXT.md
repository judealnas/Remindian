# Phase 1: Native TaskNotes and TickTick sync - Context

**Gathered:** 2026-12-01
**Status:** Ready for planning

<domain>
## Phase Boundary

Single-cycle, direct-file TaskNotes v4/v5 ↔ TickTick synchronization on native Windows (without WSL) and Linux. Extract shared Swift logic while preserving the macOS app. Include profile configuration, preview, identity and completion handling, and safeguards. CLI/HTTP source parity, continuous operation, Docker, broader lifecycle recovery and remaining destinations follow the approved roadmap.
</domain>

<decisions>
## Implementation Decisions

### CLI commands and defaults
- **D-01:** Bare `remindian` shows help and configuration status.
- **D-02:** `remindian sync` previews all enabled profiles. Writes require `--execute`; no additional confirmation prompt. Safety checks remain mandatory.
- **D-03:** `--profile` accepts a name or UUID and may be repeated. Ambiguous names require UUIDs. Invalid selections reject the command before any synchronization.
- **D-04:** Explicit selection of a disabled profile requires `--allow-disabled`. This permits one invocation without changing the saved enabled flag; it does not itself authorize writes.
- **D-05:** Preview reads the vault and destination but does not modify tasks or synchronization state. Execution recomputes changes from current data rather than applying a stale preview.

### First-time setup and existing configurations
- **D-06:** Use the current `profiles.json` schema as the sole configuration format. Do not implement legacy `config.json` migration or maintain its compatibility copy. Existing task mappings and ID-less TaskNotes remain supported.
- **D-07:** `remindian config` provides interactive terminal profile configuration. `remindian config -e` provides editor-based editing. Both handle first-time creation; no separate init prerequisite.
- **D-08:** Central configuration only: Windows `%APPDATA%/Remindian/profiles.json`; Linux `$XDG_CONFIG_HOME/remindian/profiles.json`, falling back to `~/.config/remindian/profiles.json`. No CLI configuration-location override. Docker persistence mounts this standard location.
- **D-09:** Editor selection is VISUAL, then EDITOR. If neither is set, explain how to configure one.
- **D-10:** Edit a draft and validate before replacing the installed configuration. Invalid edits leave installed configuration unchanged and offer to reopen the draft. Declining preserves the draft and prints its location.
- **D-11:** Configuration is separate from per-profile task-mapping state. The no-override decision concerns configuration location; it does not revoke the existing state-location behavior or decide a new credential-storage mechanism.

### Preview and applying changes
- **D-12:** Default preview shows per-profile totals and each proposed change with task, direction and changed fields. `--diff` shows full before/after field differences.
- **D-13:** Unchanged tasks appear as a count only.
- **D-14:** List blocked tasks and their reasons separately from proposed changes, with a blocked count.
- **D-15:** Execution reports actual completed actions and a final summary separating successes, failed writes, blocked tasks and unchanged tasks.

### Handling incomplete or unsafe runs
- **D-16:** Isolated task problems block affected tasks; independently safe tasks may proceed. Report the reasons and return nonzero for incomplete runs.
- **D-17:** An incomplete overall source/destination scan blocks ALL writes for that profile. Available findings may be displayed, but no reconciliation writes proceed until the scan is complete.
- **D-18:** Failed or blocked profiles do not stop independent profiles that pass checks. Aggregate exit status is nonzero if any selected profile fails or remains blocked.
- **D-19:** If another process is syncing the same profile, skip it immediately, report it as busy and return nonzero; continue independent profiles without waiting.

### Carry-forward constraints
- **D-20:** Preserve one source and one destination per profile, profile UUIDs and enabled/active semantics. Use unique TaskNotes IDs where available, otherwise normalized case-preserving vault-relative paths; never guess ambiguous identities.
- **D-21:** Preserve unrelated frontmatter/body content and configured field/status mappings. Retrieve TickTick completion history explicitly, handle its result cap and never interpret absence alone as deletion.
- **D-22:** Native authorization and state persistence are needed for Phase 1; later phases qualify the full Docker workflow. Do not promise TickTick reopening or refresh-token support without evidence.
- **D-23:** Phase branches use `gsd/phase-{phase}-{slug}` from local `remindian-core` until published. No push is authorized by this discussion.

### Agent discretion and unresolved implementation details
No blanket delegation of product choices was requested. Research/planning owns internal module boundaries, concrete exit-code numbers, safe editor invocation and credential persistence consistent with approved behavior. Interactive form details and credential-storage changes were not specifically selected; do not present them as locked user decisions.
</decisions>

<canonical_refs>
## Canonical References

Downstream agents must read:
- `.planning/PROJECT.md` — project constraints and priority.
- `.planning/REQUIREMENTS.md` — all approved requirements, including Phase 1 clarification.
- `.planning/ROADMAP.md` — phase boundary, dependencies and success criteria.
- `.planning/research/SUMMARY.md` — research findings and runtime verification gaps.
- `.planning/research/TICKTICK.md` — official API findings, completion cap and authorization uncertainties.
- `.planning/codebase/ARCHITECTURE.md` — existing integration seams.
- `.planning/codebase/INTEGRATIONS.md` — existing adapters; newer API research supersedes assumptions.
- `AGENTS.md` — repository guidance and branch base.
- `Obsync/Models/ProfileStore.swift` — current profiles schema; legacy fallback is explicitly excluded.
- `Obsync/Models/SyncConfiguration.swift` — existing fields and status mappings.
- `Obsync/Models/SyncState.swift` — per-profile state association.

External references:
- [TickTick official API](https://developer.ticktick.com/docs/openapi.md)
- [TaskNotes v4/v5 migration](https://tasknotes.dev/obsidian/migration-v4-to-v5/)
- [TaskNotes HTTP API](https://tasknotes.dev/obsidian/HTTP_API/)
- [Cronie editor retry implementation](https://github.com/cronie-crond/cronie/blob/master/src/crontab.c) — interaction inspiration, not a requirement to copy all platform behavior.
</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `Obsync/Services/SyncEngine.swift`: reconciliation, filtering and writeback logic.
- `Obsync/Protocols/TaskSource.swift` and `Obsync/Protocols/TaskDestination.swift`: adapter boundaries.
- `Obsync/Services/Sources/TaskNotesSource.swift`: direct scanning and targeted writes.
- `Obsync/Services/Destinations/TickTickDestination.swift`: existing REST and OAuth implementation, requiring portability and completion-history changes.
- `Obsync/Services/SecureFile.swift`, `Obsync/Services/FileBackupService.swift`, `Obsync/Models/SyncLog.swift`: persistence, backups and results.

### Established Patterns
Codable profiles and per-profile state, protocol adapters and targeted source edits should survive extraction. SwiftUI observation, AppKit browser launching and Darwin-specific services must not be mandatory for the portable core.

### Integration Points
Extract portable coordination from `Obsync/Services/SyncManager.swift`; keep UI observation in the macOS shell. Existing config saving writes a legacy compatibility file, which the new design must remove rather than reproduce. CLI preview and execution must share reconciliation rules while preserving preview's no-task/state-write guarantee.
</code_context>

<specifics>
## Specific Ideas

- User requested explicit execution with `--execute`.
- User cited `crontab -e` for editor behavior and `hermes config` for interactive terminal configuration; Hermes was a UX reference, not an audited API contract.
- Example: `remindian sync --profile "Work" --profile "Personal" --diff` previews; add `--execute` to write.
- Example disabled profile: `remindian sync --profile "Work" --allow-disabled --execute`.
</specifics>

<deferred>
## Deferred Ideas

No new capabilities deferred. Existing later-phase scope remains unchanged. Legacy config.json support is excluded, not deferred.
</deferred>

