# TickTick official API findings

Reviewed 2026-11-30. Documentation only; no authenticated requests or task changes.

## Official source and retrieval

The portal's JavaScript embeds `/docs/index.html`; its Docsify configuration loads `/docs/openapi.md`. The underlying [official Markdown](https://developer.ticktick.com/docs/openapi.md) is accessible even when the portal route fails. [Rendered documentation](https://developer.ticktick.com/docs/index.html#/openapi).

## Findings affecting Remindian

- `POST /open/v1/task/completed` retrieves completed tasks, filtered by optional project IDs and inclusive completion-time boundaries. Each response contains at most 200 tasks. This section provides no pagination cursor or offset.
- ProjectData defines its tasks as unfinished tasks. Project-data retrieval alone therefore cannot establish completion history.
- OAuth authorization-code exchange and personal API tokens are documented. Personal tokens are created through the web app's Account settings. OAuth requires a configured redirect URI. The token exchange documents only the authorization-code grant; no refresh-token contract or expiry duration was found.
- Task completion has a dedicated endpoint. The update-task parameter table does not document a top-level status input or an explicit reopen operation. A status in a response is not proof of write support.
- Recurrence fields are documented, including repeatFlag and repeatFrom in the Task definition; occurrence identity and retry behavior still need qualification.
- Project listing documents offset/limit pagination. No general request-rate limit was found in this document.

## Architecture implications (inferences)

Combine active project tasks with explicit completed-task retrieval before reconciliation. Persist completion progress and deduplicate overlapping time windows. A response reaching 200 tasks must not be considered complete: subdivide windows/projects where possible and report unresolved saturation, including identical completion timestamps. Missing tasks alone remain insufficient evidence of deletion.

Personal-token authentication could simplify single-user Docker setup; it is an option for requirements review, not an approved replacement for OAuth. Keep reauthorization available rather than promising refresh-token support.

Live acceptance must cover completion readback, dense completion history, recurrence, reopening capability, and credential lifecycle. The documentation access gap is resolved; these behavior checks remain.
