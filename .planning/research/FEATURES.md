# Feature Research

**Domain:** Portable bidirectional task sync
**Researched:** 2026-11-30
**Confidence:** High for agreed scope, medium for integration feasibility

## Feature Landscape

### Table Stakes

| Feature | User outcome | Complexity |
|---|---|---|
| Native CLI and continuous sync | Run on Windows and Linux with an explicit config location and meaningful exit codes | Medium |
| TaskNotes v4 and v5 | Read and update representative legacy and current tasks, including custom field/status mappings | High |
| Three TaskNotes modes | Choose direct files, mtn or plugin HTTP per existing profile | High |
| TickTick bidirectional behavior | Vault edits flow outward and enabled destination changes reach the correct source task | High |
| Profile compatibility | Retain profile IDs, enabled/active semantics, filters, list mappings and independent state | High |
| Identity continuity | Keep destination links through restart, host relocation and access-mode changes | High |
| Persistent Docker deployment | Preserve credentials and mappings and access a writable vault | Medium |
| Other portable destinations | Retain Todoist, Asana, Linear and calendar-feed capabilities | Medium |
| Obsidian Tasks | Preserve separate checkbox profiles and their existing mappings | High |
| macOS continuity | Existing app uses extracted engine and Apple-only integrations | High |

### Supporting Operational Features

Propose configuration validation, dry-run, profile selection, logs and orderly shutdown as direct support for the agreed CLI workflow. Keep one-time authorization separate from unattended sync. Choose actual command names during phase design.

### Deferred Capabilities

Desktop UI for new platforms, hybrid profiles and mount-free HTTP writeback are outside the agreed first milestone. Distributed active-active synchronization would require a separate coordination design.

## Feature Dependencies

- Native runtime requires portable configuration and source/destination contracts.
- TickTick writeback requires verified completion visibility, token handling and correct source identity.
- Switching modes requires consistent task identity and preserved per-profile state.
- Docker HTTP access requires a reachable loopback-only plugin API and a mount of the same vault.
- Broad source and destination coverage follows the initial TaskNotes/TickTick acceptance path.

## Compatibility Matrix

| Dimension | Required coverage |
|---|---|
| TaskNotes generation | Actual supported v4 plugin and pinned v5 plugin, including v5 notes without IDs |
| Access | Files, mtn and HTTP |
| Runtime | Native Windows, native Linux, Linux Docker |
| Identity | Existing mapping, stable ID, missing ID, renamed note, duplicate ID |
| Writes | Completion, reopening where supported, selected metadata, inbox creation, recurrence |
| Recovery | Restart, token expiry, denied write, partial scan, duplicate process |

Use focused contract fixtures for combinations and real smoke checks on each runtime. Record exact plugin/mtn versions and API response samples with credentials removed.

## MVP Recommendation

Prove TaskNotes to TickTick and completion writeback on Windows and Linux, preserving old profile data. Extend the same path to all access modes and Docker. Then complete other portable integrations and macOS acceptance.

## Sources

- [TaskNotes upgrade behavior](https://tasknotes.dev/obsidian/migration-v4-to-v5/)
- [TaskNotes HTTP API](https://tasknotes.dev/obsidian/HTTP_API/)
- Local feature contracts in Obsync/Protocols/TaskSource.swift, Obsync/Protocols/TaskDestination.swift and Obsync/Models/ProfileStore.swift.
- Scope approved in ../PROJECT.md and the current project initialization conversation.
