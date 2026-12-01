# Project Research Summary

**Project:** Remindian Core
**Domain:** Portable bidirectional task synchronization
**Researched:** 2026-11-30
**Confidence:** Medium overall

## Executive Summary

Retain Swift and extract a shared SwiftPM core consumed by the existing macOS app and a portable command-line executable. Swift Windows/Linux toolchains and a CLI parsing library are available. The existing source/destination protocols provide a starting point, but configuration observation, filesystem watching, subprocess invocation and TickTick authorization still contain platform assumptions.

Prioritize TaskNotes v4/v5 with TickTick and preserve base profile semantics. All three TaskNotes modes remain in scope. Docker HTTP mode needs an explicit networking solution for the plugin's loopback listener as well as its writable vault mount. Verify real TickTick completion retrieval early because list absence can trigger task recreation in the current engine.

Research was performed inline in the current session at the user's request. The saved Adaptive mappings remain configured for future runs. Findings are source/documentation based. Native builds, live account operations and container behavior have not been exercised.

## Key Findings

### Recommended Stack

Use SwiftPM shared targets and a CLI entry point. Swift 6.4.3 and Argument Parser 1.8.2 are candidates requiring platform qualification. Pin mtn after verifying a published package against both task generations. See [STACK.md](STACK.md).

### Expected Features

Native CLI, continuous sync, compatible profiles, persistent state, TaskNotes direct/CLI/HTTP parity, TickTick writeback and Docker packaging form the first complete outcome. Remaining portable destinations and Obsidian Tasks follow within the agreed milestone. See [FEATURES.md](FEATURES.md).

### Architecture Approach

Keep configuration data portable and UI observation in the macOS shell. Inject actual platform variants at startup. Normalize identity within the existing profile state, retaining legacy path mappings when adopting TaskNotes IDs. See [ARCHITECTURE.md](ARCHITECTURE.md).

### Critical Pitfalls

Prioritize incomplete-scan deletion, ambiguous identity, completed-task visibility, interrupted remote writes and Docker network reachability. Each needs a concrete acceptance case. See [PITFALLS.md](PITFALLS.md).

## Implications for Roadmap

| Proposed stage | Outcome | Dependency |
|---|---|---|
| Portable foundation | Windows/Linux executable loads existing profiles and previews source tasks | Shared model/config extraction |
| First bidirectional slice | TaskNotes files and TickTick retain task IDs through remote completion | Validated auth and completed-task retrieval |
| TaskNotes parity | Supported v4/v5 fixtures work through all three modes | Identity migration and scan/write contracts |
| Runtime and Docker | Continuous sync, restart recovery and reachable HTTP/auth callbacks | Validated single-cycle behavior |
| Remaining integrations | Obsidian Tasks and portable destinations retain existing behavior | Stable core contracts |
| Distribution and macOS acceptance | Qualified binaries, image and Compose instructions, original app acceptance | Complete feature coverage |

### Phase Ordering Rationale

Prove a user-visible sync early, then broaden adapters. Exercise portable compilation before extensive file movement. Give each stage concrete acceptance evidence instead of postponing all testing to distribution.

### Research Flags

Deeper checks are needed for TickTick live semantics, supported TaskNotes versions, mtn package availability, callback networking and Windows credential-file permissions. Routine SwiftPM structure can follow established tools after the initial portability experiment.

## Confidence Assessment

| Area | Confidence | Evidence |
|---|---|---|
| Toolchain availability | High | Official Swift and Argument Parser pages |
| Proposed boundaries | Medium | Current repository interfaces, pending builds |
| TaskNotes identity and API setup | High for documented behavior | Official docs, with version drift between pages |
| TaskNotes mode parity | Medium | Current source inspected, version matrix pending |
| TickTick completion and OAuth | High for documented endpoints; unverified live | Official Markdown retrieved; completed-task endpoint and personal tokens documented; see [TICKTICK.md](TICKTICK.md) |
| Docker topology | Medium | Official networking docs, host validation pending |

### Gaps to Address

- Pin supported OS/CPU targets and toolchain after native build checks.
- Capture actual v4 and v5 API/CLI fixtures with credentials removed.
- Prove token expiry/re-authentication and completion detection against a disposable TickTick task.
- Test process interruption and retry without duplicating remote tasks.
- Verify same-vault association and loopback access in Docker Desktop and Linux Engine.

## Sources

- [Swift Windows](https://www.swift.org/install/windows/manual/) and [Linux](https://www.swift.org/install/linux/tarball/)
- [Argument Parser release](https://github.com/apple/swift-argument-parser/releases/tag/1.8.2)
- [TaskNotes migration](https://tasknotes.dev/obsidian/migration-v4-to-v5/) and [HTTP API](https://tasknotes.dev/obsidian/HTTP_API/)
- [mtn repository](https://github.com/callumalpass/mdbase-tasknotes)
- [Docker host networking](https://docs.docker.com/engine/network/drivers/host/) and [bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- Repository evidence is detailed in the four companion research documents.

---

Research completed for requirements scoping. Integration uncertainties remain explicit planning and acceptance items.
