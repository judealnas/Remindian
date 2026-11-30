---
last_mapped_commit: 2c6c792099df20c29938a484e08f27f6ab1c74c6
last_mapped_at: 2026-11-30
---
# Technology Stack

**Analysis Date:** 2026-11-30

## Languages

**Primary:**
- Swift 5.0 - Native macOS application, models, services, destinations, sources, and SwiftUI views in `Obsync/`.

**Secondary:**
- Shell (POSIX sh) - Homebrew cask publication helper in `scripts/update-casks.sh`.
- XML property lists - Xcode metadata and entitlements in `Obsync/Info.plist` and `Obsync/Remindian.entitlements`.

## Runtime

**Environment:**
- macOS 13.0+ - Declared by `ObsidianRemindersSync.xcodeproj/project.pbxproj` and documented in `README.md`.

**Package Manager:**
- Xcode project build settings - No Swift Package Manager manifest or third-party package dependency detected.
- Lockfile: Not applicable.

## Frameworks

**Core:**
- SwiftUI - Menu-bar application UI and settings in `Obsync/Views/` and `Obsync/ObsyncApp.swift`.
- Foundation / Combine - Persistence, file/network APIs, observable state, and async workflows throughout `Obsync/`.
- EventKit - Apple Reminders access in `Obsync/Services/RemindersService.swift` and `Obsync/Services/Destinations/RemindersDestination.swift`.
- AppKit / AppleScript - macOS integration, Things 3 automation, windows, and global hotkeys in `Obsync/Services/Destinations/Things3Destination.swift` and `Obsync/Services/HotKeyService.swift`.

**Testing:**
- Xcode XCTest - Unit and regression tests in `RemindianTests/`.

**Build/Dev:**
- Xcode project (`ObsidianRemindersSync.xcodeproj`) - Application and unit-test targets; universal macOS binary settings are documented in `README.md`.

## Key Dependencies

**Critical:**
- Apple SDKs (SwiftUI, Foundation, EventKit, AppKit, Security, UserNotifications, AppIntents, ServiceManagement, Carbon) - Native UI, reminders, notifications, secure callbacks, login items, shortcuts, and hotkeys; imported by files under `Obsync/`.
- URLSession - REST, GraphQL, local TaskNotes HTTP, OAuth, and GitHub release requests in `Obsync/Services/`.

**Infrastructure:**
- No external Swift packages detected.
- JSON/Codable and local files - Configuration, profiles, sync state, backups, logs, and calendar-feed output in `Obsync/Models/` and `Obsync/Services/`.

## Configuration

**Environment:**
- User configuration is persisted locally as JSON and `UserDefaults` through `Obsync/Models/SyncConfiguration.swift`, `Obsync/Models/ProfileStore.swift`, and `Obsync/Services/SyncManager.swift`.
- Vault access uses user-selected security-scoped bookmarks; destination credentials are entered in the UI and persisted with configuration.

**Build:**
- `ObsidianRemindersSync.xcodeproj/project.pbxproj` - targets, deployment target, Swift version, bundle identifiers, entitlements, and build settings.
- `Obsync/Info.plist` - bundle metadata, URL scheme, permissions, and version (`5.6.0`, build `24`).
- `Obsync/Remindian.entitlements` - sandbox, file bookmarks, network, calendars, Apple Events, and Things 3 automation permissions.

## Platform Requirements

**Development:**
- macOS 13.0+ and Xcode 15.0+, per `README.md`; access to Apple Reminders/Things 3 requires the corresponding macOS permissions and applications.

**Production:**
- Signed or downloaded universal macOS app; Homebrew cask publication is supported by `scripts/update-casks.sh` and the README’s `santofer/tap/remindian` distribution path.

---

*Stack analysis: 2026-11-30*
