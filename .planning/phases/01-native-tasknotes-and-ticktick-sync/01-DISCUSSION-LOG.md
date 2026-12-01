# Phase 1: Native TaskNotes and TickTick sync - Discussion Log

> Audit trail only. Planning, research and execution use 01-CONTEXT.md.

**Date:** 2026-12-01

All four areas were selected by the user.

## CLI commands and defaults

### What does remindian without arguments do?

- Help and status
- Preview
- Sync immediately

**User choice:** Show help and configuration status.

### What does sync without a profile select?

- All enabled
- Require selection
- Active profile

**User choice:** All enabled profiles.

### How does --profile identify profiles?

- Name or UUID
- UUID only
- Name only

**User choice:** Name or UUID; duplicate names require UUID.

### Can a disabled profile run when explicitly selected?

- Explicit selection permits run
- Require override
- Enable saved setting first

**User choice:** Require --allow-disabled for this invocation; leave saved enabled setting unchanged.

### How are multiple profiles selected?

- Repeat --profile
- Comma-separated
- One per command

**User choice:** Repeat --profile.

### What if a selection does not exist?

- Reject entire command
- Run valid selections

**User choice:** Reject before syncing anything.

### Does sync execute by default?

- Preview default with --execute
- Execute default with preview option

**User choice:** Preview by default; --execute required for writes. Preview reads vault/remote but does not modify tasks or sync state. Execution recomputes against current data.

### Does --execute prompt again?

- No additional prompt
- Prompt unless --yes

**User choice:** No additional prompt; safety checks still apply.

### Continue CLI discussion?

- Move to setup
- Discuss further

**User choice:** Move to first-time setup.

## First-time setup and existing configurations

### How is configuration edited?

- Both commands
- Editor only

**User choice:** Provide both remindian config interactive setup and remindian config -e editor-based editing.

### Retain legacy config.json compatibility?

- User-directed decision

**User choice:** No. Use current profiles.json schema only; no legacy migration or compatibility copy.

### What happens when profiles.json does not exist?

- Create through chosen command
- Require init

**User choice:** config starts guided setup; config -e opens a starter draft saved after validation. No init prerequisite.

### Where is configuration stored?

- Central with override proposed; user selected central without override
- Vault
- Current directory

**User choice:** Central only: Windows %APPDATA%/Remindian/profiles.json; Linux $XDG_CONFIG_HOME/remindian/profiles.json or ~/.config/remindian/profiles.json. No command-line location override. Revises configuration-location portion of RUN-04.

### Which editor is used?

- VISUAL then EDITOR
- Remindian-specific setting
- OS JSON application

**User choice:** VISUAL then EDITOR; explain configuration if neither is set.

### How are invalid edits handled?

- Retry edit and preserve draft
- Exit immediately

**User choice:** Keep installed configuration unchanged; show errors and offer to reopen draft. If declined, preserve draft and print its location, following Cronie behavior.

### Continue setup discussion?

- Move to preview
- Discuss setup further

**User choice:** Move to preview and applying changes.

## Preview and applying changes

### How detailed is preview output?

- Summary plus individual changes
- Summary only
- Full differences by default

**User choice:** Per-profile totals and individual proposed changes with direction and changed fields; --diff shows full before-and-after field values.

### Should unchanged tasks be listed?

- Count only
- List with verbose
- Always list

**User choice:** Count only.

### How are blocked tasks displayed?

- Each task and reason
- Count only unless verbose

**User choice:** List each blocked task with its reason, separately from proposed changes, and include a blocked count.

### What does execution output show?

- Actions and summary
- Summary only

**User choice:** Completed actions and final summary distinguishing successes, failed writes, blocked tasks and unchanged tasks.

### Continue preview discussion?

- Next area
- Discuss further

**User choice:** Move to handling incomplete or unsafe runs.

## Handling incomplete or unsafe runs

### Should isolated task problems block the profile?

- Continue safe tasks
- Stop entire profile

**User choice:** Block affected tasks, continue independently safe tasks, report reasons, and return nonzero for incomplete run.

### What if the overall scan is incomplete?

- Block all profile writes
- Allow independently verified updates

**User choice:** Block all writes for that profile; report available findings and wait for a complete scan.

### Does a failed profile stop other profiles?

- Continue independent profiles
- Stop further profiles

**User choice:** Continue independent profiles that pass checks; return nonzero with per-profile results.

### What if another process is syncing the profile?

- Skip immediately
- Wait with timeout
- Wait indefinitely

**User choice:** Skip busy profile immediately, report it, continue independent profiles, and return nonzero.

### Continue safety discussion?

- Finish and review
- Discuss further

**User choice:** Finish area and review decisions.

## Finalization

User approved finalizing context after reviewing all four areas.

## Agent discretion

No blanket delegation recorded; internal implementation details remain for research/planning.

## Deferred Ideas

None.
