# SEQ00

SEQ00 is a film and VFX production-tracking platform: projects, shots (planlar), versions, timeline notes, comments, review approvals, shoot days and call sheets, crew and equipment, budgets, costs and todos.

This plugin bundles two things:

- a skill that tells Claude when and how to use the SEQ00 tools, and
- a remote MCP connector pointing at `https://mcp.seq00.com/mcp`.

There are no local scripts, hooks, executables or stored secrets in the plugin. Everything it does goes through the SEQ00 remote MCP server at `https://mcp.seq00.com` (host `mcp.seq00.com`).

## Install

In Claude Code:

```
/plugin install seq00 --marketplace candenizerun/seq00-claude-plugin
```

On claude.ai, add the plugin from the directory (or upload `seq00-plugin.zip` under Customize → Plugins), then connect the **SEQ00** connector as described below.

## Connect

After installing the plugin, open it in claude.ai under **Connectors** and connect the **SEQ00** connector. You sign in through SEQ00's OAuth 2.1 flow: enter your studio name (the subdomain you use, e.g. `ozlem` for `ozlem.seq00.com`), your username and your password on `mcp.seq00.com/oauth/login`. No API key or token is ever placed in the plugin files; authentication is handled by the connector.

Claude Code connects to the same server directly and runs the same OAuth sign-in when you authenticate the `seq00` server. To check which studio and user the connector is bound to, ask Claude to call `whoami` (it returns the studio name, slug, studio URL, username, full name and role). To switch studios, disconnect the SEQ00 connector and connect it again with the desired studio, username and password.

## Tools

**Reading (20):** `whoami`, `list_projects`, `list_shots(project_id, status?, limit?, cursor?)`, `list_pending_approvals(project_id?, limit?, cursor?)`, `get_shot(shot_id)`, `list_versions(shot_id, limit?, cursor?)`, `get_version_status(version_id)`, `list_timeline_notes(shot_id, status?, limit?, cursor?)`, `list_version_comments(version_id, limit?, cursor?)`, `list_users(q?, limit?, cursor?)`, `search(query, limit?, cursor?)`, `get_version_qc(version_id)`, `list_budget(project_id, status?, limit?, cursor?)`, `get_project_cost(project_id)`, `list_shoot_days(project_id?, limit?, cursor?)`, `get_call_sheet(day_id)`, `list_leaves(user_id?, status?, limit?, cursor?)`, `list_work_sessions(project_id?, user_id?, limit?, cursor?)`, `get_producer_briefing`, `list_todos(project_id?, assignee_id?, include_done?, limit?, cursor?)`.

**Writing (17):** `create_shot`, `update_shot`, `add_timeline_note`, `add_version_comment`, `review_version` (supervisor and above: approve marks the version approved and the shot "Tamamlandı"; reject sets the shot "Revize"), `add_version_from_url(shot_id, video_url, note?)` (public HTTPS video URL; supervisor and above or the shot's assigned artist), `create_version_upload(shot_id, filename?, note?)` (returns a single-use upload URL valid for 15 minutes; POST the file with `curl -F "video=@/path/file.mp4" "<upload_url>"` or open the URL in a browser; the response contains the new version id), `add_version_from_base64(shot_id, video_base64, filename?, note?)` (small clips up to 8 MB passed inline), `delete_version(version_id)` (admin; permanent — removes the version, its comments, share/compare/review references and stored media), `create_project` (admin), `delete_shot` (supervisor and above; soft delete to trash), `resolve_timeline_note` (artist and above), `update_custom_fields` (supervisor and above), `create_client_review_link` (supervisor and above; creates a public review link for a shot or project), `add_shot_to_shoot_day`, `add_shoot_day_crew`, `update_equipment_status` (supervisor and above).

All video upload methods transcode the file to a 720p review proxy and a thumbnail, create a version with status `pending`, do not keep the original file, and charge the studio's video upload token cost when the studio has a finite token balance.

Lists are paginated, with at most 50 items per page. The studio, user and role are taken only from the signed-in token and are re-checked against the studio database on every request. Non-supervisor roles only see their own leave records and work sessions.

## Data handling

The connector reads and writes production data inside the user's own SEQ00 studio: projects, shots, versions, comments, timeline notes, review decisions, shoot days and call sheets, crew and equipment, budgets and cost data, leave records, work sessions, todos, custom field values and client review links. Video versions are stored as a 720p review proxy and a thumbnail inside the studio's SEQ00 storage (SEQ00's server, or Cloudflare R2 when the studio has cloud storage enabled); the original file is discarded after transcoding. When you ask it to add a version from a URL, the server downloads the video file from the public HTTPS URL you provide; when you ask for an upload link, the video file is uploaded directly from your machine to the single-use `https://mcp.seq00.com/upload/<token>` endpoint (valid 15 minutes); for inline base64 uploads the file content is sent inside the MCP tool call. No other data is sent to those hosts or to any other third-party service, and the plugin collects no telemetry. Requests to SEQ00 go only to `mcp.seq00.com` (`/mcp`, `/upload/<token>`, OAuth metadata, `/register`, `/authorize`, `/oauth/login`, `/token`) and the user's own SEQ00 studio database on SEQ00's server. The server stores OAuth tokens only as SHA-256 hashes. Data written through the connector stays in your SEQ00 studio's database until you or a studio administrator deletes it there. OAuth access tokens expire after one hour and refresh tokens after 30 days. To disconnect, remove the SEQ00 connector in claude.ai or uninstall the plugin. See the SEQ00 privacy policy (https://seq00.com/kvkk) and terms of service (https://seq00.com/kullanim-kosullari).

## Support

Documentation: https://seq00.com/en/panel. Support and contact: https://seq00.com/en/press (contact@seq00.com).

## License

Proprietary — © 2026 SEQ00. All rights reserved; the plugin files are licensed for use with the official SEQ00 connector only. See LICENSE.
