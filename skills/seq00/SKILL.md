---
name: seq00
description: Work inside the user's SEQ00 studio (film/VFX production tracking). Use when the user mentions SEQ00, their studio, projects, shots, versions, approvals, timeline notes, shoot days, call sheets, budgets, costs, todos or crew, or asks to list or inspect projects, shots, versions, approvals, notes, comments, QC reports, budgets, costs or shoot days; to create or update shots, create a project, add timeline notes or version comments, approve or reject a version, resolve a note, set custom fields, add shots or crew to a shoot day, update equipment status, or create a client review link.
---

SEQ00 is a film and VFX production-tracking platform. The `seq00` MCP connector exposes the user's SEQ00 studio through these tools:

Reading: `list_projects`, `list_shots`, `list_pending_approvals`, `get_shot`, `list_versions`, `list_timeline_notes`, `list_version_comments`, `list_users`, `search`, `get_version_qc`, `list_budget`, `get_project_cost`, `list_shoot_days`, `get_call_sheet`, `list_leaves`, `list_work_sessions`, `get_producer_briefing`, `list_todos`.

Writing: `create_shot`, `update_shot`, `add_timeline_note`, `add_version_comment`, `review_version`, `create_project`, `delete_shot`, `resolve_timeline_note`, `update_custom_fields`, `create_client_review_link`, `add_shot_to_shoot_day`, `add_shoot_day_crew`, `update_equipment_status`.

The studio, user and role come from the connector's OAuth sign-in. Never ask for or pass a studio, user or role parameter; the tools do not accept them.

## How to work

1. **Orient first.** Call `list_projects` to see the studio's projects. When the user names a project loosely, match against project names from this list instead of guessing ids.
2. **Drill down with `list_shots`.** It needs `project_id`. Pass `status` when the user asks for a particular state. Summarize the list by name, status, priority, assignee and due date instead of pasting raw JSON.
3. **Shot details.** Use `get_shot` for one shot (description, camera/lens/focal length/aperture, dates, assignee, custom fields, counts, latest version). Use `list_versions`, `list_timeline_notes` (optional `status`: `open` or `done`) and `list_version_comments` for versions, notes and comments; `get_version_qc` for the Video QC verdict, score and findings.
4. **Teams and search.** `list_users` lists studio users (needed before assigning `assignee_id`). `search` finds projects, shots, comments and timeline notes by text.
5. **Production data.** `list_shoot_days` and `get_call_sheet` show shoot days with linked shots, crew, equipment and budget totals. `list_budget` and `get_project_cost` show budget items, approved/pending expenses, labor hours and cost by user and shot. `list_leaves`, `list_work_sessions`, `list_todos` and `get_producer_briefing` cover leave, work sessions, todos and the daily briefing. Non-supervisor roles only see their own leave and work sessions.
6. **Approvals.** Use `list_pending_approvals` (optionally with `project_id`) to show versions waiting for review. When the user decides, call `review_version` with `action: "approve"` or `"reject"` and an optional comment.
7. **Pagination.** Lists return at most 50 items and a `next_cursor` when there is more. Fetch the next page only when needed, and say when results are partial.
8. **Writes need confirmation.** Before any write (`create_shot`, `update_shot`, `add_timeline_note`, `add_version_comment`, `review_version`, `create_project`, `delete_shot`, `resolve_timeline_note`, `update_custom_fields`, `create_client_review_link`, `add_shot_to_shoot_day`, `add_shoot_day_crew`, `update_equipment_status`), state exactly what will change and get the user's agreement unless they already gave clear instructions for that exact action. Mention consequences: `review_version` approve sets the version approved and the shot "Tamamlandı", reject sets it "Revize"; `delete_shot` moves the shot to the trash (soft delete); `create_project` requires an admin account; `create_client_review_link` creates a public review link (share it only when asked); `add_shoot_day_crew` refuses a user with an approved leave on that date unless `force=true`.
9. **Read before you write.** Fetch current data (shot, versions, notes, shoot day) before updating so ids, statuses and names are real values from this session.
10. **Duplicates.** `add_timeline_note`, `add_shot_to_shoot_day`, `add_shoot_day_crew` and `resolve_timeline_note` are idempotent: repeating the same action returns the existing row or `changed: false` instead of creating duplicates. Report it as already present.
11. **Roles and errors.** Each tool enforces the signed-in user's role on the server (for example, only admins create projects; only supervisors and above create/update shots, delete shots, review versions, update custom fields, create review links or edit shoot day crew/equipment/shots; artists can add notes/comments and resolve notes). If a call fails with a permission error, say the role is not permitted and do not retry with different parameters. If the connector is not connected or returns an authentication error, tell the user to connect the SEQ00 connector and sign in with their studio, username and password.

## Good output

- Keep answers short and scannable: a one-line result, then a small table or bullet list.
- Use the studio's real terminology: projects, shots (planlar), versions, timeline notes, approvals, shoot days (çekim günü), call sheet, crew, equipment, budget, labor.
- For timeline notes and comments, include the timecode when the tool returned one.
- Never invent project ids, shot ids, version ids, statuses, amounts or dates. If the data is not in a tool result, say so.
