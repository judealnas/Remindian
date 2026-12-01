# Requirements: Remindian Core

**Defined:** 2026-11-30
**Status:** Approved by user
**Core Value:** A task edited in the vault or completed in TickTick reaches its existing counterpart reliably, including after restart or a change of host.

## v1 Requirements

### Runtime and CLI

- [ ] **RUN-01**: Run a single synchronization cycle natively on Windows without WSL.
- [ ] **RUN-02**: Run a single synchronization cycle natively on Linux.
- [ ] **RUN-03**: Run continuous synchronization with orderly shutdown and persistent progress.
- [ ] **RUN-04**: Select profiles from the CLI, configure them interactively or in an editor, and use the central profiles.json without a configuration-location override; retain supported state-location selection.
- [ ] **RUN-05**: Validate configuration and preview proposed changes without modifying tasks.
- [ ] **RUN-06**: Receive actionable logs and exit codes, with credentials excluded from output.

### Profiles and identity

- [ ] **PROF-01**: Load existing profiles while preserving UUIDs, enabled/active semantics, filters, mappings, and writeback settings.
- [ ] **PROF-02**: Retain one source and one destination per profile and existing per-profile state associations.
- [ ] **ID-01**: Preserve existing destination links across restart, host/mount relocation, and TaskNotes mode changes.
- [ ] **ID-02**: Identify TaskNotes by a unique stable ID when available, otherwise by normalized, case-preserving vault-relative path.
- [ ] **ID-03**: Adopt a newly available TaskNotes ID without replacing its existing destination task.
- [ ] **ID-04**: Report ambiguous or duplicate identities and withhold affected writes.

### TaskNotes

- [ ] **TN-01**: Synchronize TaskNotes v4 and v5 through direct-file mode.
- [ ] **TN-02**: Synchronize TaskNotes v4 and v5 through a qualified external mtn version on Windows and Linux.
- [ ] **TN-03**: Synchronize TaskNotes v4 and v5 through authenticated HTTP reads and mounted-vault writes, verifying that both access the same vault.
- [ ] **TN-04**: Honor configured property/status mappings and preserve unrelated frontmatter and note contents during writes.
- [ ] **TN-05**: Preserve configured completion, reopening, metadata writeback, and new-task creation wherever the destination supports those operations.
- [ ] **TN-06**: Synchronize recurring tasks without generating duplicate occurrences, with documented ownership of recurrence advancement.

### TickTick

- [ ] **TICK-01**: Create and update linked TickTick tasks from vault changes.
- [ ] **TICK-02**: Write TickTick completions back to the correct vault tasks using explicit completed-task retrieval.
- [ ] **TICK-03**: Handle capped completion-history responses without silently treating a partial result as complete.
- [ ] **TICK-04**: Import new TickTick tasks into the configured owning TaskNotes profile without duplicate imports.
- [ ] **TICK-05**: Authorize TickTick through a host browser for native and Docker deployments and retain credentials across restart.
- [ ] **TICK-06**: Report expired or rejected credentials and support reauthorization without discarding task mappings.

### Recovery and safety

- [ ] **SAFE-01**: Withhold deletion decisions when a vault, source scan, or destination response is unavailable or incomplete.
- [ ] **SAFE-02**: Keep failed writes pending and recover from interruption without silently losing updates or blindly duplicating tasks.
- [ ] **SAFE-03**: Prevent concurrent processes from writing the same profile state.
- [ ] **SAFE-04**: Apply a documented conflict policy to overlapping edits, preserving existing configured writeback behavior.

### Docker, existing integrations, and release

- [ ] **DOCK-01**: Run the Linux executable in a ready-to-run Docker image with a Compose example.
- [ ] **DOCK-02**: Persist credentials/state and validate writable vault mounts across container replacement.
- [ ] **DOCK-03**: Provide and verify a Docker networking configuration that reaches the TaskNotes HTTP API.
- [ ] **COMP-01**: Retain Obsidian Tasks synchronization in separate profiles while preserving existing checkbox mappings.
- [ ] **COMP-02**: Retain Todoist synchronization with its existing supported capabilities.
- [ ] **COMP-03**: Retain Asana synchronization with its existing supported capabilities.
- [ ] **COMP-04**: Retain Linear synchronization with its existing supported capabilities.
- [ ] **COMP-05**: Retain calendar-feed output.
- [ ] **MAC-01**: Keep the existing macOS application using shared reconciliation logic and retain its Apple-specific integrations as optional platform components.
- [ ] **REL-01**: Publish documented installation/build instructions and a verified OS/CPU and TaskNotes/plugin/mtn version support matrix.

## Review notes

Phase 1 discussion (2026-12-01) clarifies RUN-04: central configuration only, interactive `config` and editor-based `config -e`, with first-time creation through either command. Current profiles.json compatibility is required; legacy config.json migration and compatibility copies are excluded. Sync defaults to preview and requires --execute for writes. See the Phase 1 context for full behavior.

RUN-04 through RUN-06 include the approved CLI operational features. OAuth remains the agreed authentication path; personal API tokens are a documented alternative, not a required addition. Reopening in TickTick is not promised without qualifying its API capability. No live integration behavior has yet been verified. TaskNotes/TickTick takes implementation priority over other integrations.

## v2 Requirements

No additional release commitments yet.

## Out of Scope

| Feature | Reason |
|---|---|
| New Windows/Linux desktop app | CLI and container focus |
| Hybrid sources within one profile | Preserve original profile semantics |
| Mount-free HTTP writeback | First milestone retains writable-vault requirement |
| Distributed concurrent writers | First milestone prevents conflicting local profile writers |

## Acceptance Criteria

Qualify pinned TaskNotes v4/v5 and mtn releases; do not infer all-version support from current docs. Test each TaskNotes mode with ID-bearing and ID-less tasks, custom mappings, recurring tasks, write failures, and preserved unrelated fields. Complete tasks remotely, restart and switch mode/mount path, then verify unchanged TickTick IDs. Verify native Windows/Linux and Docker behavior, and separately check macOS app continuity. No new-task import ownership is inferred merely from profiles sharing a vault.

## Traceability

| Requirement | Phase | Status |
|---|---|---|
| RUN-01 | Phase 1 | Pending |
| RUN-02 | Phase 1 | Pending |
| RUN-04 | Phase 1 | Pending |
| RUN-05 | Phase 1 | Pending |
| RUN-06 | Phase 1 | Pending |
| PROF-01 | Phase 1 | Pending |
| PROF-02 | Phase 1 | Pending |
| ID-02 | Phase 1 | Pending |
| ID-04 | Phase 1 | Pending |
| TN-01 | Phase 1 | Pending |
| TN-04 | Phase 1 | Pending |
| TICK-01 | Phase 1 | Pending |
| TICK-02 | Phase 1 | Pending |
| TICK-03 | Phase 1 | Pending |
| SAFE-01 | Phase 1 | Pending |
| SAFE-03 | Phase 1 | Pending |
| ID-03 | Phase 2 | Pending |
| TN-05 | Phase 2 | Pending |
| TN-06 | Phase 2 | Pending |
| TICK-04 | Phase 2 | Pending |
| TICK-06 | Phase 2 | Pending |
| SAFE-02 | Phase 2 | Pending |
| SAFE-04 | Phase 2 | Pending |
| TN-02 | Phase 3 | Pending |
| TN-03 | Phase 3 | Pending |
| ID-01 | Phase 3 | Pending |
| RUN-03 | Phase 4 | Pending |
| TICK-05 | Phase 4 | Pending |
| DOCK-01 | Phase 4 | Pending |
| DOCK-02 | Phase 4 | Pending |
| DOCK-03 | Phase 4 | Pending |
| COMP-01 | Phase 5 | Pending |
| COMP-02 | Phase 5 | Pending |
| COMP-03 | Phase 5 | Pending |
| COMP-04 | Phase 5 | Pending |
| COMP-05 | Phase 5 | Pending |
| MAC-01 | Phase 6 | Pending |
| REL-01 | Phase 6 | Pending |

**Coverage:** 38 total; 38 mapped; 0 unmapped.

