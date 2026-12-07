---
name: authgear-build-custom-ui
description: Build or update Authgear Custom UI from authentication_flow YAML. Triggers on custom login page, authflow, deploy Custom UI. Keep the original step 1–2 questions (yaml, flows, framework, deploy, project). On a new project, the first message states where to copy authgear.yaml (Portal Advanced → Edit Config) and asks the user to paste it. Never scan the workspace for that file. After the screen plan, show assets/layouts/layout-picker.html in the chat, filled with the user's materials. The first view is the three layouts, with none selected. After the user clicks one, the same HTML shows the adjustment controls. If there is no picture, extend the logo into the side graphic; do not draw unrelated circles. Do not open a separate file or browser, do not ask those visual choices with a question widget, and do not generate PNGs.
---

# Authgear Custom UI

Builds a Custom UI web app that talks to Authgear's **Authentication Flow API**
for exactly the flows described in the user's `authentication_flow` YAML, then
deploys it. When the user later changes the YAML, the same skill diffs it
against what was built and updates only what changed.

How it works end-to-end:

```
User's app → Authgear /oauth2/authorize?client_id=…
  → Authgear redirects the browser to the project's Custom UI sign-in page (ui.custom_ui_endpoints.authentication;
    a client's own x_custom_ui_uri overrides it) with the
    authorization query appended (x_ref, client_id, redirect_uri, state, ui_locales, …)
  → Custom UI creates a flow: POST {endpoint}/api/v1/authentication_flows {type, name, url_query}
  → Custom UI renders whatever action the response asks for, POSTs input to /states/input, repeats
  → action.type == "finished" → window.location.href = action.data.finish_redirect_uri
    (account_recovery is created without x_ref, so it finishes with no finish_redirect_uri and shows a
     success screen; see ui-implementation.md §3)
  → Authgear completes OIDC and redirects back to the user's app

Emailed/SMS links (password reset, login link approval) open the project's Custom UI pages in
ui.custom_ui_endpoints (account_recovery, login_link) if set, otherwise Authgear's own pages.
```

## New project — first message to the user

If there is no `.authgear/manifest.json` with `"skill": "authgear-build-custom-ui"`:

1. If the Authgear Portal MCP server is connected, skip this message and read the config through it (step 1a). Otherwise paste **USER-FACING COPY** below into the chat, plus one line recommending the Portal MCP server (step 1a). Translate it into the user's language when they don't write English. The Portal path is part of that message. Do not shorten it, and do not turn “where do I copy the yaml” into a question option.
2. Do **not** search the workspace, parent folders, or sibling projects for `authgear.yaml`. The user pastes it in the chat. A file already on disk does not count.
3. Do **not** open a question widget on this first reply. Steps 1a–1d stay exactly as in step 1 below. Question widgets there are only the original ones: flow names from the yaml, framework, deploy, styling, components, project location. The screen plan is confirmed with a question widget, as in the original skill. Apple and the default phone country code stay in a question widget, in their own reply before that list. Apple still accepts another approach typed by the user.
4. After the screen plan, follow `references/design-guidance.md`: show `assets/layouts/layout-picker.html` in the chat. The first view is the three unselected layouts. Adjustment appears only after the user clicks one. If there is no picture, extend the logo; do not draw unrelated circles. Do not open a separate file or browser, generate PNGs, or ask those visual choices with a question widget.
5. Then continue from step 0 below.

### USER-FACING COPY

Paste it as written, translated into the user's language when they don't write English. Keep `authgear.yaml`, the
Portal menu path and the URL path unchanged.

```text
I've loaded the Authgear Custom UI skill. Login flows, framework, deploy, and project name still use the original questions.

Please paste the whole authgear.yaml. In the Portal, open the project, then Advanced → Edit Config (/project/<project id>/edit-config). That editor is the full file. Copy it as-is; you don't need to edit or save on that page. If you're self-hosted, share the authgear.yaml from the deployment.

After that I'll follow the original steps: which flow each entry uses, framework, deploy target, styling, component library, and project name, then the screen plan. After that I'll show three layouts in the chat — form in the center, picture on the left, or picture on the right — with none selected. After you click one, that same view lets you adjust roundness, density, font, and light or dark. If you didn't give a picture, I'll extend the logo instead of adding unrelated decoration. Paste back the result it copies. Say so later if you want anything else changed.
```

## Principles

- **Build for the YAML you are given, not for every possible YAML.** Only implement
  the steps, identifications and authentications that the user's flows can reach.
  Keep the code simple and readable; don't build a generic engine.
- **The server response is authoritative at runtime.** The YAML tells you which
  screens to build; at runtime, always dispatch on the response's `action.type`,
  `action.data.type`, `action.identification` / `action.authentication` and the
  `options` array — never assume the next step from the YAML alone (e.g. `optional`
  authenticate steps, 2FA the user hasn't enrolled, `change_password` when not due,
  and `account_linking` can add or skip screens).
- **Ask questions with AskUserQuestion, never as a numbered list in prose.** On a new project, the first reply is only the **USER-FACING COPY** above. Do not open a question widget in that reply. The screen plan uses AskUserQuestion. Whenever an answer can be offered as choices
  (yes/no, confirming a value read from the config, picking from a list), use AskUserQuestion. Batch up to 4 related
  questions per call, 2–4 options each, the recommended option first. "Other" is added automatically, so the user can
  always type something else. The question text is only the question, one sentence. The
  intake summary is never inside the widget — it lives only in the assistant message. Do not report a workspace search for `authgear.yaml`. Not in question text or option descriptions. Option descriptions are one short line. Do not use options to
  restate the whole process; the summary already did that. Read values from the config instead of asking whenever you can,
  and offer them as the recommended option to confirm. Only answers that can't have options (e.g. the project name)
  are asked in plain text, one short question per message, after the structured questions.
- **Match the user's language.** First infer the language the user is using in their latest prompt, then reply in that
  same language; do not default to English. Traditional Chinese and Cantonese are examples of languages the user may use,
  not a fixed list or a separate language-selection rule. For mixed-language prompts, use the dominant language, or follow
  an explicit language preference. Translate question text, option labels, explanations, warnings, and hand-off
  instructions into that language. Keep code, file paths, YAML keys, API names, and unavoidable technical terms
  unchanged; do not translate them in a way that makes them unusable.
- **Layout, after the original steps.** The first message only points ahead. After the screen plan, follow `references/design-guidance.md`: show `assets/layouts/layout-picker.html` in the chat. The first view is Center / Left / Right with nothing selected. Adjustment appears only after they click one. If there is no picture, extend the logo into the graphic; do not draw unrelated circles. Do not open a separate file or browser, ask those visual choices with a question widget, or generate PNGs. Further visual changes wait for the user to ask.
- **Don't use a canned template. Look up the current way to scaffold.** Before
  scaffolding or deploying, read the official docs on the web (Vite, React,
  Cloudflare, …) and use their current recommended commands and config.
  The framework and deploy references here list *what must be true*; the
  live docs decide *how* to set it up today.
- **Always read the upstream sources; never work from a copy.** The references in this skill
  *link* to authgear-server's specs and source code (raw GitHub URLs), so you always read the
  latest version. Fetch the linked files before implementing. The references only add what
  upstream doesn't say: the workflow, the review checklist, and errata where the spec and the
  server disagree. If an erratum no longer matches upstream, trust upstream.
- **Prefer the project's Custom UI pages (`ui.custom_ui_endpoints`) over per-client Custom UI URIs.** Production uses
  `authentication` (sign-in), plus `account_recovery` / `login_link` for link pages: one setting that covers every
  client, including ones added later. Use a client's own Custom UI URI (`x_custom_ui_uri`) only for the localhost test
  client (step 6), so real users are never sent to `localhost`, or when the user explicitly wants different clients on
  different UIs. Both are rejected with "custom ui is disallowed" when Custom UI isn't on the plan; switching from one
  to the other doesn't get around that.
- **Never ask the user to edit raw config keys.** Most users don't know how to, and it's easy to break the project.
  Read the config to learn things, but when a setting must change, tell the user **where in the Portal** to change it,
  using the Portal's labels:
  - A client's Custom UI URI (`x_custom_ui_uri`, used for the test client): **Applications → (the client) → Custom UI →
    Custom UI URI**. If that section is missing, Custom UI isn't on their plan; they contact Authgear support.
  - Native apps for passkeys in WebViews (`x_native_apps`): **Applications → (the native app client) → Passkeys & passwords
    in mobile apps → Add iOS app / Add Android app**. It only takes effect on a custom domain.
  - Settings with **no Portal UI**, such as the flow allowlist (`x_authentication_flow_allowlist`) and flow groups: don't
    mention them to the user and don't ask them to change them. Work within them (e.g. only offer flows the client is
    allowed to create).
  - The exceptions are settings the Custom UI needs that have no Portal UI, so they can only be changed in
    **Advanced → Edit Config**: the flow definitions (step 1a), and the project's Custom UI pages (`ui.custom_ui_endpoints`,
    step 8). With the Portal MCP server, apply them yourself after confirmation. Without it (the user chose to paste the
    config at step 1a), give the user the exact YAML, say where in the file it goes, and offer to walk them through it.
    Don't offer MCP again mid-run.

  Keep the raw key names out of what you say to the user; they're for you, to read the config and the source.
- **Use the Authgear Portal MCP server if it's connected.** If the agent has its tools (`list_projects`,
  `get_project_config`, `update_project_config`), read the config through it instead of asking the user to paste it, and
  make the config changes this skill needs (flow definitions, the test client, Custom UI URIs and pages, native apps) yourself
  instead of sending the user to the Portal. **Confirm each change with the user first.** Follow
  `references/portal-mcp.md`. It only covers `authgear.yaml`: secrets (e.g. OAuth providers), templates and domains
  still go through the Portal. If it isn't connected, recommend connecting it **once, at the start** (step 1a;
  `references/portal-mcp.md` → Connecting it). If they decline, use the Portal paths above for the rest of the run and
  don't ask again: MCP servers usually can't be added in the middle of a session.
- **Commit step by step, in the generated project.** Don't leave all the work unstaged for one commit at the end. Commit
  each completed, working unit as you go, so the user can review, bisect and revert:
  - New project: if the project isn't inside a git repository, run `git init` when scaffolding (step 4). If it's inside the
    user's existing repository and there are uncommitted changes there, ask before committing anything.
  - Commit points: the scaffold (step 4); the API client and flow runner; each entry flow or group of related screens
    (step 5); fixes from verification (step 6); `.authgear/` (step 7); deploy config (step 8). In an update run, commit
    each change in the agreed change plan, then the updated `.authgear/`.
  - Each commit builds, type-checks and passes the unit tests. Stage only the files of that step (no `git add -A` that sweeps in unrelated files),
    never commit `.env.local` or other secrets, and write a message saying what the step did.
  - Commit to the current branch. Never push, and never rewrite history (amend, rebase, force) unless the user asks.
  Key sources:
  - API reference: https://raw.githubusercontent.com/authgear/authgear-server/main/docs/specs/authentication-flow-api-reference.md
  - Flow concepts: https://raw.githubusercontent.com/authgear/authgear-server/main/docs/specs/authentication-flow.md
  - Config JSON schema: https://raw.githubusercontent.com/authgear/authgear-server/main/pkg/lib/config/authentication_flow.go
  - Input schemas: https://github.com/authgear/authgear-server/tree/main/pkg/lib/authenticationflow/declarative (`input_*.go`)

## Workflow

### 0. Detect mode: new project or update

Look for a `.authgear/manifest.json` file in the current directory, or one level
down, whose `"skill"` is `"authgear-build-custom-ui"`. (The skill writes this file on its first run; see step 7.)
If several projects match, ask the user which one to update.

- **Found** → **Update mode**. Go to [Updating an existing Custom UI](#updating-an-existing-custom-ui).
- **Not found** → **New project mode**. Continue with step 1.

### 1. Collect inputs

Without the Portal MCP server, the first reply is the **USER-FACING COPY** above. It already tells the user where to copy `authgear.yaml`. Do not add a question widget for “which part of the yaml” or “where do I copy it”. Do not scan the workspace for `authgear.yaml` before or during this reply. The user pastes the file. Then run **1a → 1b → 1c → 1d** exactly as written below — the same questions as the original skill. Do not insert brand, logo, color, or layout questions into this step.

**a. The config (required).** **With the Portal MCP server**, choose the project and read its `authgear.yaml` through
it (`references/portal-mcp.md`); don't ask the user for the file. If it isn't connected, the first reply also recommends
connecting it, once (`references/portal-mcp.md` → Connecting it). If they decline, ask them to paste their **whole
`authgear.yaml`**. Do not look for one in the repo. Tell them where to find it:
- **Authgear Portal:** open the project, then **Advanced → Edit Config** (`/project/<project id>/edit-config`). The editor
  shows the full `authgear.yaml`. Copy it **without editing anything**; the page warns about direct edits, and saving there
  isn't needed.
- **Self-hosted:** they paste the `authgear.yaml` from their deployment's config source. Do not open that file yourself.

The whole file is best: it holds `authentication_flow` and every related section below in one go, and it contains **no
secrets** (those live in `authgear.secrets.yaml`, which you must never ask for). If the user prefers to share only parts,
accept the bare `authentication_flow` section (`login_flows:` …) and ask for the related sections below separately, or ask
the questions directly. Ask with AskUserQuestion (see the rule at the top); don't send the user a long list of config keys.

**Only flows defined in the config are supported.** Every flow the UI uses must be written out in `authentication_flow`:
the entry flows, plus every flow they reference (a `signup_login` branch's `signup_flow` / `login_flow`, an
`account_linking` override's `login_flow`). A flow that isn't defined is generated by the server at runtime (a generated
`default`, from `generate_config_*.go`), and its steps change whenever unrelated settings change (login methods, 2FA,
verification, bot protection, …). A static UI built against it would silently break, so **never build against a generated
flow**. A flow that is defined and happens to be named `default` is fine: it's in the config.

If an entry point the user needs has no defined flow (or a referenced flow is missing), stop and explain why. Offer to draft
the definition: derive what the server generates today from `generate_config_*.go` and their config, and show it as YAML.
With the Portal MCP server, offer to add it to `authentication_flow` yourself (after their confirmation). Otherwise they
add it (Portal: Advanced → Edit Config, or their config source), and you continue once they've shared the updated config.

**Choosing the flows.** Once you have the config, list the flows it defines per type (`login_flows`, `signup_flows`,
`signup_login_flows`, `account_recovery_flows`, `reauth_flows`). Then ask the user which flow each entry point uses (login,
signup or signup-login, forgot password, reauth if needed). Use AskUserQuestion with the flow names as options when they
fit; if a type has exactly one defined flow, use it and say so.
Also read `ui.authentication_flow.groups` and every client's `x_authentication_flow_allowlist` (with the project sign-in
page, every client uses the Custom UI): only offer flows that every client with an allowlist allows, without mentioning
the allowlist (it has no Portal UI). If no flow suits all of them, tell the user which client can't use which flow, in
plain words, and let them choose. The Custom UI picks the flow by name when it creates it, so this choice is
the user's.

Some runtime behaviour is set **outside** `authentication_flow`. Read these from the config (or ask, if the user only
shared part of it):
- `authenticator.oob_otp.email.email_otp_mode`: `login_link` makes email login OTP a magic **link** instead of a code.
- `authentication.secondary_authentication_grace_period`: during a 2FA grace period, a login `authenticate` step can
  turn into 2FA **enrollment** (`create_authenticator` screens).
- Top-level `bot_protection` (`enabled`, `provider.type`, `provider.site_key`): bot protection only applies when this is enabled.
- `identity.oauth.providers` (each `alias`, `type` and `credentials_behavior`): the YAML only says `identification: oauth`.
  This section tells you which providers exist, including whether Apple is used (see the Apple erratum), and which provider
  consoles need the callback URL.
- `ui.custom_ui_endpoints` (`authentication`, `login_link`, `account_recovery`): project-wide Custom UI pages. Note
  any that are already set, and to what (another Custom UI may own them); see `references/authflow-api.md` errata.
- Top-level `account_linking`: whether signup can turn into "sign in to link this account" screens (the default action is `error`).
- `authenticator.password.force_change`: when false, `change_password` appears only for expired passwords, not for
  policy changes (`intent_login_flow_step_change_password.go`).

Also ask whether their app uses **reauthentication** (asking a signed-in user to confirm their identity again,
e.g. the SDK's `reauthenticate`). If it does, the Custom UI must also handle the `reauth` flow; see
[Reauthentication](#reauthentication).

**b. Framework and deployment target.** **Always ask these with AskUserQuestion, even though each has only one dedicated
reference today.** Don't decide for the user or announce "those are the only options": the user must get the chance to pick
"Other" and type what they want. Ask both in one call (AskUserQuestion needs at least two options per question, so each has
a real second choice; "Other" is added automatically):

```json
{
  "questions": [
    {
      "question": "Which framework should the Custom UI use?",
      "header": "Framework",
      "multiSelect": false,
      "options": [
        { "label": "React SPA (Recommended)", "description": "Client-side React app built with Vite and TypeScript. No server; static files call the Authentication Flow API from the browser. Not Next.js." },
        { "label": "Explain the options", "description": "Tell me what this skill supports and why, then ask again." }
      ]
    },
    {
      "question": "Where should the Custom UI be deployed?",
      "header": "Deploy",
      "multiSelect": false,
      "options": [
        { "label": "Cloudflare (Recommended)", "description": "Deploy as static assets on Cloudflare Workers with wrangler. You log in to Cloudflare yourself." },
        { "label": "Build only", "description": "Build and test locally; I'll deploy the static files myself." }
      ]
    }
  ]
}
```

Handling the answers:
- **"Explain the options"**: explain that React SPA is the recommended path with its own reference here (the Custom UI is
  static files calling the API from the browser, so no server framework is needed), and that any other framework can be
  typed under "Other". Then ask the framework question again.
- **"Other" framework** (e.g. Vue, Svelte, Next.js): use it. Search the web for its current official docs (getting started,
  routing, env variables, static/SPA build) and use `references/frameworks/react-spa.md` as the checklist of what must be
  true, mapping each requirement and gotcha to the chosen framework (e.g. the double-run guard for flow creation and the
  OAuth callback, reading the query only in entry routes, full-page navigation for `finish_redirect_uri`). Keep the
  Authentication Flow API calls in the browser, as every reference here assumes. If the framework renders on a server,
  tell the user what that changes (e.g. the host must run it, not just serve files). Show the user the mapping before scaffolding.
- **"Other" deploy target** (e.g. Vercel, Netlify): use it. Search the web for that platform's current official docs and
  meet the same requirements as `references/deploy/cloudflare.md` (SPA fallback, build-time env, the user logs in
  themselves, confirm before publishing, security headers, domain choice incl. Apple's `form_post` callback, post-deploy
  steps, recording in the manifest). Show the user how each requirement will be met on that platform before deploying.
- **"Build only"**: skip step 8's commands, and instead list what any host must provide: SPA fallback to `index.html`, the
  security headers (CSP, `Referrer-Policy`, `frame-ancestors`), and Apple's `form_post` callback if Apple is used. Take
  these from `references/deploy/cloudflare.md`; they aren't Cloudflare-specific.
- Record the choices in the manifest (`framework`, e.g. `"react-spa"` or `"vue-spa"`; `deployTarget`, e.g. `"cloudflare"`,
  `"vercel"` or `"none"`).

The same applies to "Other" in the UI stack question below: research that library's current docs and use it.

The reference for each framework is in `references/frameworks/`: React SPA → `references/frameworks/react-spa.md`.

Then ask about the UI stack in a second AskUserQuestion call (one call, two questions). **Always ask; never skip it because
defaults exist.** The defaults go first; the user can name anything else through "Other":

```json
{
  "questions": [
    {
      "question": "Which styling approach should the Custom UI use?",
      "header": "Styling",
      "multiSelect": false,
      "options": [
        { "label": "Tailwind CSS (Recommended)", "description": "Utility-first CSS, installed through its Vite plugin." },
        { "label": "CSS Modules", "description": "Plain scoped CSS files. No extra dependency; Vite supports it out of the box." }
      ]
    },
    {
      "question": "Which component library should the Custom UI use?",
      "header": "Components",
      "multiSelect": false,
      "options": [
        { "label": "Radix UI (Recommended)", "description": "Radix Primitives: unstyled, accessible components (dialog, select, checkbox, …), styled with the chosen styling approach." },
        { "label": "None", "description": "Hand-written components only. Fewest dependencies." }
      ]
    }
  ]
}
```

If the user names another library, follow its current official docs the same way, and check that it works in a
client-only Vite SPA (no SSR-only setup). Record both answers in the manifest (step 7). The framework reference says how to
set up the defaults.

**c. Deploy reference.** Cloudflare → `references/deploy/cloudflare.md`; any other target → that file as the checklist,
plus the platform's own docs (see above). To give a target first-class support (e.g. Vercel), add it as an option in the
step 1b question and a file under `references/deploy/`.

**d. Project details.** Take as much as possible from the config; ask only what it can't answer:
- **Authgear endpoint:** use `http.public_origin` from the config, without asking. Only if the user didn't share it, ask
  them for the **Endpoint** shown on their application's page in the Portal. No trailing slash.
- **Client:** find the clients in `oauth.clients` (`name`, `client_id`).
  - None: ask the user to create one in the Portal (Applications) for the app that will use this Custom UI, and to share
    the updated config or its client ID (with the Portal MCP server, read the config again instead; or create the client
    through it, see `references/portal-mcp.md`).
  - Exactly one: use it; just mention which.
  - More than one: don't ask which; the project sign-in page applies to all of them. Just list them. If a client already
    has its own Custom UI URI pointing elsewhere, mention that it will keep using that UI.

  Client IDs are not baked into the app. A test client for localhost is set up in step 6.
- **OAuth providers:** read `identity.oauth.providers`; don't ask about them.
  - Providers listed: use them (alias, type, `credentials_behavior`), and apply the Apple and demo-credential notes in
    `references/flow-config.md`.
  - None listed, and no chosen flow reaches `identification: oauth`: there's no social login; say nothing.
  - None listed, but a chosen flow reaches `oauth`: tell the user their flow has an OAuth option but no provider is set up,
    and ask whether they want social login in the UI (AskUserQuestion: "No, leave it out (Recommended)" / "Yes"). On "Yes",
    ask them to add the provider(s) in the Portal (Authentication → Social / Enterprise Login) and share the updated config
    (with the Portal MCP server, read it again instead; providers need secrets, so they can't be added through it).
    Until then, the UI doesn't render an OAuth button for a provider that doesn't exist.
- **Hosting domain:** don't ask now. Nobody knows the deployed host before deploying: test on `localhost` (step 6) and
  choose the domain in step 8. In step 2, just warn about the [Cross-site limitations](#cross-site-limitations) that
  apply to *this* config, if the UI ends up on a domain outside Authgear's site.
- **Project location:** look at the current directory first. If it is empty, or looks like a fresh repo (e.g. only
  `.git`, `README`, `LICENSE`, `.gitignore`, no `package.json` or source), recommend **"Current directory"**. Otherwise
  recommend **"New subdirectory"**. Ask with AskUserQuestion, the recommended option first, and say what you saw in the
  description.
- **Project name (required; always ask, never pick one yourself):** plain text, on its own. It becomes the project
  directory (if a subdirectory), the `package.json` name and the deploy name (e.g. the Cloudflare Worker name).

### 2. Analyze the YAML and agree on a screen plan

Read `references/flow-config.md` and do the following:

1. Parse the YAML and check it against the schema rules listed there. Report
   anything that Authgear would reject.
2. Use the **entry flows** the user chose in step 1a (the `type` + `name` the UI creates for login, for signup or a
   combined `signup_login`, for forgot-password, and for reauth if the app reauthenticates). All of them, and every flow
   they reference, must be defined in the YAML (step 1a). If any client has a flow allowlist, check that the chosen flows are in it.
3. Walk each entry flow's step tree, following `signup_login` →
   `signup_flow`/`login_flow` references and nested `steps`. List every
   **screen** the user can see and the input each screen submits. Get each screen's response and input shape
   from the upstream sources listed in `references/authflow-api.md`.
4. Run the **review checklist** in `references/flow-config.md`. It covers missing
   `check_account_status` / `change_password` gates, `select_account`
   requirements, passkey and same-site caveats, OAuth callback needs, and
   `link`-form OTP. Also check the [Cross-site limitations](#cross-site-limitations) that apply to this config (the domain is chosen in step 8).
5. Ask the short choices **before** the screen plan, with AskUserQuestion, in their own reply. Do not write them as "(a) or (b)" or as a blank to fill in. Include only the questions that apply:
   - **Apple**, when a reachable provider has `type: apple`: the widget options are "Add a route that receives Apple's POST" (turns Apple's POST into a redirect to `/oauth-callback`) and "Leave Apple out of this Custom UI". Recommend the route when they want Apple on this UI. They can type another approach.
   - **Default phone country code**, when a reachable screen asks for a phone number: offer up to four likely codes, e.g. `+1` (US / Canada), `+44` (UK), `+852` (Hong Kong), `+886` (Taiwan), picked from the project's `localization` and the user's language. Mark one Recommended only when the region is clear. They can type another code with Other.
6. Present the screen plan to the user: the routes, the screens in each flow, and the
   warnings. Use a compact table or tree. The Apple decision and the chosen country code are already settled, so write them into the rows (for example "no Apple", "default +852"). Include every security-gate warning; don't silently "fix" their YAML. Get confirmation with AskUserQuestion before the visual add-on or writing application code.

### 3. Pick a layout

Only after steps 1–2. Read `references/design-guidance.md`. Show `assets/layouts/layout-picker.html` in the chat with `BRAND` filled. The first view is the three layouts and nothing is selected. Do not open the adjustment step yourself. Wait until the user clicks one, then they adjust roundness, density, type, and light or dark there. If there is no picture, extend the logo; do not draw unrelated circles. Wait for the JSON they paste back. Do not open a browser, generate PNGs, or ask these visual choices with a question widget. Get that result before scaffolding.

### 4. Scaffold the project

Follow the framework reference, e.g. `references/frameworks/react-spa.md` (for another framework, the mapping agreed in step 1b). It tells
you which official docs to read first and what the scaffold must include. Use
the package manager the user prefers; default to npm.

### 5. Implement the flows

Read `references/ui-implementation.md` (the rules every Custom UI must follow) and
`references/authflow-api.md`. For each screen in the plan, fetch the upstream spec section
and input schema file that `authflow-api.md` points to, and apply its errata. Then build:

1. **API client.** `create`, `input`, `batch input`, `get state`, and a typed error class.
   Every call uses `credentials: "include"`. Every create sends the authorization query as `url_query` in the request body
   (for `account_recovery`, with `x_ref` removed; see `ui-implementation.md` §3).
2. **Flow runner.** Keeps the current `state_token` and the result in navigation
   state, so the browser Back button works. Submits input. Navigates to
   `finish_redirect_uri`. Account recovery has none (created without `x_ref`), so it shows a success screen (`ui-implementation.md` §3).
3. **One component per screen in the plan.** Each component dispatches on
   `action.type` plus `data.type` / `identification` / `authentication`. Include
   a fallback "unsupported step" screen that logs the full action, so a YAML
   change that you haven't built yet fails visibly instead of hanging.
4. **Entry routes** for each entry flow (e.g. `/login`, `/signup`, `/forgot-password`),
   **plus** `/oauth-callback` if OAuth is reachable, **plus** the pages that links open, if the user wants them (step 2):
   `/reset-password?code=…` if account recovery can send a link, and `/login-link?code=…` (the login link approval page) if
   `email_otp_mode` is `login_link`. They're set as the project's `account_recovery` / `login_link` pages in step 8; no
   template change is needed (`ui-implementation.md` §6). **Plus** a **dev-only
   `/__preview` screen gallery** guarded strictly by `import.meta.env.DEV` (or the framework's dev-only equivalent with
   lazy `import()`, so production builds strip both the gallery and `src/authflow/__fixtures__/`). `/__preview` renders
   every reachable screen and error fixture inside the real `AuthShell` and `theme.css` with step, light/dark, and locale
   switchers. Keep the authorization query intact when moving between entry routes.
5. **Error mapping.** Follow `references/error-handling.md`.
6. **Translations.** No hard-coded user-facing text: generate JSON translation files for every language in
   `localization.supported_languages`, and pick the language from `ui_locales` (`ui-implementation.md` §14).
7. **Look and accessibility.** Use the layout and roundness from step 3 (`references/design-guidance.md`) and
   follow the visual design baseline (`ui-implementation.md` §15): `src/theme.css` tokens in
   light and dark mode, the chosen layout (`center` / `left` / `right`), and proper button/input/alert states. Use labelled plain `<form>`/`<input>`/`<button>`
   controls, the correct `autocomplete` attribute on each field (`username`, `current-password`, `new-password`,
   `one-time-code`, `webauthn`), visible focus states, and zero layout jump on inline errors. Make the layout work on
   mobile.
8. **Unit tests for the integration code.** Write them alongside each piece (and commit them with it), so a later update
   that breaks the integration fails a test instead of failing for real users. They run offline: mock `fetch` and the
   websocket, never call Authgear. Cover what talks to Authgear, not visual details:
   - **API client:** the exact request bodies. Create sends `type`, `name` and `url_query` in the body; `account_recovery`
     strips `x_ref` from `url_query`; inputs carry `state_token`; the recovery-code input works without one; error
     responses become the typed error with `reason` / `info`.
   - **Each screen's input:** the exact JSON it submits, especially the errata in `references/authflow-api.md` (`index`,
     `channel` only with several channels, `target` only when the option has none, `{ resend: true }`, `{ query }` for
     OAuth, `request_device_token` on the completing input, …).
   - **Flow runner dispatch:** given a response fixture for every screen in the plan, the right screen renders;
     `finished` navigates to `finish_redirect_uri`; recovery's `finished` shows the success screen; an unknown step shows
     the fallback screen.
   - **OAuth state:** adds a `state` only when absent, keeps Authgear's, changes no other parameter; the callback rejects a
     missing or wrong `state` and sends the query unchanged.
   - **Link pages:** `/reset-password` sends the code without a `state_token`; `/login-link` calls inspect on load and
     approve **only** after the button click (a test that fails if approve runs on load).
   - **Entry and storage rules:** `urlQuery` capture and override (`ui-implementation.md` §2), Back/reload resume, the
     "start from your app" case.
   - **Errors and i18n:** each mapped `reason` (and `info.cause.kind`) gives the right translation key; locale resolution
     from `ui_locales`; every translation file has the same keys.

   Build the fixtures from the upstream spec and the source's `json` tags (and, after the browser test, from real
   responses with tokens and personal data removed). Keep them in one place, e.g. `src/authflow/__fixtures__/`.

### 6. Verify locally

1. Type-check, run the unit tests, and build. Fix every error and failing test. Also verify that the production build output does not bundle the dev-only `/__preview` gallery.
2. Start the dev server. First share the **dev-only screen gallery URL** (e.g. `http://localhost:5173/__preview`) so the user can immediately inspect every reachable step, error state, mobile/desktop width, and light/dark theme in the real components — and apply any quick visual tweaks — before touching Portal settings.
   Then ask the user to set up a **test client** in the Authgear Portal: a
   **Single Page Application** or **Native App** client, with its **Custom UI URI** (Applications → the client → Custom UI) set to the
   local entry URL (e.g. `http://localhost:5173/login`) and a redirect URI registered (any URL they control, since the code
   doesn't need to be exchanged). Ask them for its client ID. With the Portal MCP server, offer to create this test client
   yourself instead (`references/portal-mcp.md`); never point an existing production client at localhost. **If they can't find the Custom UI URI setting**, or saving
   it fails with "custom ui is disallowed", Custom UI isn't enabled for their project (it's a plan feature,
   `oauth.client.custom_ui_enabled` in `pkg/lib/config/feature_oauth.go`): ask them to contact Authgear support to enable it. (The built-in `tester` client can't be used:
   it has no Custom UI URI of its own, and its redirect URI is Authgear's own page.) Then open a test authorize URL with that client ID:
   `{endpoint}/oauth2/authorize?client_id={client_id}&redirect_uri={a registered redirect URI}&response_type=code&scope=openid+offline_access&code_challenge={challenge}&code_challenge_method=S256`.
   Generate the PKCE pair yourself: a random `code_verifier` (43–128 chars), and `code_challenge` =
   base64url(SHA-256(verifier)) without padding. Keep the verifier if you want to exchange the code afterwards.
   Public clients (SPA / native) are rejected without `code_challenge`.
   Opening `/login` directly, without the authorization query, cannot finish a flow.
3. **Browser test (if a browser tool is available, and with the user's consent).** Check which tools you have, e.g.
   Chrome DevTools MCP (`navigate_page`, `take_snapshot`, `fill`, `click`, `list_console_messages`,
   `list_network_requests`, `take_screenshot`) or the `agent-browser` skill. If there's one, ask first (AskUserQuestion):
   "Run browser tests (Recommended)" / "Skip, I'll test manually". In the question, say what it involves: the agent drives
   a browser against their Authgear project, and testing signup **creates real users** in it. Prefer an isolated browser
   profile if the tool supports one.

   With consent, drive the real flows from the test authorize URL above:
   - **Each entry flow**, as far as you can go: the first screen renders the options from the config; moving between
     entry routes keeps the authorization query; Back and reload resume the flow instead of restarting it.
   - **Errors:** e.g. a wrong password or an invalid code shows the mapped message, not raw server text.
   - **Finish:** the browser ends at the test client's redirect URI with a `code` (and the `state` you sent).
   - **Link pages**, if built: open `/reset-password?code=invalid` and `/login-link?code=invalid` and check that each
     shows the "invalid or expired link" message (this works from localhost, since the test client's Custom UI URI allows
     its origin). Real links only reach these pages once the project's pages are set (step 8), because the keys are
     project-wide. Don't set them to `localhost` unless the user confirms the project has no real users, and restore them afterwards.
   - **Every step:** no console errors, no CORS failures, and no unexpected 4xx/5xx in the network log (read the error
     `reason` when there is one).
   - Screenshots of the main screens at mobile and desktop width, in light and dark mode, and in a second language if
     there is one. Review them against the design baseline (`ui-implementation.md` §15) and fix what looks off.

   Credentials and secrets: ask the user for a **test** account (or a test email/phone for signup); never use their real
   account. Don't write credentials, OTP codes or the PKCE verifier into files or commits. When a step needs something only
   the user has (an OTP from their inbox or phone, an OAuth provider login, a passkey prompt, a CAPTCHA), pause and ask
   them to give you the code or complete that step in the browser, then continue.

   Fix what the test finds and commit the fixes (see "Commit step by step"). Without a browser tool, or if the user
   declines, give them a short manual checklist covering the same points.

### 7. Record what was built (required)

Write a `.authgear/` folder at the project root. A later update run
depends on it. It is a hidden folder, so make sure no ignore rule excludes it
(`.gitignore`, deploy ignore files), and commit it (see "Commit step by step"):

- `.authgear/authflow.yaml`: the exact YAML that this build implements, verbatim.
- `.authgear/manifest.json`:
  ```json
  {
    "skill": "authgear-build-custom-ui",
    "projectName": "<the name the user gave in step 1d>",
    "framework": "react-spa",
    "ui": { "styling": "tailwindcss", "components": "radix-ui", "i18n": "i18next", "languages": ["en"] },
    "design": {
      "layout": "left",
      "roundness": "medium",
      "density": "standard",
      "font": "System",
      "colorScheme": "light"
    },
    "deployTarget": "cloudflare",
    "authgearEndpoint": "https://myproject.authgear.cloud",
    "authgearProjectId": "<project ID, if read through the Portal MCP server>",
    "entryFlows": {
      "login": { "type": "login", "name": "default", "route": "/login" },
      "signup": { "type": "signup_login", "name": "default", "route": "/signup" },
      "forgotPassword": { "type": "account_recovery", "name": "default", "route": "/forgot-password" }
    },
    "linkPages": { "accountRecovery": "/reset-password", "loginLink": "/login-link" },
    "deploy": { "name": "<worker/project name>", "url": "<deployed URL, after step 8>" },
    "builtAt": "<ISO date>"
  }
  ```
- `.authgear/flow-map.md`: for each flow, the step tree from the YAML
  (each step's JSON pointer, e.g. `/login_flows/0/steps/0/one_of/1/steps/0`), the
  screen it produces, the source file(s) that implement it, and the test file(s) that cover it. Also list the
  accepted warnings from step 2 and the reason each was accepted.

### 8. Deploy

If the user chose **Build only** (step 1b), don't deploy. Give the host requirements listed there, and tell them to set
the project's Custom UI pages (below) once they've deployed.

Otherwise, follow the deploy reference (`references/deploy/cloudflare.md`, or for another platform the mapping agreed in
step 1b). Before running any
command that publishes, confirm with the user: it creates public infrastructure on their account.
After deploying:
- Give the deployed URL.
- Set the project's **Custom UI pages** to the deployed URLs: `authentication` → the entry route (e.g.
  `https://<host>/login`), plus `account_recovery` → `https://<host>/reset-password` and `login_link` →
  `https://<host>/login-link` if those pages were built. Ask first, and say what it means: sign-in for **every** client
  (including the Portal's `tester` and dynamically registered clients), and reset / login links for every client
  (including Admin-API resets), go to the Custom UI. Clients with their own Custom UI URI keep it, so if a production
  client still has one (e.g. from an earlier setup), offer to clear it. If a key is already set to another URL, show it
  and ask before replacing it. There's no Portal UI for these, so with the Portal MCP server, set them yourself after
  confirmation (`references/portal-mcp.md`); otherwise give the exact YAML for Advanced → Edit Config, e.g.
  ```yaml
  ui:
    custom_ui_endpoints:
      authentication: https://<host>/login
      account_recovery: https://<host>/reset-password
      login_link: https://<host>/login-link
  ```
  merged into the existing `ui:` section (keep its other keys). Saving fails with "custom ui is disallowed" if Custom UI
  isn't on their plan. The project page doesn't make its origin a valid redirect URI; that's fine, since the Custom UI
  doesn't need one. The test client from step 6 keeps its own localhost Custom UI URI; offer to delete that client when
  the user no longer needs it.
- Repeat the step 6 test against the deployed URL (browser test with the same consent, if the user agreed), with one of
  the user's real clients, including a real reset link and login link if those pages were built.

### 9. Hand-off checklist

Finish with a short checklist of the Portal / provider settings that this build
depends on. Include only the items that apply, and mark the ones already done through the Portal MCP server:
- **Custom UI enabled on the plan** (`custom_ui_enabled`): if saving fails with "custom ui is disallowed", or the Custom
  UI section is missing on the Applications pages, contact Authgear support.
- **The project's Custom UI pages** (step 8): sign-in, and the link pages if built, point at the deployed URLs. Authgear
  sends sign-ins and links there, and allows their origins for CORS.
- **Authorized redirect URIs** for the user's app. The Custom UI doesn't need one for itself.
- **OAuth providers.** Add `{custom-ui-origin}/oauth-callback` to each provider's own
  console as an authorized redirect URI. This is not Authgear's `/sso/oauth2/callback/...` URL.
- **Bot protection site key**, if the YAML enables `bot_protection`. Add the Custom UI's hostnames (and `localhost`) to
  the key's allowed hostnames at Cloudflare Turnstile / Google reCAPTCHA.
- **Hosting domain.** See [Cross-site limitations](#cross-site-limitations).
- **Mobile apps**, if passkeys are used inside a native app's WebView. Portal: Applications → the native app client →
  Passkeys & passwords in mobile apps → Add iOS app / Add Android app (needs a custom domain). This is in addition to the
  domain rule (`authflow-api.md` → passkey erratum).

## Cross-site limitations

If the Custom UI is **cross-site** with Authgear (a different registrable domain, e.g. `*.workers.dev` vs
`*.authgear.cloud`), sign-in still works, but these features don't:

| Feature | Why |
|---------|-----|
| `select_account` ("Continue as …") | The Authgear session cookie isn't sent cross-site, so the option never appears |
| Passkeys (`passkey`, `primary_passkey`, `prompt_create_passkey`) | The browser rejects Authgear's `rpId` from another site (see the passkey erratum; this is even stricter than same-site) |
| SSO across apps (Authgear session) | The session cookie set at the end of the flow may be dropped as a third-party cookie |
| "Remember this device" (`device_token`) | Same reason: the device-token cookie may be dropped |

In step 2, if the YAML uses any of these, warn the user that they only work when the UI is hosted on a domain within
Authgear's site (a custom domain), not on a platform default such as `*.workers.dev`. The domain itself is chosen in step 8:
offer a same-site custom domain there, or ask them to accept the limitation (record it in `flow-map.md`).

## Reauthentication

When the user's app asks a signed-in user to confirm their identity again (e.g. the SDK's `reauthenticate`), Authgear
redirects to the same Custom UI sign-in page. It forwards `id_token_hint` (but not `prompt`).

- Detect `id_token_hint` in the authorization query, and create a **`reauth`** flow (one defined in `reauth_flows`; a
  generated one isn't supported, see step 1a) instead of `login`, still sending `url_query` in the body. Confirm with the user that their app only sends
  `id_token_hint` for reauthentication.
- The flow must start with an `identify` step using `identification: id_token`, as the generated one does
  (`generate_config_reauth_flow.go`; use it as the model when drafting a definition). That step completes by itself from the session's `id_token_hint`, so the user
  normally sees only the `authenticate` screens (password, OTP, TOTP, passkey…). Don't show an identifier field.
  A custom reauth flow without that step has no user to authenticate; flag it as an error.
- `reauth_flows` allow only `identify` (`id_token`) and `authenticate` steps (no `recovery_code` / `device_token`).
  Run the review checklist's **Errors** and **Notes** on them, but **not** its Security items:
  `check_account_status`, `change_password` and `terminate_other_sessions` aren't allowed in a reauth flow, so suggesting
  them would produce YAML that Authgear rejects.
- Record it as an entry flow in `manifest.json` (e.g. `"reauth": { "type": "reauth", "name": "default", "route": "/login" }`).
- Sources: `docs/specs/authentication-flow.md` (type: reauth),
  `pkg/lib/authenticationflow/declarative/intent_reauth_flow_step_identify.go`, and `generate_config_reauth_flow.go`.

## Updating an existing Custom UI

When the user provides a new YAML (or asks to "update the custom UI"):

1. Read `.authgear/manifest.json`, `authflow.yaml` and `flow-map.md`. With the Portal MCP server, read the current config
   through it (the project in `authgearProjectId`, or choose one as in `references/portal-mcp.md`) instead of asking for
   the new YAML.
   Then read the project's current source, because the user may have edited it.
   Don't ask the framework or UI-stack questions again, and **don't re-run the visual design picker** unless the user
   explicitly asks to restyle or redesign the UI. Build new screens with the styling, component library, `AuthShell`
   layout, and `src/theme.css` tokens already in `manifest.ui` / `manifest.design` (older manifests without `ui` or
   `design`: infer them from `package.json`, `src/theme.css`, and the existing components). Also keep the dev-only
   `/__preview` fixtures updated with any added or changed screens.
2. Diff the new YAML against `.authgear/authflow.yaml` **semantically**.
   Compare by flow `type`+`name` and step position or `name`, not by text lines. Classify each change:
   - **Added screens**: a new step type, identification, authentication, or nested branch.
   - **Removed screens**: delete the component and its route/dispatch case, unless it is still reachable from another flow.
   - **Changed parameters**: e.g. `target_step`, `optional`, `bot_protection`,
     `allowed_channels`, form fields, or flow renames. Usually these only change config or dispatch.
   - **Link changes**: e.g. `email_otp_mode` switching to `login_link`, or recovery gaining a link channel. Ask whether
     to add the matching link page (step 2), and set or clear the project's page in step 8. Removing a page means clearing
     its key first, or links break.
   - **Entry-flow changes**: a new or renamed flow, or a change of `signup` ↔ `signup_login`. If the new YAML no longer defines a flow the UI uses (removed, or left to be generated), stop and handle it as in step 1a.
3. Re-run the review checklist (step 2) on the new YAML. Show the user the change
   plan: files to add, change, and delete, plus new warnings. Get confirmation with AskUserQuestion.
4. Apply the changes. Keep the user's custom edits (styling, copy) unless they conflict. Add every new string to **all** translation files, using the i18n approach in `manifest.ui`.
   Run the existing unit tests **before** changing anything (a failing baseline means the project was already broken;
   tell the user). Add or update tests for every added or changed screen, and delete tests only for removed screens.
   Never weaken or delete a test just to make it pass: a failure means the change broke the integration, unless the
   behaviour change is intended, in which case say so in the commit message.
5. Verify (step 6). Then overwrite `authflow.yaml`, update `manifest.json`
   (`builtAt`, `entryFlows`) and `flow-map.md`.
6. Ask whether to redeploy. If yes, follow step 8. If production clients still use their own Custom UI URI (an earlier
   build), offer to switch to the project's Custom UI pages as in step 8.

When the framework or deploy target changes, treat it as a new project. Reuse the
screen plan and the copy, not the code.

## References

| File | Read when |
|------|-----------|
| `references/flow-config.md` | Step 2 and every update. Links to the config schema and specs, the analysis procedure, and the review checklist. |
| `SKILL.md` | This file. Every new project starts with the USER-FACING COPY, then steps 0–9. |
| `references/first-reply-canonical.md` | Self-check and forbidden summary patterns |
| `references/design-guidance.md` | Step 3. Interactive HTML: pick Center / Left / Right, then adjust that layout. |
| `assets/layouts/layout-picker.html` | Step 3. Fill `BRAND` and show it in the chat, starting on the three layouts. |
| `references/authflow-api.md` | Step 5. Source map (which upstream file answers which question) and verified errata. |
| `references/ui-implementation.md` | Step 5. Rules for browser-side Custom UIs: url_query, CORS, state tokens, OAuth round trip, finish, OTP cooldown, passkeys, bot protection, visual baseline. |
| `references/error-handling.md` | Step 5. Links to the error sources, mapping rules, and gotchas (InvariantViolated causes, lockout vs rate limit). |
| `references/portal-mcp.md` | Whenever the Authgear Portal MCP server is connected: reading the config (step 1a, updates) and making config changes. |
| `references/frameworks/react-spa.md` | Step 4 when the framework is React (SPA). Links to the official docs, scaffold requirements, and dev-only `/__preview` gallery. |
| `references/deploy/cloudflare.md` | Step 8 when the target is Cloudflare. Links to the official docs and the deploy requirements. |

To add a framework or deploy target later, add a file under `references/frameworks/`
or `references/deploy/` with the same structure, and add the option to the
AskUserQuestion in step 1.
