# Roadmap: Remindian Core

**Status:** Approved by user
**Structure:** Working features first (vertical MVP), selected by user.

## Overview

Deliver TaskNotes and TickTick first, expand reliability and access modes, then unattended deployment, remaining integrations and macOS/release acceptance. Shared-core extraction is performed within working feature phases. Native builds and macOS compile checks begin with extraction; phase 6 is final acceptance, not the first macOS check.

Native OAuth and durable state are prerequisites within phase 1; phase 4 owns full native/Docker authorization qualification. Safety requirements apply from the first mutating sync; phase 2 broadens interruption and lifecycle coverage. Each requirement has one owning phase; earlier prerequisites and later regression coverage do not change that ownership.

## Phases

- [ ] **Phase 1: Native TaskNotes and TickTick sync** — Run a safe bidirectional direct-file sync on Windows and Linux using existing profiles.
- [ ] **Phase 2: Reliable lifecycle and recovery** — Keep linked tasks correct through migration, conflicting edits, recurrence and interrupted sync.
- [ ] **Phase 3: TaskNotes CLI and HTTP parity** — Switch among direct, mtn and HTTP modes without losing task associations.
- [ ] **Phase 4: Continuous sync and Docker** — Run unattended synchronization natively and in a persistent Linux container.
- [ ] **Phase 5: Remaining portable integrations** — Use existing Obsidian Tasks and destination integrations from the portable runtime.
- [ ] **Phase 6: macOS continuity and distribution** — Deliver qualified portable packages while retaining the existing macOS application.

## Phase Details

### Phase 1: Native TaskNotes and TickTick sync
**Goal:** Run a safe bidirectional direct-file sync on Windows and Linux using existing profiles.
**Mode:** mvp
**Depends on:** Nothing (first phase)
**Requirements:** RUN-01, RUN-02, RUN-04, RUN-05, RUN-06, PROF-01, PROF-02, ID-02, ID-04, TN-01, TN-04, TICK-01, TICK-02, TICK-03, SAFE-01, SAFE-03
**Success Criteria:**
1. An existing profile can be selected, validated and previewed on native Windows and Linux without changing tasks.
2. A pinned v4 ID-less note and a pinned v5 ID-bearing note create/update TickTick counterparts; remote completion updates the intended notes while preserving custom statuses and unrelated content.
3. Unavailable files, partial responses, capped completion history and ambiguous identities block unsafe reconciliation with actionable diagnostics.
4. A second process cannot write the same profile state, and credentials never appear in CLI output.
**Plans:** TBD during phase planning

### Phase 2: Reliable lifecycle and recovery
**Goal:** Keep linked tasks correct through migration, conflicting edits, recurrence and interrupted sync.
**Mode:** mvp
**Depends on:** Phase 1
**Requirements:** ID-03, TN-05, TN-06, TICK-04, TICK-06, SAFE-02, SAFE-04
**Success Criteria:**
1. Adding an ID to a previously linked note preserves its TickTick counterpart.
2. Configured inbox import creates one TaskNote per remote task; supported metadata/reopening changes follow the documented writeback and conflict rules.
3. Recurring completion advances according to documented ownership without producing duplicate occurrences.
4. Interrupted operations and denied writes remain recoverable; ambiguous remote outcomes are reconciled before retrying creation.
5. Rejected credentials produce a reauthorization path that retains mappings.
**Plans:** TBD during phase planning

### Phase 3: TaskNotes CLI and HTTP parity
**Goal:** Switch among direct, mtn and HTTP modes without losing task associations.
**Mode:** mvp
**Depends on:** Phase 2
**Requirements:** TN-02, TN-03, ID-01
**Success Criteria:**
1. Qualified v4/v5 fixtures complete the sync and writeback workflow through mtn on Windows and Linux.
2. Authenticated HTTP reads and mounted-vault writes operate on the same verified vault; pagination reaches the complete task set.
3. Restarting, relocating the mount or changing access mode retains existing destination IDs.
4. Each mode preserves custom properties, recurring behavior and ID-less legacy tasks; incompatible versions or vault mismatches produce actionable errors.
**Plans:** TBD during phase planning

### Phase 4: Continuous sync and Docker
**Goal:** Run unattended synchronization natively and in a persistent Linux container.
**Mode:** mvp
**Depends on:** Phase 3
**Requirements:** RUN-03, TICK-05, DOCK-01, DOCK-02, DOCK-03
**Success Criteria:**
1. Continuous native and container runs synchronize changes and shut down without losing pending progress.
2. The supplied image and Compose example validate the vault mount and retain credentials and mappings after container replacement.
3. Host-browser TickTick authorization works for native and Docker deployments.
4. The documented Docker network configuration reaches the TaskNotes loopback API and completes bidirectional sync.
**Plans:** TBD during phase planning

### Phase 5: Remaining portable integrations
**Goal:** Use existing Obsidian Tasks and destination integrations from the portable runtime.
**Mode:** mvp
**Depends on:** Phase 4
**Requirements:** COMP-01, COMP-02, COMP-03, COMP-04, COMP-05
**Success Criteria:**
1. Separate Obsidian Tasks profiles retain checkbox associations and supported writeback without duplicating TaskNotes inbox imports.
2. Todoist and Asana pass capability-specific synchronization and recovery checks.
3. Linear passes its supported synchronization and writeback checks.
4. Calendar-feed output retains the existing configured behavior.
**Plans:** TBD during phase planning

### Phase 6: macOS continuity and distribution
**Goal:** Deliver qualified portable packages while retaining the existing macOS application.
**Mode:** mvp
**Depends on:** Phase 5
**Requirements:** MAC-01, REL-01
**Success Criteria:**
1. The existing macOS app runs manual/automatic synchronization through the shared engine and retains Apple-only integrations.
2. Windows/Linux builds require no Apple frameworks; platform-specific dependencies remain optional.
3. Installation/build instructions reproduce the qualified native and Docker deployments.
4. The release support matrix names tested OS/CPU, TaskNotes and mtn versions and distinguishes verified behavior from unsupported capabilities.
**Plans:** TBD during phase planning

## Progress

| Phase | Plans Complete | Status | Completed |
|---|---|---|---|
| 1. Native TaskNotes and TickTick sync | 0/TBD | Not started | - |
| 2. Reliable lifecycle and recovery | 0/TBD | Not started | - |
| 3. TaskNotes CLI and HTTP parity | 0/TBD | Not started | - |
| 4. Continuous sync and Docker | 0/TBD | Not started | - |
| 5. Remaining portable integrations | 0/TBD | Not started | - |
| 6. macOS continuity and distribution | 0/TBD | Not started | - |

## Coverage

38 of 38 approved requirements mapped exactly once. Implementation and live acceptance have not started. Research references: [summary](research/SUMMARY.md), [TickTick API](research/TICKTICK.md).

