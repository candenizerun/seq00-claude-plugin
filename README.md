# SEQ00

SEQ00 is a film and VFX production-tracking platform: projects, shots (planlar), versions, timeline notes, comments and review approvals.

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

Claude Code connects to the same server directly and runs the same OAuth sign-in when you authenticate the `seq00` server.

## Tools

Reading: `list_projects`, `list_shots(project_id, status?, limit?, cursor?)`, `list_pending_approvals(project_id?, limit?, cursor?)`.

Writing: `create_shot` (supervisor and above), `update_shot` (supervisor and above; an assigned artist may update only the status), `add_timeline_note` (artist and above), `add_version_comment` (artist and above), `review_version` (supervisor and above: approve marks the version approved and the shot "Tamamlandı"; reject sets the shot "Revize").

Lists are paginated, with at most 50 items per page. The studio, user and role are taken only from the signed-in token and are re-checked against the studio database on every request.

## Data handling

The connector reads and writes production data inside the user's own SEQ00 studio: projects, shots, versions, comments, timeline notes, review decisions and related activity. Requests go only to `mcp.seq00.com` (`/mcp`, OAuth metadata, `/register`, `/authorize`, `/oauth/login`, `/token`) and the user's own SEQ00 studio database on SEQ00's server; nothing is sent to any other third-party service and the plugin collects no telemetry. The server stores OAuth tokens only as SHA-256 hashes. Data written through the connector stays in your SEQ00 studio's database until you or a studio administrator deletes it there. OAuth access tokens expire after one hour and refresh tokens after 30 days. To disconnect, remove the SEQ00 connector in claude.ai or uninstall the plugin. See the SEQ00 privacy policy (https://seq00.com/kvkk) and terms of service (https://seq00.com/kullanim-kosullari).

## Support

Documentation: https://seq00.com/en/panel. Support and contact: https://seq00.com/en/press (contact@seq00.com).

## License

Proprietary — © 2026 SEQ00. All rights reserved; the plugin files are licensed for use with the official SEQ00 connector only. See LICENSE.
