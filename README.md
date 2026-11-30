# MCP Servers Explained + Descope (video build)

Three versions of the same "notes" MCP server, built in the order you show them on camera.

- Script: `script.md` (theory fully scripted, build + Descope as bullets)
- Brand-facing script (Google Doc): https://docs.google.com/document/d/1PCnNyEp0rB_m-_FViT_pYCKwViQmGUElSLTVpRmpPqQ/edit
- Theory slide deck: `presentation/index.html` (open locally, arrows to move, F for fullscreen) or https://clever-opera-nnya.here.now/

| File | What it is | Auth |
|---|---|---|
| `v1_local.py` | stdio server, Claude/Cursor launch it as a subprocess | none (local only) |
| `v2_remote.py` | same tools over Streamable HTTP at `http://localhost:8000/mcp` | none; do not expose publicly |
| `v3_auth.py` | same tools, protected by Descope, notes stored per user, scopes per tool | Descope OAuth 2.1 |
| `test_client.py` | terminal client; `--oauth` triggers the browser login flow | |
| `notes_db.py` | SQLite helper shared by all three | |

Versions pinned on purpose: `fastmcp<4` and `mcp<2`, because `descope-mcp` 0.1.0 still imports
`FastMCP` from the old `mcp.server` path and breaks on `mcp` 2.x. Already done in `pyproject.toml`.

## Setup

```bash
uv sync
cp .env.example .env
```

Choose the server version that matches the client:

- **v1** is local stdio. The client starts the server on the same machine.
- **v2** is remote HTTP without authentication. Keep it on a trusted development network only.
- **v3** is the authenticated HTTP server for remote access and per-user notes.

## v1: local (stdio)

The workspace [`.vscode/mcp.json`](./.vscode/mcp.json) includes a `notes-local` server that starts
`v1_local.py` with `uv`. Open this repository in VS Code, then start `notes-local` from the MCP
Servers view or Command Palette.

For Claude Desktop, add a local stdio server to
`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS:

```json
{
  "mcpServers": {
    "notes": {
      "command": "/opt/homebrew/bin/uv",
      "args": [
        "run",
        "--directory",
        "/absolute/path/to/notes-mcp-server",
        "v1_local.py"
      ]
    }
  }
}
```

Replace the directory with the repository's absolute path, save, and restart Claude Desktop. This
launches the server locally and uses the `notes.db` beside the project. Installing this local setup
on another computer starts another server and uses that computer's database; it does not share notes.

Or from the terminal, no editor needed:

```bash
uv run test_client.py --url v1_local.py
```

## v2: remote, no auth

```bash
uv run v2_remote.py
```

```bash
uv run test_client.py
```

The endpoint is `http://localhost:8000/mcp`; the workspace MCP config has a `notes-remote` entry for it. The server binds to all network interfaces, but it has **no authentication**: anyone who can reach it can list, add, or delete notes. Do not expose v2 to the public internet or use it for sensitive data. A machine on a trusted LAN can use the host machine's LAN address, but that still gives every reachable device access.

## v3: Descope

### Console (one time, about 2 minutes)

1. Sign up at https://www.descope.com (Free Forever tier) and open the console.
2. **Agentic Identity Hub -> MCP Servers -> + MCP Server**. Name it `notes`.
3. **MCP Server URL**: `http://localhost:8000/mcp` (change to the public URL when you deploy). This becomes the `aud` claim.
4. **Client registration**: enable **Dynamic Client Registration (DCR)** and **CIMD**. This is what lets Cursor / Claude register themselves.
5. **Scopes**: add
   - `notes:read`, consent text "Read your notes"
   - `notes:write`, consent text "Create and delete your notes"
   Leave both optional so you can demo denying one on the consent screen.
6. Create a server-side **Management Key** for this project. Use **Static Secret**, choose the
   project-specific **Authentication** role, and do not grant **Full Access**. Keep the generated
   value private.
7. Expand **Connect your MCP server to Descope** and copy the **Well-Known URL**.
8. Put the Well-Known URL and Management Key in `.env` as `DESCOPE_CONFIG_URL` and
   `DESCOPE_MANAGEMENT_KEY`. Set `MCP_SERVER_URL` to the exact MCP endpoint, ending in `/mcp`.

### Run

```bash
uv run v3_auth.py
```

The server checks that `DESCOPE_MANAGEMENT_KEY` is present at startup. `v3_auth.py` uses it to create
a Descope client for token validation; it passes that client and `MCP_SERVER_URL` as the expected
token audience. The URL in `.env` must match the **MCP Server URL** configured in Descope.

### Test authentication and scopes

First send a request without a token to the v3 endpoint:

```bash
curl -i -X POST "http://localhost:8000/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Expect `401 Unauthorized` and a `WWW-Authenticate` header pointing at the protected-resource metadata.
Then authenticate a client and call `whoami`; it should return the caller's `user_id`, `client_id`,
and granted scopes. The server logs the client ID and scopes, but never the raw access token.

Call `list_my_notes` to test `notes:read`. Call `add_a_note` or `delete_a_note` to test
`notes:write`. To test scope enforcement, grant only `notes:read` in consent and try a write tool;
the tool should report `insufficient_scope`.

```bash
uv run test_client.py --oauth
```

### Connect Claude Desktop remotely

Claude's remote custom connector must reach the server over public HTTPS on port 443. A
`localhost` or private LAN URL is not reachable by Claude's cloud connector. For local development,
use a temporary HTTPS tunnel or a public HTTPS reverse proxy. **Only tunnel v3**, never the
unauthenticated v2 server.

For a temporary Cloudflare Tunnel:

```bash
cloudflared tunnel --url http://localhost:8000
```

Set `MCP_SERVER_URL` in `.env` and **MCP Server URL** in the Descope Console to the same
`https://<tunnel-hostname>.trycloudflare.com/mcp` URL, then restart `v3_auth.py`. Keep both the
server and tunnel running. Temporary tunnel URLs can change when restarted; update both settings
when they do.

In Claude, go to **Customize → Connectors → Add custom connector**, enter the HTTPS `/mcp` URL,
connect, and complete the Descope sign-in and consent flow. You do not add a remote connector to
`claude_desktop_config.json`. That JSON is for local servers Claude launches on that machine.
Plugins/extensions and connectors are related but different: a plugin or desktop extension can
package capabilities or a local MCP server; a connector links Claude to a remote service.

For a persistent deployment, use a stable domain with HTTPS (port 443) and a reverse proxy such as
Caddy or nginx. Keep the SQLite database on the server host; v3 partitions notes by authenticated
user.

### Things to demo once logged in

- `whoami` shows the user ID, OAuth client ID, and granted scopes. The client ID may be an opaque
  identifier; match it to the registered client in Descope's MCP Server Clients list.
- Log in as a second user (incognito) and show the notes are different: per-user data from the `sub` claim, zero extra code.
- On the consent screen approve only `notes:read`, then try `add_a_note`: you get the MCP-spec `insufficient_scope` error
  from `require_scopes`, and the client can re-prompt for the missing scope.
- Console -> MCP Servers -> notes -> Clients: see Cursor / Claude registered, revoke one, watch it get kicked out.

### Bonus: GitHub via Connections (optional)

1. **Agentic Identity Hub -> Connections -> + Connection -> GitHub**, follow the prompt to create a GitHub OAuth app,
   scope `repo` or `read:user`. Note the Connection id.
2. Under the `notes` MCP server scope `notes:read`, add that GitHub connection as a **connection scope** so the user
   connects GitHub during consent.
3. `GITHUB_CONNECTION_ID=<id>` in `.env`, restart. The `my_github_repos` tool appears. The server never sees a
   long-lived GitHub token; `get_connection_token` hands it a fresh one per call.

## Verify before filming

- Confirm the token audience and the configured **MCP Server URL** match. Do not disable audience
  validation to work around a mismatch; use the same public `/mcp` URL in `.env` and the Descope Console.
- Which registration method Cursor / Claude use today (DCR vs CIMD). Enabling both covers it.
