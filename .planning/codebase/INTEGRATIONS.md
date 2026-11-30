---
last_mapped_commit: 2c6c792099df20c29938a484e08f27f6ab1c74c6
last_mapped_at: 2026-11-30
---
# External Integrations

**Analysis Date:** 2026-11-30

## APIs & External Services

**Task destinations:**
- Todoist - REST API v1 for projects and tasks in `Obsync/Services/Destinations/TodoistDestination.swift`.
  - SDK/Client: Foundation `URLSession`; base URL is defined in that file.
  - Auth: User-entered personal API token, sent as a Bearer token.
- TickTick - Open API task operations in `Obsync/Services/Destinations/TickTickDestination.swift`.
  - SDK/Client: Foundation `URLSession`.
  - Auth: OAuth 2.0 authorization-code flow with access/refresh tokens and `remindian://` callback; callback handling is in `Obsync/Services/OAuthCallbackHandler.swift`.
- Asana - REST API v1 workspaces, projects, and tasks in `Obsync/Services/Destinations/AsanaDestination.swift`.
  - SDK/Client: Foundation `URLSession`.
  - Auth: User-entered personal access token as a Bearer token.
- Linear - GraphQL API in `Obsync/Services/Destinations/LinearDestination.swift`.
  - SDK/Client: Foundation `URLSession`; GraphQL endpoint is defined in that file.
  - Auth: User-entered personal API key in the `Authorization` header.
- GitHub Releases - Latest-release metadata for update checks in `Obsync/Services/UpdaterService.swift`.
  - SDK/Client: Foundation `URLSession`.
  - Auth: None detected.

**Local/desktop integrations:**
- Apple Reminders - EventKit CRUD and authorization in `Obsync/Services/Destinations/RemindersDestination.swift`.
- Things 3 - AppleScript reads/creates and `things://` URL-scheme updates in `Obsync/Services/Destinations/Things3Destination.swift`; requires Automation permission and the installed Things 3 app.
- Obsidian - Local vault files, `obsidian://` deep links, and security-scoped bookmarks in `Obsync/Services/ObsidianService.swift` and `Obsync/Services/SyncManager.swift`.
- TaskNotes - Optional local HTTP API source, defaulting to `http://localhost:8080`, in `Obsync/Services/Sources/TaskNotesSource.swift`.

## Data Storage

**Databases:**
- None detected. Configuration, profiles, sync state, and logs are local JSON/text files managed by `Obsync/Services/SyncManager.swift`, `Obsync/Models/SyncState.swift`, and `Obsync/Services/AuditLog.swift`.

**File Storage:**
- Local filesystem only - Obsidian vault, backups, and generated `.ics` calendar feed; implementations are in `Obsync/Services/FileBackupService.swift` and `Obsync/Services/Destinations/CalendarFeedDestination.swift`.

**Caching:**
- In-memory destination list/task caches and parser caches; no external cache service detected.

## Authentication & Identity

**Auth Provider:**
- Provider-specific credentials - Todoist, Asana, Linear, and Things 3 use user-supplied tokens; TickTick uses OAuth 2.0; Apple Reminders uses EventKit authorization. Configuration wiring is in `Obsync/Models/SyncConfiguration.swift` and `Obsync/Services/SyncManager.swift`.
- OAuth callback identity - `Obsync/Services/OAuthCallbackHandler.swift` validates a one-time state value and supports the registered `remindian` URL scheme from `Obsync/Info.plist`.

## Monitoring & Observability

**Error Tracking:**
- None detected.

**Logs:**
- Local diagnostic and audit logs via `debugLog`, `AuditLog`, and `SyncLog` in `Obsync/Services/AuditLog.swift`, `Obsync/Models/SyncLog.swift`, and `Obsync/Services/SyncManager.swift`.

## CI/CD & Deployment

**Hosting:**
- GitHub Releases and Homebrew taps, documented in `README.md` and `CLAUDE.md`.

**CI Pipeline:**
- No GitHub Actions workflow detected under `.github/`; release cask updates are handled by `scripts/update-casks.sh`.

## Environment Configuration

**Required env vars:**
- None detected. Runtime credentials are entered through Settings and stored in local configuration; TaskNotes uses a configurable URL and bearer token.

**Secrets location:**
- Local application-support/configuration files managed by `Obsync/Services/SecureFile.swift`; no environment-secret file was read.

## Webhooks & Callbacks

**Incoming:**
- TickTick OAuth browser callback via local loopback handling and the `remindian://` URL scheme in `Obsync/Services/OAuthCallbackHandler.swift` and `Obsync/Info.plist`.
- No provider webhooks detected; Things 3 changes are polled via AppleScript.

**Outgoing:**
- REST/GraphQL requests to Todoist, TickTick, Asana, Linear, and GitHub from destination/updater services under `Obsync/Services/`.
- Calendar feed is written as local RFC 5545 `.ics` data by `Obsync/Services/Destinations/CalendarFeedDestination.swift`; it is not uploaded by the app.

---

*Integration audit: 2026-11-30*
