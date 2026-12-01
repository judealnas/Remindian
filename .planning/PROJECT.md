# Remindian Core

## What This Is

Remindian syncs tasks between an Obsidian vault and external task services. This project will make its macOS dependencies optional so people can run the same sync engine from the macOS app, a native Windows or Linux command line, or a Linux container.

## Core Value

A task edited in the vault or completed in TickTick reaches its existing counterpart reliably, including after restart or a change of host.

## Requirements

### Validated in the existing product

- The macOS app runs manual and automatic sync with configurable writeback.
- Each profile selects one task source and one destination, with independent filters, writeback settings, and task mappings.
- TaskNotes supports CLI, direct-file, and HTTP access. Obsidian Tasks supports checkboxes in Markdown notes.

### Active

- [ ] Provide native Windows and Linux executables for one-time sync and continuous operation, plus a ready-to-run Linux Docker image and Compose example.
- [ ] Prioritize TaskNotes v4 and v5 with TickTick. Exercise all three TaskNotes modes against representative versions, including custom statuses, completion writeback, and preservation of unrelated note fields.
- [ ] Support the remaining portable destinations, including Todoist, Asana, Linear and calendar feed output, respecting each destination's existing capabilities. Cover Obsidian Tasks after TaskNotes.
- [ ] Preserve the existing macOS application and isolate platform-specific services. Let both the app and CLI use shared reconciliation logic.
- [ ] Load base Remindian profiles and task mappings. Preserve destination links across changes in mount path, restart, and switching TaskNotes access modes.
- [ ] Provide initial TickTick authorization from a host browser for Docker users and retain credentials and sync state across container restarts.
- [ ] Handle unavailable mounts, partial scans, ambiguous identities, and interrupted sync without treating unreadable tasks as deletions or silently completing the wrong task.

### Out of Scope

- Legacy config.json migration or compatibility copies; use the current profiles.json schema only.
- Command-line overrides for the central configuration location.

- New Windows or Linux desktop UI. The requested interface is a CLI with background operation.
- Hybrid task sources within a single profile. Two enabled profiles can cover the same vault.
- Mount-free HTTP writeback in the first milestone. Original HTTP mode reads via the plugin and uses the vault for writes.

## Context

Work proceeds on `remindian-core` as the effective main branch. The [codebase map](codebase/ARCHITECTURE.md) identifies the existing Swift engine, source and destination protocols, and macOS coordinator. Configuration currently depends on SwiftUI. TickTick login, filesystem watching and launching the external `mtn` tool also need portable implementations.

The first acceptance case starts with a v5 task with a stable ID and a legacy task without one. Sync both to TickTick, complete both remotely and check the intended notes. Restart with the same state and repeat using another access mode or mount path. Each task should retain its original TickTick ID. Also cover recurring tasks, overlapping edits and actual v4 plugin API behavior.

## Constraints

- Require native Windows operation without WSL. Docker runs the Linux executable.
- Require a readable and writable vault for profiles that write back. In HTTP mode the mount and plugin API must identify the same vault. Persist profile state in the container deployment.
- Keep source identity separate from host paths. For TaskNotes, prefer a unique stable ID when present and otherwise use the normalized, case-preserving vault-relative path. Retain existing destination mappings when adopting an ID. [TaskNotes v5 migration guide](https://tasknotes.dev/obsidian/migration-v4-to-v5/#stable-task-ids)
- Preserve Obsidian Tasks checkbox mappings and base profile configuration semantics. Keep Apple-specific integrations available on macOS.

## Key Decisions

| Decision | Rationale | Outcome |
|---|---|---|
| Use TaskNotes and TickTick as the first complete sync path | These are the user's primary source and destination | Agreed |
| Offer direct files, external `mtn`, and plugin HTTP as selectable TaskNotes modes | Users need both independent file access and plugin integration | Agreed |
| Use separate TaskNotes and Obsidian Tasks profiles | Matches base Remindian's configuration and per-profile state | Agreed |
| Enable import of new TickTick tasks in the user's TaskNotes profile | A single profile owns inbox import while both can write back to linked tasks | Agreed for this setup |

## Evolution

At each phase transition, update validated, active and excluded requirements, record decisions and revisit the product description. At milestone completion, review the core value, scope and current state against demonstrated behavior.

---

*Last updated: 2026-11-30 after initialization.*
