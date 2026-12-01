# Stack Research

**Domain:** Portable Remindian task synchronization
**Researched:** 2026-11-30
**Confidence:** Medium overall, high for documented toolchain availability

## Recommended Stack

| Technology | Candidate version | Purpose and rationale |
|---|---|---|
| Swift and Swift Package Manager | 6.4.3 toolchain candidate | Reuse the Swift engine and build portable library and executable targets. Windows and Linux installation pages list this release. Confirm macOS Xcode compatibility before pinning. |
| Swift language mode | Preserve current compatibility initially | Separate compiler adoption from strict concurrency migration. The Xcode project currently sets Swift 5 language mode. |
| Foundation and FoundationNetworking | Matching toolchain | Keep Codable and file APIs. Audit URLSession imports and platform availability at compilation. |
| Swift Argument Parser | 1.8.2 candidate | Typed commands and help for sync, continuous execution, profile selection and authentication. |
| mdbase-tasknotes | Repository reports 0.2.0-rc.3 | External Node CLI for TaskNotes access. This is repository metadata, not proof of npm publication or compatibility with both plugin versions. |
| Docker Compose | Supported Compose v2 installation | Distribute a Linux runtime image, writable vault mount, persistent application state and mode-specific networking examples. |

### Supporting Libraries

Select the OAuth HTTP listener after a minimal Windows/Linux compatibility experiment. The existing Darwin socket listener is a portability boundary. Avoid committing to a larger server framework before its need is established.

Retain existing parsers during extraction. Evaluate YAML parsing changes against preservation of unknown fields, comments, line endings and user mappings before replacing source mutation logic.

### Development Tools

Use native Windows, native Linux and macOS build jobs. Build the Linux container from the same executable target. Select one reproducible toolchain and record release assets and runtime dependencies.

Windows developer prerequisites are separate from end-user requirements. Verify release binaries on a clean host without a full development toolchain. Decide supported OS releases and CPU architectures during release planning.

## Installation

Planning only. Pin Swift, Argument Parser and the tested mtn distribution during implementation. Record package locks and image digests. The mtn package declares its command as dist/cli.js, so Windows invocation should account for npm launchers and use argument arrays with an explicit executable.

## Alternatives Considered

| Choice | Evaluation |
|---|---|
| Shared Swift library | Recommended because source and destination protocols already exist. |
| Rewrite in another language | Adds a second implementation of parsing and reconciliation before parity is established. Revisit only if a measured toolchain blocker warrants it. |
| Separate service for each adapter | Adds process and deployment complexity. Ordinary Swift modules plus the existing external mtn integration are sufficient initially. |

## Compatibility and Evidence Gaps

- Swift availability does not establish that this repository compiles on Windows or Linux.
- mtn repository documentation claims older v0.2 collection support. Verify actual command output, custom mappings and writes with pinned fixtures.
- Preserve Apple services in macOS-only targets. Shared configuration currently imports SwiftUI.
- Audit Windows permissions and replacement semantics. SecureFile currently applies POSIX owner permissions after atomic replacement.

## Sources

- [Swift Windows installation](https://www.swift.org/install/windows/manual/) and [Linux release installation](https://www.swift.org/install/linux/tarball/)
- [Argument Parser 1.8.2](https://github.com/apple/swift-argument-parser/releases/tag/1.8.2)
- [Foundation implementation](https://github.com/swiftlang/swift-corelibs-foundation)
- [mtn package metadata](https://raw.githubusercontent.com/callumalpass/mdbase-tasknotes/main/package.json) and [repository](https://github.com/callumalpass/mdbase-tasknotes)
- Local source evidence in Obsync/Models/SyncConfiguration.swift, Obsync/Services/SecureFile.swift and Obsync/Services/Destinations/TickTickDestination.swift.
