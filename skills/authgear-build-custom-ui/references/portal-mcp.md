# Authgear Portal MCP server

The Authgear Portal can run an MCP server that lets an agent read and replace a project's `authgear.yaml` on the user's
behalf. If the user has it connected, use it instead of asking them to paste the config or change settings in the
Portal by hand. If it isn't connected, offer once to connect it ([Connecting it](#connecting-it)); if the user declines,
follow the Portal instructions in SKILL.md.

Spec (read it for the current tools, inputs and errors):
https://raw.githubusercontent.com/authgear/authgear-server/main/docs/specs/portal-mcp.md

## Detecting it

Look for tools named `list_projects`, `get_project_config` and `update_project_config`, whose descriptions mention
Authgear projects and `authgear.yaml`. The MCP client may prefix the names (e.g. `mcp__authgear__get_project_config`);
the server calls itself `authgear-portal`. Never write the server URL into the generated project.

- **Read** (`list_projects`, `get_project_config`) needs the `projects:read` scope. **Write** (`update_project_config`)
  needs `projects:read` and `projects:write`.
- If a call fails with an authorization error, ask the user to reconnect or re-authorize the server in their agent
  (e.g. `/mcp` in Claude Code). If they'd rather not, or the token lacks `projects:write`, fall back to the Portal path
  for that action.

## Connecting it

If the tools aren't there, offer it once, at step 1a before asking for the config. AskUserQuestion, e.g. "Connect the
Authgear Portal MCP server (Recommended)": the agent reads your config and makes the needed changes itself, asking you
before each change; or "Paste the config instead". On "Connect", tell the user:

- **Server URL:** their Portal's address followed by `/api/mcp`. For Authgear Cloud the Portal is
  `https://portal.authgear.com`, so the URL is `https://portal.authgear.com/api/mcp`. Self-hosted: their own Portal's
  origin, and their operator must have enabled it (`authgear-portal internal mcp setup`, see the spec).
- **Transport:** Streamable HTTP. **Authorization:** OAuth. The agent opens a browser, they sign in with their Portal
  account and approve the scopes. Approve both, so the agent can make changes (`projects:write`) as well as read.
- **How to add it** in the agent they're using, for example:
  - Claude Code: `claude mcp add --transport http authgear-portal https://portal.authgear.com/api/mcp` (they can run it in
    this session as `! claude mcp add …`), then `/mcp` → authgear-portal → Authenticate.
  - Other agents: their agent's docs for adding a remote (HTTP) MCP server; look them up if the user asks.

Then check that the tools are available. Some agents only load a new server after a restart; if so, tell the user to
restart and run the skill again (nothing has been built yet at step 1a). If connecting fails or the user gives up, fall
back to pasting the config.

## Choosing the project

Call `list_projects`. It returns each `project_id` and `public_origin`.
- One project: use it and say which.
- Several: ask with AskUserQuestion, one option per project (label = project ID, description = public origin). With
  more than four, offer the four most likely (e.g. one whose origin the user mentioned) and let them type the ID under
  "Other".
- None: the account collaborates on no project. Ask the user to create one in the Portal or connect with another account.

Record the project ID in the manifest (`authgearProjectId`), so update runs don't ask again.

## Reading the config

`get_project_config` returns the stored `authgear.yaml` (not the effective config with defaults filled in) and a
`checksum`. That is exactly what step 1a asks the user to copy from Advanced → Edit Config, so use it as the config.
Read it again whenever the user says they changed something in the Portal, rather than asking them to paste it.

## Changing the config

`update_project_config` replaces the **whole** file. Every change follows these rules:

1. **Only change what the Custom UI needs**, and only the kinds of change listed below. Never touch `id`, and never
   "tidy up" unrelated parts of the config.
2. **Read first.** Call `get_project_config` right before editing. Edit that text minimally (keep the order, formatting
   and every other key as they are); don't re-serialize the whole document.
3. **Confirm first.** Explain the change in plain words (e.g. "add a test client named *Custom UI (localhost)* that
   redirects to `http://localhost:5173/login`") and show the YAML diff of the changed part. Then ask with AskUserQuestion:
   "Apply it (Recommended)" / "Don't apply; I'll change it in the Portal". On the second answer, give the Portal path as
   in SKILL.md. One confirmation can cover several changes made together.
4. **Write with the checksum** from the read. Then tell the user what changed.
5. **On errors**, follow the tool's error text:
   - Checksum mismatch: someone else changed the config. Read it again, reapply the same edit, and ask again only if the
     edit itself had to change.
   - Validation error: fix it only if it's in your change. If it points elsewhere, stop and tell the user.
   - A secret is needed: secrets can't be set through MCP. Send the user to the Portal for that setting.
   - `custom ui is disallowed`: Custom UI isn't on their
     plan; ask them to contact Authgear support.

## What the agent may change through MCP

| Change | When | Notes |
|---|---|---|
| Add a flow definition to `authentication_flow` | Step 1a / update mode, a needed flow isn't defined | The drafted YAML from step 1a. Never edit or remove the user's existing flows. |
| Create a **test client** | Step 5 | Model it on what the Portal's Create Application screen writes for an SPA (`portal/src/graphql/portal/CreateOAuthClientScreen.tsx`): a random hex `client_id`, a `name` saying it's for local Custom UI testing, `x_application_type: spa`, `redirect_uris`, `grant_types`, `response_types`, plus `x_custom_ui_uri` = the local entry URL. |
| Set a client's Custom UI URI (`x_custom_ui_uri`) | Step 5 (test client), step 7 (production clients) | Never point a production client at `localhost`. |
| Create the app's client | Step 1d, no client exists | Only with the app type and redirect URIs from the user; otherwise send them to Portal → Applications. |
| Add native apps (`x_native_apps`) | Hand-off, passkeys in a native app's WebView | Needs the iOS/Android app details from the user. |

Everything else stays in the Portal or with the user: OAuth providers and anything else that needs a secret,
email/SMS templates, domains, the plan, and settings with no Portal UI (such as the flow allowlist), which SKILL.md says
not to mention. After the user changes something in the Portal, read the config again through MCP.
