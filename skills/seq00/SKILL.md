---
name: seq00
description: Work inside the user's SEQ00 studio (film/VFX production tracking). Use when the user mentions SEQ00, their studio, projects, shots, versions, pending approvals, timeline notes, or production tracking, or asks to list projects, list shots, check what is waiting for review, create or update a shot, add a timeline note or version comment, or approve/request changes on a version.
---

SEQ00 is a film and VFX production-tracking platform. The `seq00` MCP connector exposes the user's SEQ00 studio through these tools:

- Read: `list_projects`, `list_shots(project_id, status?)`, `list_pending_approvals(project_id?)`
- Write: `create_shot`, `update_shot`, `add_timeline_note`, `add_version_comment`, `review_version`

The studio, user and role come from the connector's OAuth sign-in. Never ask for or pass a studio, user or role parameter; the tools do not accept them.

## How to work

1. **Orient first.** Call `list_projects` to see the studio's projects. When the user names a project loosely, match against project names from this list instead of guessing ids.
2. **Drill down with `list_shots`.** It needs `project_id`. Pass `status` when the user asks for a particular state (for example "in progress" or "waiting"). Summarize the shot list by name, status, priority, assignee and due date instead of pasting raw JSON.
3. **Approvals.** Use `list_pending_approvals` (optionally with `project_id`) to show versions waiting for review, with shot name, version number, uploader and note. When the user decides on one, call `review_version` with `action: "approve"` or `"reject"` and an optional comment.
4. **Pagination.** Lists return at most 50 items and a `next_cursor` when there is more. Fetch the next page only when the user needs it, and say when results are partial.
5. **Writes need confirmation.** Before `create_shot`, `update_shot`, `add_timeline_note`, `add_version_comment` or `review_version`, state exactly what will change and get the user's agreement unless they already gave clear instructions for that exact action. `review_version` with `approve` sets the version to approved and the shot status to "Tamamlandı"; `reject` sets the shot status to "Revize". Mention this consequence before approving or rejecting.
6. **Read before you write.** Update an existing shot or note only after fetching the current shot list/version details, so ids, statuses and names are real values from this session.
7. **Duplicates.** `add_timeline_note` is idempotent: the same shot, time and text returns `duplicate: true` with the existing note id. Report it as already present instead of creating a second note.
8. **Roles and errors.** Each tool enforces the signed-in user's role on the server (for example, only supervisors and above can create shots or review versions; artists can add notes and comments). If a call fails with a permission error, say the role is not permitted for that action and do not retry with different parameters. If the connector is not connected or returns an authentication error, tell the user to connect the SEQ00 connector and sign in with their studio, username and password.

## Good output

- Keep answers short and scannable: a one-line result, then a small table or bullet list.
- Use the studio's real terminology: projects, shots (planlar), versions, timeline notes, approvals.
- For timeline notes and comments, include the timecode when the tool returned one.
- Never invent project ids, shot ids, version ids or statuses. If the data is not in a tool result, say so.
