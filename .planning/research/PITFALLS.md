# Pitfalls Research

**Domain:** Remindian portability and synchronization
**Researched:** 2026-11-30
**Confidence:** High for cited source behavior, medium for runtime implications

## Critical Pitfalls

| Pitfall and warning sign | Prevention and acceptance evidence | Stage |
|---|---|---|
| Hidden macOS dependency reaches the CLI build | Compile extracted target on native Windows and Linux early. Audit transitive imports, UI enums, browser launch, sockets and file watching. | Portable foundation |
| A completed TickTick task disappears from the list and is recreated | Verify live completion readback with a disposable task. Distinguish unavailable, deleted and completed tasks using supported API evidence before recovery decisions. | First TickTick slice |
| Failed or partial source scan looks like deletion | Carry snapshot completeness and errors. Suppress absence-based deletion after parse, mount or pagination failure. | First sync slice |
| ID adoption duplicates a legacy mapping | Read old state and retain destination IDs while associating a unique stable ID with its known path. Test restart mid-migration. | TaskNotes compatibility |
| HTTP response uses a different path or ID representation | Normalize all modes and test the same note through each adapter. Resolve stable IDs through mounted files when necessary. | TaskNotes compatibility |
| Docker cannot reach the plugin's loopback listener | Provide and verify a host-networking option with stated prerequisites. An address change alone is not proof of reachability. | Docker |
| File edit races with Obsidian or another profile | Check source revisions, serialize local writes and preserve unrelated bytes. Report an unresolved edit instead of overwriting blindly. | Writeback |
| Remote creation succeeds before state persistence fails | Record/reconcile uncertain operation outcomes before retry. Title-only matching is ambiguous. Inject interruption after remote success. | Recovery |
| Two profiles import the same new TickTick task | Document TaskNotes as inbox-import owner in this setup and retain per-profile writeback controls. | Profiles |
| Recurring completion creates two next occurrences | Specify ownership for each supported source/destination combination and exercise retries. | TaskNotes/TickTick |

## Platform-Specific Risks

Windows path syntax, case sensitivity on Linux, CRLF preservation and inaccessible individual files require fixtures. Current TaskNotes CLI execution uses /bin/sh. Native Windows launching must preserve arguments including spaces, Unicode and shell metacharacters.

Current SecureFile uses POSIX permission attributes. Define the corresponding Windows behavior and verify a restricted state/config location under the actual user account. Avoid logging tokens or embedding credentials in generated research and release examples.

Docker bind mounts may expose an unintended empty directory if setup creates a missing host path. Prefer deployment validation that refuses an absent vault. A mount being writable at setup does not prove every later file replacement succeeds.

## Integration Gotchas

TaskNotes v4 and v5 compatibility needs actual supported versions, not only old task files in a new plugin. V5 token storage can be device-specific. Obtain the configured API token explicitly rather than relying on old plugin settings storage.

Read mtn version and capabilities. Its main-branch package is a release candidate. Confirm a published version and collection schema support before baking it into the image. Avoid silently upgrading a user's collection metadata during ordinary sync.

## Evidence and Limits

TickTick fetchAllTasks aggregates project/data responses in Obsync/Services/Destinations/TickTickDestination.swift. The engine's source-present/destination-absent branch can recreate a task in Obsync/Services/SyncEngine.swift. Whether remote completions produce this condition is unresolved, not a reproduced bug.

TaskNotesSource.swift skips some parse failures with try? and has a paging stop. These require explicit completeness handling. SyncState persistence follows external mutations, establishing an interruption window that needs recovery design.

The initial portal fetches returned 404/403, but the official underlying Markdown was subsequently retrieved. It documents completed-task retrieval with a 200-task response cap and identifies project-data tasks as unfinished. Refresh-token support is not documented. See [TICKTICK.md](TICKTICK.md) for source links and remaining live checks. No account was accessed and no task was mutated.

## Sources

- [TaskNotes API](https://tasknotes.dev/obsidian/HTTP_API/)
- [TaskNotes migration](https://tasknotes.dev/obsidian/migration-v4-to-v5/)
- [Docker bind-mount behavior](https://docs.docker.com/engine/storage/bind-mounts/)
- Local files cited above, plus Obsync/Services/SecureFile.swift and Models/SyncState.swift.
