# Architecture Research

**Domain:** Existing Swift app with portable runtime
**Researched:** 2026-11-30
**Confidence:** Medium, proposed design grounded in source inspection

## Standard Architecture

The macOS app and portable CLI construct profiles, source adapters, destination adapters and platform services. Both invoke a shared application coordinator and reconciliation engine. Docker launches the Linux CLI.

### Component Responsibilities

| Component | Responsibility |
|---|---|
| Domain and configuration | Portable values and compatible Codable persistence |
| Reconciliation engine | Match tasks, determine changes and apply profile writeback policy |
| Application coordinator | Run enabled profiles, enforce single operation ownership, handle cancellation and scheduling |
| Task sources | Normalize source identity, scan completeness and targeted writes |
| Destinations | Expose task data and supported operations, normalize API errors |
| Runtime services | Paths, credentials persistence, executable invocation, clock, change detection and OAuth callback transport |
| macOS shell | SwiftUI state, Apple permissions, app lifecycle and Apple-specific integrations |
| CLI shell | Load profiles, report status, request authorization and return exit codes |

## Recommended Project Structure

Use SwiftPM targets for shared core, portable adapters/runtime and executable. Keep the Xcode app and Apple adapters as consumers with conditional platform membership. Target names and exact physical moves belong in phase plans.

Extract pure configuration values from SwiftUI observation. Keep the app's observable wrapper around those values so UI bindings and JSON keys can evolve independently. Avoid creating a protocol for every utility. Introduce boundaries where there is a genuine platform variant or a recovery/test seam.

## Data Flow

1. Load a compatible profile and resolve the host-specific vault root and state location.
2. Validate writable source access, adapter availability and destination authorization.
3. Obtain source and destination snapshots with explicit completeness/error status.
4. Match existing mappings by stable identity or compatible relative path.
5. Apply enabled changes with source-revision checks and recorded outcomes.
6. Persist successful mappings and unresolved operations, then publish the result.

## Identity and State

Within the existing profile namespace, use TaskNotes stable IDs when unique and available. Retain vault-relative paths as location information and legacy aliases. Adopt an ID into an existing path mapping only when association is unambiguous.

Normalize separators and mode-specific path prefixes while retaining case. Keep the original persisted profile IDs and default-profile state naming. A host path override must not create a new logical vault identity accidentally.

Preserve legacy Obsidian Tasks mappings during migration. Their path/title/tag ID calculation and recurring line suffix need their own compatibility tests.

## TaskNotes Access

All three modes supply the same task representation. HTTP scanning currently falls through to direct file writes for mutations. Preserve this agreed writable-vault contract. Inspect files for stable IDs when the CLI/API response does not expose them reliably.

Version adapters should distinguish actual response capabilities rather than equating all v5 tasks with IDs. TaskNotes documentation varies between beta migration pages and newer current API pages. Pin released/tagged evidence before implementing compatibility claims.

## Runtime and Deployment

Use configurable polling as a baseline for local and remote changes. Native notifications can shorten latency. Serialize writes affecting the same vault even when profiles differ, and detect competing local processes. A local lock cannot coordinate independent machines with separately synchronized vault copies.

For Docker, retain profiles and state outside the disposable container layer and fail startup on missing mounts. Use host networking as a candidate for the plugin's loopback endpoint. Docker documents Linux Engine support and opt-in Desktop support from 4.34. Validate Windows Desktop and Linux separately.

For TickTick, keep redirect registration, browser authorization and callback listener reachable in the same topology. Replace AppKit browser launching and Darwin socket calls. The existing refresh-token code is evidence of implementation, not proof of the live server contract.

## Suggested Build Order

1. Establish portable build targets and compatible profile loading on Windows/Linux.
2. Deliver the first TaskNotes file/TickTick cycle and verified completion readback.
3. Complete v4/v5 identity handling and CLI/HTTP mode parity.
4. Deliver continuous operation, restart recovery and Docker networking/authentication.
5. Extend portable adapters and checkbox compatibility, then verify macOS and distribution.

## Sources

- [Docker host networking](https://docs.docker.com/engine/network/drivers/host/)
- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [TaskNotes stable identity specification](https://tasknotes.dev/developers/specification/02-model-and-mapping/#265-id-stable-task-identity)
- Local boundaries in Obsync/Services/SyncEngine.swift, SyncManager.swift, Sources/TaskNotesSource.swift and Models/ProfileStore.swift.
