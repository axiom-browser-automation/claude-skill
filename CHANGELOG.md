# Changelog

## Unreleased

## 0.18.0 — Axiom 5.5.0

### A region for a site that answers by visitor country

An automation's cloud runs can leave from one of the account's regions. With the
desktop app's MCP server the region is named in `settings` on a save, only on the
user's word and never as the agent's own choice; runs on the user's own computer
ignore it. The server's session manual has the rule. In code, `@axiom_ai/api` 1.5.0
takes `region` on `browserOpen`, and its `browserOpenDetailed` answers the region the
session was given and the account's regions. `axiom-api-surface.md` and the method
allowlist carry both, and the coded validator asks for a `browserClose()` in a
`finally` after either open.

### A failing automation is repaired in MCP mode

With the MCP server present, a complaint about an existing automation is handled by
the server's instructions for debugging one: read the failed run, find the step at
fault on the live page, patch it and confirm with a run. Standalone mode hands the
user to the chat in the Axiom dashboard.

### A later save updates by id

`SKILL.md` keeps the id the first save returns and saves by it: on the server, a
save by name alone creates a second automation beside the first.

### Run reports state an outcome

`get_run_report` gives each run's `outcome`: `success`, `failed`, `in_progress` or
`stopped`. A failed run is a report to read, with its errors and debugging advice,
and the call fails only when no report could be read. An `in_progress` report is a
run that has not finished.

### Consent banners are flagged on the page

A page read or a navigation says when a consent manager's banner is open. A banner
whose buttons sit in an iframe is left open when the content behind it reads, so the
automation keeps iframes off; the browser-automation rules carry the exception, and
say that a run with iframes on is checked by the data it returns.

### A slow bot check gets time, and a refusal is named

A bot check still showing after the browser reopens is read again after 30 seconds,
twice at most, before the automation is reported unverified. On a cloud browser, a
page that is the site turning the browser away is named a refusal or a forbidden
page, and the rules say what the user is told for each.

### Passwords

The compiler removes a step that types literal text into a password field, and a Code
step that sets one. A password another step generates at run time, for a sign-up
form, is typed as that step's data token.

### Values only the user has

In the action vocabulary, the value shape of a param only the user can fill says how
the value is obtained: asked for when the step is built or left for the user to set
in the builder, or a path on the user's machine, which exists only where the
automation runs in the desktop app.

### Step notes

"Receive data from another app" keeps sample rows in its Test data so the steps after
it can be verified, and `data` on a run replaces them for that run. The tab steps
explain tab numbers: 0 is the last opened tab. A custom-data row is one column.

### A new account starts with its own time zone

Account setup sends the machine's time zone when it creates an account, so a new
account in Europe or the Americas starts with that default region.

## 0.17.0 — Axiom 5.4.0

### Rules from run triage: diagnose before repairing, hand off by what is true

The agent's briefs carry a batch of rules read from live conversations, each
named by its triage id.

- Repairs. `diagnose_error` on the error line comes before any change, a wait
  or a setting included, and a failure that recurs across runs is read from the
  run reports and the page together (FIX-0015, FIX-0008). "Fixed" means the
  verify run got past the repaired step; "not_fixed" is answered only after
  reading the saved automation and probing the live page (FIX-0051). A login
  skipped during a repair leaves every other step alone and ends not_fixed
  (FIX-0017). A follow-up "run" on a step the agent never saw on the page
  researches that step first (FIX-0039). A repair or follow-up patches
  the user's automation in place; a full-IR save is for automations the agent
  created (FIX-0044).
- Handoff. The final message says whether the automation is saved and verified,
  saved but unverified and why, or saved incomplete, and names every step the
  user still has to finish; the save tool's advice to run names the same cases
  that skip verification (FIX-0010). An option no step param carries is built
  through the nearest supported one and the handoff says so (FIX-0027). A scope
  question is asked, never narrated as an assumption (FIX-0060). The scrape
  confirmation stays about the data; a bot check met in research is reported
  separately (FIX-0012).
- Before building. A local file or folder destination raises the cloud-versus-
  desktop choice as one question (FIX-0046). A follow-up that is only a URL is
  researched and confirmed before the start page changes (FIX-0053). The login
  question offers a terminal Stop; skipping is the card's own Skip button.
  "Access Denied" in a title over an empty body is not a bot check on its own
  (FIX-0029). A multi-screen login is researched one screen at a time
  (FIX-0059). A new automation that scrapes is created only with the id of
  the `confirm` question the user answered "Yes, build it" to:
  `save_automation` and `run_automation` refuse it without one.
- A step whose target the agent could not see is saved without a selector
  and named for capture, never handed over as a finished step. A form's answers
  are never invented. A run that enables a submit, send or publish step is
  confirmed first, and real submissions are counted against the user's total.
  A step that cannot work until the user acts stays enabled, its failure
  reported as the expected one.

### A bot check is met with the bypass, then verified with a run

At a bot check the research browser reopens once with `bypass_bot_detection`,
reads the real page and builds from it; the save carries the bypass onto the
automation and the verification run proves it, on a cloud pod as on the
desktop host. Only a check that survives the reopen is reported unverified.
Elements inside frames are met the same way, with `iframes`. A login wall
under the user's shared browser session is reloaded once before the login
question is asked.

### Log the research session in with a saved credential

At a login wall answered with "Log in with saved credentials", the agent logs
its own research session in with the credential's id through the step tool's
`loginWithCredentials` before it builds, so the pages behind the login are
configured from what they show. The secret stays on the pod.

### The tool manuals come from the server

The Axiom MCP server carries its own manuals and serves them as
`axiom://knowledge/<name>` resources, named in its instructions with the order
to read them in, so an MCP-mode session reads the manuals of the server it is
connected to. The skill's `references/tools/` directory is gone;
`browser-automation-rules.md` stays for standalone mode as a copy of the
server's `browser-automation-rules` resource. A desktop app from before 5.4
serves no manuals: when the server lists none, the skill reads
`references/legacy-tools/`, the manuals as they shipped with that app.

### Step notes travel with the vocabulary

Each widget in the action vocabulary carries the authoring note the MCP's
`list_actions` gives for it, and each param its value shape, so the standalone
skill and an MCP-mode agent read the same account of a step. The login-wall
rule names the step and leaves what it types, what follows it and the two-step
shape to that entry; the sheets manual's step table and the per-param
descriptions in the forms manual go the same way, and the manuals keep the
recipes. The consent-overlay rule leaves the optional click's wait to the
click step's entry.

### Optional click waits a set time

An optional click passes over a missing element after 10 seconds. `optionalClick`
and the no-code step's `"Optional click"` take a number of milliseconds to set that
wait; `true` keeps the default.

## 0.16.0 — Axiom 5.3.0

### Cap the native control-flow example's extract step

The first Native control flow example in the compile-save manual sets `maxResults` on
its extract step, as the manual's own rule requires and the compiler warns on.

### Validate empty destinations before membership checks

Native membership guidance validates a populated destination or its explicit
empty marker before reading IDs. Missing, ambiguous or failed reads block
writes instead of being treated as empty data.

### Track first-seen IDs with native state

First-seen and duplicate routing across pages uses a persistent native data
set, a native If over a fresh snapshot, and native append steps only in the
unseen branch. The example handles blank IDs and IDs equal to its marker
without reserving an ID value. First-seen tracking is no longer presented as
a reason to add a Code helper.

### Use native destination membership checks

Generation guidance reads destination ID cells and checks membership in a
native If against the current scoped row ID. It distinguishes those checks
from row routing and avoids standalone Code steps used only to produce a
supported yes/no condition. Minimal helpers remain available for explicitly
identified unsupported operations.

### Keep workflow decisions in native steps

Generation guidance uses native loops and If/Else for routing, retries and
conditional writes, with explicit current-row data and bounded retries.
Examples distinguish word checks from small numeric predicates inside a
native If. Code remains available for a specifically identified unsupported
transformation or site operation, with orchestration kept in native steps.

### Bound verification deadlines

Verification guidance chooses a bounded run timeout for complex loops within
the remaining job budget. A timeout stops the task: inspect its report and
hand back the saved automation as stopped and unverified without repeating
writes.

### Verify conditional output and preserve loop identity

Nested-loop guidance keeps named item references bound to their own loop,
including loops over the same dataset. Verification distinguishes execution
status from checked destination rows, identifies deliberately skipped writes,
and preserves explicit user constraints. Deduplication guidance reads actual
ID cells, keeps independent destination keys and confirms writes before adding
them to seen state.

Versioning moves to the platform release. A change is described here, under this
heading, and never touches a version field; the release numbers this section, tags the
commit and publishes the plugin, after everything the skill describes is live. What is
published is the plugin and its documents alone, not the repository's tests and tooling.
`npm run verify` refuses a hand-numbered entry and a version field that disagrees with
the others.

### Session settings on open_browser / browserOpen

A session can be opened with iframe support, bot-detection bypass, a
timezone and resource blocking. The tool server's sessions manual says when
to reach for each (and that a setting change means a new session);
axiom-api-surface.md lists the `browserOpen(options)` names, `proxy` included.

The sessions manual also covers `open_browser`'s `as_automation` — a session
with an automation's settings, proxy and stored cookies, none of whose
secrets reach the agent — and where an automation's own settings are set;
its compile-save manual says `data` may not carry a proxy.

### A bot check on a cloud pod skips the verification run

*Bot checks* in the rulebook and `tools/navigation.md` tell the two runtimes apart. On the
desktop host the bypass setting may pass the check and the verification run proves the
steps. On a cloud pod the run uses the browser the check refused, so the agent saves with
the setting on and reports the automation unverified, with no run and no further probe of
the blocked page.
### An extract step always carries its row cap

`compile-save.md` said `maxResults` defaulted to 100 and was set only when the user named
a count. The compiler caps a capless extract at 20 rows, the default of the other scraper
widgets, because the current-page scraper's own default of 1 keeps one row; a 30-row page
reached the sheet as 20 with a Success report. The manual states the real cap and the rule:
every extract carries `maxResults`, the user's count or at least the count the probe
verified, and the save tool refuses to run an extract without one.

### Selector rules from the single selector tool

A new tool manual, `tools/selectors.md`, carries the judgement the extension's selector
tool generates selectors by: never a machine-generated name, what to prefer and in what
order, when position is the meaning, how links, form fields, controls, `:has()`, partly
generated names, repeated items, text and iframes are each selected. It is a manual,
not a rulebook section, because the manuals are what the agent's prompt embeds; the
rulebook's *Writing selectors* points at it. The agent and the desktop skill author
selectors by the same rules.

### The API's plan rule, as the docs state it

The FAQ and developer-hub answers said the API needs a Pro plan. The Step API, which
drives a cloud browser from the user's own code, is on every plan, bounded by its runtime;
triggering automations through the API, webhooks, Zapier or Make needs Pro or higher, and
Laravel's refusal now says exactly that.

### Diagnose a failed run before repairing it

`compile-save.md` names two tools the verify protocol leans on: `diagnose_error` (the
troubleshooting catalogue's reading of an error line, with the doc passages that apply) and
`search_docs`. After a failed verify run the agent diagnoses before it edits, and after two
failed repair rounds on one step it asks the user instead of trying a third time.

### Fix invalid IR before saving

The compile/save manual explains that unknown actions and malformed control flow
fail compilation, with no partial automation saved. Raw try/catch blocks require
all three markers.

## 0.15.3 — a consent-banner click is optional

Generated automations dismissed cookie banners with a required click, which fails the
run whenever the banner is absent (stored consent, geography, A/B variants). The
consent-overlay rule now has a third obligation — `"Optional click": true` on the
no-code step, the third argument of `click()` in code — the build example shows it,
and `validate-no-code` rejects a consent-looking click without it (`optional_click`).

## 0.15.2 — the public mirror is in sync again

The GitHub mirror had stopped at 0.8.4 and carried the `?*&` column-reference
guide for literal params that the source line never received; that history
is merged and the guide is back in SKILL.md (with the form added to the token
grammar in `automation-template-schema.md`). Internal material is off the
public tree: the tester runbook lives with the maintainers' tooling, and the
agent notes, the browser-automation rules, three tool manuals and a test no
longer name internal repositories, tickets or developer hosts.

## 0.15.1 — desktop-app setup resolves from the release manifest

`setup-desktop-mcp.js` read an Apache directory listing at `/axiom_desktop/` and
expected `AxiomDesktop_<ver>_amd64.deb`; the desktop release publishes to
`/desktop_app/` under `axiom-desktop-<os>-<ver>.*` names with a `latest.json`
manifest, and promotes only the AppImage for Linux, so `resolve` found nothing.
`resolve`/`download` now read `latest.json` (or a staging folder's
`manifest.json`), `download` checks the manifest's sha256, and `extract` unpacks
the AppImage with `--appimage-extract` (a staged `.deb` still works via `--deb`).

## 0.15.0 — sandbox runtime discipline

Platform heartbeat probe (public GET /api/platform/heartbeat on Laravel,
/api/v2/heartbeat on the pod) and two sandbox lessons from run triage: the
terminal tool rejects heredocs; no axiom skill is seeded in the sandbox
registry, so never invoke_skill for axiom tooling.

## 0.14.3 — run_automation is a local run on the desktop host

SKILL.md's MCP-mode table and the confirm-before-running gate now say where
each run tool executes: `run_automation` on the user's machine through the
desktop app, `trigger_bot` in the cloud; both count against the account's
runtime allowance.

## 0.14.2 — browser sessions are local on the desktop host

The MCP browser tools open a real browser on the user's machine; only the
`@axiom_ai/api` step API (standalone mode) opens a cloud pod. SKILL.md's
MCP-mode table now says so, and browser-automation-rules.md describes the
runtime browser host-neutrally (cloud pod, or the desktop app's local
browser) instead of "cloud browser".

## 0.14.1 — no-fallback rule + key verify (tester feedback)

Field testing caught Claude rerouting around MCP failures: a blocked
run_automation sometimes became a trigger_bot cloud run (paid runtime without
deliberate consent), and a 401 became a raw curl against an invented endpoint.
Step 0.5 now carries an explicit no-fallback rule — app-not-running → reopen
and retry the same tool; 401 → verify + re-register; trigger_bot only on an
explicit cloud-run request; raw HTTP never in MCP mode — mirrored in Step 5
and the failure-modes table. New `setup-desktop-mcp.js verify` compares key
fingerprints (first 4 chars + length, never the key) across settings.json,
the shell env, and the MCP client config: the split-key/rotation hazard the
tester's 401s traced back to (a key minted or re-pasted after registration
leaves the MCP holding a dead copy). MCP mode also no longer writes a
Downloads JSON alongside save_automation unless the user asked for a file.

## 0.14.0 — desktop-app MCP integration

The skill now uses the desktop app's MCP server when it is there and keeps
working exactly as before when it isn't. SKILL.md Step 0.5 detects the
mcp__axiom__* tools in-session — "MCP mode": probe selectors live via
open_browser / step / get_page_html before authoring, validate IR with
compile_ir, save via save_automation, verify via run_automation, all behind
the existing confirm-before-paid-actions gate; no tools means standalone
mode, unchanged. On the desktop host the browser tools and run_automation
execute through the app's own local server, so Step 0.5 teaches the
app-must-be-running rule (relay the "isn't running" answer, never fall back
to raw HTTP or a cloud run) — verified against the axiom_mcp main build the
desktop app bundles. The orphaned references/tools/ manuals are finally wired
into Step 2's read list (MCP mode). The standard registration flow gains
the desktop-app leg: a sixth workflow `setup_desktop_mcp` plus
scripts/setup-desktop-mcp.js (resolve the newest published artifact →
download → extract the bundled axiom-mcp sidecar from the .deb → register
via `axiom-mcp setup save-key`, the key read from AXIOM_API_KEY and sent
over stdin, never argv; AXIOM_DESKTOP_INDEX_URL / --index point resolve and
download at another artifact index, e.g. release candidates, and the
"Axiom Desktop_<ver>" filename form is understood alongside the classic
"AxiomDesktop_<ver>"). macOS / Windows get instructions for the app's tray
"Set up Claude MCP…" key entry. One key story: settings.json stays
canonical, MCP client configs are derived copies, and the rotation warning
now covers them. Docs corrected: desktop-app-server.md (tray path, stdio
not a port, plain-text client configs, restart semantics) and
register-with-claude.md (built-in-server users don't need it). plugin.json
version drift (stuck at 0.8.3) fixed. The desktop-app work itself makes no
change to the fanned-out canon (references/tools/*,
browser-automation-rules.md); the widget-documentation corrections below do.

Also in this release — the widget-documentation audit. The canon
vocabulary had drifted from the widget catalogue the MCP actually ships (its
nested axiom_builder_ir): ten widgets were documented that compile_ir rejects
as unknown (WidgetNavigate, WidgetChatGPT, WidgetCode, WidgetCurrentUrl,
WidgetDriverPassword, WidgetExportCSV, WidgetRandomWait, WidgetInstructions,
WidgetChatGPTGenerateText, WidgetDriverClipboardContents), five authorable
ones were missing (WidgetDriverUnattendedLogin, WidgetGenerateAuthenticatorCode,
WidgetDeleteFromGoogleDrive and the group pair), and the base list still
carried the dead `waitForSelector` alias in place of `wait`. It is now
generated — `npm run build:vocabulary`, with `:check` as the drift detector
(tools/build-action-vocabulary.js) — from that checkout, carrying forward the
fields this repo adds on top of the source (WidgetBotCreate's isLooping /
afterLoopUpdate). The regeneration corrected WidgetBotCreate's
driverLaunchOptions type, which exposed two follow-ons: the example
loop-through-sheet.json declared the same wrong type, and validate-no-code's
schema patch skipped empty param types as falsy, so a legitimately typeless
display param failed validation.

Step pages corrected against the runtime: mouse-click-and-drag documented the
Gmail-search step's params instead of its own start/end coordinates;
remove-results-that-contain-certain-words had its polarity inverted (it
removes the rows that DO contain the words); join-different-data-sources
repeated the Column text in place of the fuzziness description, and its
Column section described the base data when the param selects the join
data's column (blank means the first column, not any column);
write-data-to-an-excel-sheet documented a Write method param that widget does
not have; save-page-as-html claimed it saves to Google Drive when the folder
is local; close-tab described switching rather than closing, and neither tab
page explained that position 0 means the last (rightmost) tab.

Also in this release — agent-doc corrections. Agents were
reproducing their live session as the automation: N clicks on a calendar's
next arrow plus a day click, which encodes the month the widget opened on
and lands wrong on any other day. browser-automation-rules gains a
"Dedicated steps over hand-built click sequences" section
(datePicker/WidgetDatePicker, selectList/WidgetDriverSelectList; a repeated
click step is the signal). compile-save.md carries that rule in its
widget-choice list, plus two more the same transcripts produced: context.url
is the optional START PAGE for browser steps (an automation of AI, sheet or
REST widgets has none, and a spreadsheet URL belongs in that widget's param),
and run_automation name+ir IS save_automation plus a run — never follow it
with a save of the same IR, which is how duplicates get made. navigation.md
gains the datePicker call shape. Pairs with the matching axiom_mcp changes.
Because these ARE canon edits, consumers (the lar system-prompt embed and the
sandbox copies) need a resync when this release is deployed.

## 0.13.0 — troubleshooter knowledge import (phase 1)

First distillation of the extension troubleshooter's knowledge into the
canonical manuals (shared-knowledge-architecture-plan.md, phase 1):
compile-save.md gains the widget-choice rules (extract vs ScrapeMetadata
vs ScrapeLinks, the visit-each-link loop pattern, Sheets read vs write,
evaluate only on explicit code requests); outputs.md gains Drive-widget
vs local download/upload targeting and the five user-side causes of
sheet-write failures (visibility, write access, .xls format, no Google
account, not a Sheets URL). Sources: the extension IR-planner rules and
the prereq sheet-validation causes — both production-proven; the sheet
causes verified live by a test-write validation.

## 0.12.0 — backend primitives

tools/ manuals teach the new backend surface (dev slice; general once pods
ship the branch): scrapeProbe (current-page counts+samples+aligned, zero
matches is data), scrapeV4600 (positional zip, rows always full width),
reporting step variants gotoV4600/clickV4600/enterTextV4600
({ok, matched, currentUrl, title}), honoured idleTimeoutMs, and idempotent
browserOpen reuse. All verified live before documenting.

## 0.11.0 — MCP-first tool manuals

references/tools/ rewritten around the expanded Axiom MCP surface (browser
tools landed): discovery via get_page_html (read the DOM, no sweeps), page
driving and count-verification scrapes via step, save_automation now takes
IR directly (compile+save in one call, warnings surfaced), run_automation
blocks and returns outcomes inline (no trigger/poll loops). @axiom_ai/api
node scripts are documented as the fallback layer.

## 0.10.0 — per-tool knowledge system

New `references/tools/` — the generalized tool-knowledge system: one file
per tool area (sessions, scrape, navigation, outputs, compile-save + INDEX),
each with the same shape: When to use / Call shapes / Failure modes /
Anti-patterns. Only live-verified facts. Includes the scrape ALIGNMENT RULE
(zips are positional with no padding; unequal column counts misalign
silently — verified), the session idle/error-close semantics, and the
consent-wall obligations. browser-automation-rules.md remains the
principles layer; tool mechanics now live here and both actor skills point
at the same files.

## 0.9.1 — zipped multi-column probes

browser-automation-rules.md: document that `scrape()`'s selector argument
accepts an array of `{selector, resultType}` objects — one call probes every
column zipped (verifying selectors, hrefs, and row alignment together,
exactly as the final extract runs), and it is the ONLY way to request
`href` (bare string selectors are always textContent). Forbids
one-selector-at-a-time probing: each scrape call re-navigates and re-sweeps
the whole page.

## 0.9.0 — shared browser-automation core rules

New `references/browser-automation-rules.md`: the actor-independent rules for
building browser automations — probe in the real runtime, consent overlays
must be dismissed in the automation itself (not just during research),
selector craft (semantic, smallest-unique, random-id ban), multi-column
count alignment, single-session probing etiquette, and
verification-is-a-run. This file is the single source of truth shared with
Axiom's OpenHands setup agent (a copy is baked into its sandbox image);
lessons learned on either side land here. SKILL.md Step 2 now requires it
for any automation that touches a live page.

## 0.8.3 — fix: emit the correct value shape for every token-typed param

Every token-typed param the skill produced was wrapped in a JS array — `value: ["[scrape-data]"]`. The runtime's dispatch (`ExecutorJson#buildTokenReplacedParamList`) expects different shapes per `p.type`:

- `token_list`, `merge_token` → `tokenReplaceArray(val)`, which does `val.split("\n")` — i.e. a **newline-separated single string** like `"[a]\n[b]"`. Not a JS array.
- Everything else (`token`, `bot_token`, `merge_token_list`, `row_numbering_token`, `write_google_sheet_token`, `write_csv_data_token`, `write_excel_sheet_token`) → `tokenReplaceString(val)`, which expects a **single bracketed string** like `"[scrape-data]"`.

The array shape passed silently through `tokenReplaceString`'s array-fallback (JSON-stringify then attempt to resolve as a token name — fails, returns the unresolved literal). Downstream steps got the unresolved `["[scrape-data]"]` JSON string instead of the actual upstream data. Writers wrote the literal, BotCreate had no rows to iterate, Continue's conditional ran against the literal string.

The bug stayed latent because the L3 harness scenarios that opted into real-chromium execution (01, 04, 05, 09) didn't use token references — every scenario that did (02, 03, 06, 07, 08, …) had L3 disabled, so axiom_lib runtime never got to reject the bad shape. Surfaced by a maintainer comparing a known-working Chrome-extension-exported axiom against a skill-generated one.

**Fix:**

- `build-axiom.js` — expanded `TOKEN_REF_PARAM_TYPES` to include `row_numbering_token` + the three `write_*_token` types. Added `NEWLINE_SEPARATED_TOKEN_TYPES` set for the two newline-list types. `tokenRefs` emission now goes through `formatTokenRefValue(paramType, refs)` which produces the right shape per type. Multi-ref against a single-slot type now throws clearly. Both helpers are now exported for direct testing.
- `build-axiom.js` — added `coerceTokenValue(paramType, value)` defensive coercion on every read path (`values`, `default_value`, vocab default `value`). If a caller passes the legacy array shape `["[name]"]` on a token-typed param, it's unwrapped to the runtime-correct shape. Re-importing a pre-0.8.3 axiom through `BuildNoCodeWorkflow` now auto-repairs its values.
- `SKILL.md` line 265 — the "always a single-element array" claim is gone. Replaced with a per-type shape table, the runtime-dispatch reference, and a note about auto-repair on re-import.
- `examples/no-code/loop-through-sheet.json` — `bot_token` value `["[google-sheet-data]"]` → `"[google-sheet-data]"`.
- `examples/no-code/scrape-and-write-sheet.json` — `write_google_sheet_token` DATA wired from empty `[]` → `"[scrape-data]"` (the canonical populated shape).
- `test/scripts/build-axiom.spec.ts` — three pre-existing tests updated to assert the correct shape; ten new tests added covering `bot_token`/`token`/`write_google_sheet_token` emission, the single-slot multi-ref rejection, defensive coercion for both shape directions, and direct coverage of `formatTokenRefValue`/`coerceTokenValue` for `token_list`/`merge_token` (no widget in the current vocab uses these types but the runtime branches on them).

251 / 251 tests green across 18 suites. No skill behaviour change beyond the value-shape correction.

## 0.8.2 — docs: confirm before saving / scheduling / triggering paid runs

SKILL.md Step 5 now instructs the skill to get explicit user confirmation before any action that writes to the user's account or consumes paid cloud runtime — saving to the account, attaching a schedule, or triggering a run (`run_automation`) — and to double-confirm anything irreversible (orders, form submissions, messages). Guidance only; no code changes. Added ahead of community-marketplace submission, where destructive/cost-incurring behaviour is a screening concern.

## 0.8.1 — chore: prepare for marketplace publication

Publication-readiness pass — no functional changes to the skill itself.

- Added an `LICENSE` file (ISC) at the repo root. The `license: ISC` declaration was already in `SKILL.md` frontmatter but the repo carried no license file, which marketplace publication expects.
- Added `license`, `homepage`, and `repository` fields to `plugins/axiom/.claude-plugin/plugin.json`. `repository` points at the public GitHub distribution mirror (`axiom-browser-automation/claude-skill`).
- Version bumped to 0.8.1 in lockstep across `plugin.json`, `package.json`, and `SKILL.md`.

Release gate cleared: the 0.8.0 backend dependency (`POST /api/v4/automation`) is live, so the skill is no longer private and can ship to the public mirror. 238/238 tests green.

## 0.8.0 — feat: skill can now save built no-code axioms directly to the user's Axiom account

After `BuildNoCodeWorkflow` produces and validates a no-code AutomationTemplate, the skill now offers to save it straight to the user's account via `POST /api/v4/automation` (the endpoint the backend added for it). Previously the only handoff was a 4-step manual import via the Chrome extension's Cog → "Import or download" → "Select file" → Save flow — five clicks plus knowing the file path, plus needing the extension installed. Now the user gets a single question — *"save '<name>' to your Axiom account now?"* — and on yes the axiom lands in their account with the same X-API-KEY they already use for `axiom.scrape` and friends.

Wiring:

- New `plugins/axiom/skills/axiom/scripts/save-automation.js` — POSTs the AutomationTemplate JSON to `${AXIOM_LAR_URL}/api/v4/automation` with `X-API-KEY`, returns tagged `{ok: true, name, id}` / `{ok: false, error, status?}` on stdout so the workflow can fall back cleanly. Mirrors the conventions of `run-axiom.js` (`AXIOM_LAR_URL` env, `X-API-KEY` header, single-script CLI). 17 unit tests pinning the headers, payload faithfulness, every error path (401/403/404/5xx/network/non-JSON/unexpected-shape), and the `readTemplate()` helper.
- `BuildNoCodeWorkflow.js` now returns a `response.message` that leads with the save offer, plus `response.data.{saveCommand, automationName, artifactPath, importDocsUrl}` and a `response.nextSteps` that gives Claude the exact branching logic (`ok:true` → "Saved ✓"; `ok:false` or user "no" → fall through to import flow; extension not installed → `HandoffToExtensionWorkflow`).
- `SKILL.md` Step 5 rewritten to document the new flow.
- `references/workflows-index.md` updated to mention `save-automation.js` as a `build_no_code` companion.
- Manual-import flow preserved verbatim as the fallback path — no regression for users who decline or whose save fails.

Verified end-to-end against a development backend: saved a sanity-check axiom and got back `id: 24210` from the live endpoint. 238/238 tests green (221 existing + 17 new).

Out of scope by design: passing `id` to upsert (updates), dashboard deep links, automatic save without asking, and publishing to the marketplace/npm — this is a POC branch, not a release. Stays private until the backend endpoint is live.

## 0.7.13 — fix: purge `scrape(null)` anti-pattern from bundled examples + docs (closes S1 from the harness findings)

Two scenarios in the latest harness run (16, 19) produced coded axioms that called `axiom.scrape(null, …)` — passing `null` for the `url` argument. The cloud driver rejects this with a 500: `url` is required. The runtime fix shipped in `@axiom_ai/api@1.0.4` (the method now navigates to `url` internally before scraping, so `null` no longer makes sense), but the skill's bundled examples and reference docs still taught the old pattern, and Claude was emitting it verbatim.

Cleaned up across six files:

- `examples/coded/simple-scrape.js` — pulled fresh from `axiom-api/examples/` (now uses a real URL).
- `examples/coded/login-then-extract.js` — same.
- `examples/coded/parallel-sessions.js` — same.
- `references/axiom-api-surface.md` — `scrape()` row rewritten to call out `url` is required + the post-login navigation behaviour (cookies persist across the internal navigation).
- `references/docs/developer-hub/api/step-functions/integrate-ai.md` — two `scrape(null, …)` examples replaced with real URLs.
- `references/docs/developer-hub/api/step-functions/step-function-vs-no-code-step.md` — table row rewritten to match the new surface.md text.

Test fixture `test/coded/fixtures/invalid/missing-finally.MISSING_LIFECYCLE.js` also updated — its purpose is to fail on the missing `try/finally`, the `scrape(null)` was incidental.

The test harness's bundled `@axiom_ai/api` tarball refreshed to `1.0.4` so the package the container sees matches the latest published surface (the previous tarball was pinned at v1.0.0 and was reinforcing the stale teaching from inside the container).

221/221 tests green.

## 0.7.12 — feat: `WidgetDriverSmartScraper.Select` now accepts an array of column specs (closes P2 from the harness findings)

The v0.7.11 harness re-run confirmed scenarios 03/07/08 fixed but scenario 02 still failed — Claude scaffolded a SmartScraper step with only the row-container selector (`article.product_pod`) and told the user to wire columns manually. Judge: *"defines no column selectors for title, price, or stock, so the scrape produces no actual structured columns and nothing meaningful is written to the sheet."*

Root cause located in `axiom_lib/lib/execution/AxiomApiHelper.js#buildSelectorArray`: the runtime accepts the `smart_selector` param as **either** a string (legacy single-selector) **or** an array of objects with `{selector, resultType}` per column. The helper had no way to express the array shape — it just passed values through verbatim, so callers had to know the full UI-built shape (including `selectedElements` / `rejectedElements` fingerprints) to populate columns.

Fix in `build-axiom.js`: any value targeting a param of type `smart_selector` is now normalised — callers can pass

```js
'Select': [
  { selector: 'article.product_pod h3 a',          resultType: 'textContent' },
  { selector: 'article.product_pod .price_color',  resultType: 'textContent' },
  { selector: 'article.product_pod .availability', resultType: 'textContent' },
]
```

and the helper fills in `selectedElements: []` + `rejectedElements: []` (UI-only fields the runtime ignores). `resultType` defaults to `"textContent"` when omitted. The legacy single-string form (`'Select': 'article.product_pod'`) still works — strings pass through unchanged.

Also adds a "Multi-column scraping" subsection to SKILL.md Step 3 with the canonical shape + the four valid `resultType` values (`textContent`, `innerHTML`, `link`, `axiom-download`).

Three new unit tests pin the happy path + the string-passthrough + preserving UI-pre-populated `selectedElements`. 221/221 green.

## 0.7.11 — feat: skill can now produce fully-wired loops and step-to-step data flows (closes the "defer to manual" gap from the v0.7.10 harness run)

The first run of the LLM-driven test harness caught a consistent pattern: when a user prompt involved "for each row of this sheet, do X" or any step that consumed another step's output, the skill produced a *scaffold* — structurally valid JSON with correct selectors — but left the actual wiring (loop + token references between steps) for the user to finish in the Axiom builder UI. Symptom in the user-facing transcripts:

> *"I couldn't bake the loop step into the JSON — Axiom's loop widget has a malformed field the importer's validator rejects, so it's a one-click add in the UI."*

Root cause (verified against `axiom_extension/test/agent/axioms/axiom_test_correct.json` for the canonical loop shape):

- The schema permits `TemplateLoopThroughData` as a `machine_name`, but **that's the extension's macro name** — the actual JSON uses **`WidgetBotCreate` (start) + body + `WidgetBotComplete` (end)**, with the start carrying `isLooping: true` + `afterLoopUpdate: true` and the body sub-numbered (`"3.1"`, `"3.2"`, …) under the parent.
- `WidgetBotCreate`'s `Loop through data` param is type `bot_token` whose populated shape is `value: ["[<upstream-token-name>]"]` — a single-element array containing the upstream token name in square brackets. The same shape applies to every other token-typed param across the surface (`token`, `token_list`, `merge_token`, `merge_token_list`).
- `build-axiom.js`'s old `values: { paramName: literalValue }` shape had no way to express "this param references step N's output token" — so Claude (correctly) refused to emit broken JSON and punted to the user.

Fix:

- **`build-axiom.js`** — step intent now accepts `tokenRefs: { paramName: "upstreamTokenName" }` alongside `values`. The helper resolves each entry to the canonical `["[<name>]"]` array shape, validates that the target param is one of the token-typed types listed above (rejects with a clear error otherwise), and assigns it to the param's `value`. Arrays-of-names are also accepted for multi-token params. The intent shape also now takes a per-step `stepNumber` override — used to label loop-body sub-steps like `"3.1"` under their parent BotCreate's `"3"`.
- **`action-vocabulary.json`** — patched `WidgetBotCreate` with `isLooping: true` + `afterLoopUpdate: true` (importer-required step-level flags); patched its `driverLaunchOptions` param `type` from `""` to `"hidden"` so the value passes the AJV enum.
- **`SKILL.md`** Step 3 — new "Loops" subsection teaching `WidgetBotCreate` + body + `WidgetBotComplete`, with the `stepNumber` convention spelled out and a pointer to the new example. Plus a general "Token references between steps" subsection explaining when to use `tokenRefs` vs `values`.
- **`examples/no-code/loop-through-sheet.json`** — new fully-wired sheet → loop → body example, generated by `buildAxiom` itself (so it provably matches what the helper produces) and validated against `automation-template-schema.json`.

What this unblocks (from the v0.7.10 harness findings):

- **Scenario 03** (sheet → form, single iteration) — the skill can now wire `WidgetReadGoogleSheet` → `WidgetBotCreate` → form-fill body → `WidgetBotComplete` directly.
- **Scenario 07** (conditional add-to-cart) — `WidgetContinue`'s `Data to check` (`token` type) is now wirable via the same `tokenRefs` mechanism — no more empty `[]` placeholder.
- **Scenario 08** (sheet → form, multi-row) — full loop body works end-to-end, eliminating the workaround Claude was attempting (inlining N copies of the form-fill steps, which previously hit response-token limits and produced a truncated artefact).

Out of scope for this release: P2 from the findings doc (multi-column `smart_selector` for scenarios that scrape distinct columns and write them to a sheet — needs more reverse engineering against the extension's selector serializer). P3 (truncation) is also deferred — likely resolves automatically with loops working, will re-verify in the next harness run.

Tests: 8 new unit tests in `test/scripts/build-axiom.spec.ts` pin the `tokenRefs` happy path + the "tokenRef against a non-token-typed param" / "tokenRef with unknown param name" / "tokenRefs win over values" failure modes, plus the `stepNumber` override and the `isLooping`/`afterLoopUpdate` propagation. 218/218 green.

Source-of-truth references read while reverse-engineering: `axiom_extension/src/axiombuilder/models/widgets/WidgetBotCreate.ts`, `axiom_extension/src/axiombuilder/models/params/ParamToken.ts`, `axiom_extension/test/agent/axioms/loop.json` + `axiom_test_correct.json`.

## 0.7.10 — docs: skill now handles user-reported Google Sheets auth errors by directing the user to reconnect in the Axiom extension

When a user's existing axiom fails at runtime with a Google Sheets auth error — `"Google access token has expired"` / `"Your Google access token is invalid or has expired"` / Google Sheets steps suddenly returning permission errors after working before — the skill previously fell through to its blanket "I don't troubleshoot live runs; check the dashboard's run reports" stance. That left the user without the specific recovery (which is non-obvious: it's a Google-side token revocation, not an axiom bug, and the fix is a one-click reconnect in the Axiom Chrome extension).

This release adds a new **"User-reported runtime errors"** section to [`SKILL.md`](plugins/axiom/skills/axiom/SKILL.md) listing exactly this case + the recovery: click the Axiom extension icon → open **Google Sheets and API key** → **Connect Google Sheets**. Section is structured as a table so future runtime-error rows can be added cleanly. The "What this skill won't do" line that absolutely refused to troubleshoot live runs is softened to point at the new table.

Source-of-truth for the underlying error semantics remains [`references/docs/no-code-tool/troubleshooting/errors/integrations/google-sheets.md`](plugins/axiom/skills/axiom/references/docs/no-code-tool/troubleshooting/errors/integrations/google-sheets.md); the SKILL.md row links there.

No code changes, no validator changes, no example changes — pure SKILL.md content addition.

## 0.7.9 — fix: output-producing steps (SmartScraper, ScrapeLinks, ReadGoogleSheet, …) shipped with an empty `token`

After the 0.7.8 fix unblocked the scrape from running, the next defect surfaced: the "Get Data" step ran but produced no named output — `step.token` was empty, so downstream steps and the user had nothing to reference. This wasn't a 0.7.8 regression; the same shape had been emitted since the helper was introduced.

Same class of defect as 0.7.8: the canonical value lives in the vocabulary (49 of 95 widgets declare a default token — `scrape-data`, `link-data`, `google-sheet-data`, …) and `buildStep` failed to use it. Caller-supplied tokens still win; the vocab default fills the gap when none is passed.

Fix:

- `scripts/build-axiom.js` — `buildStep` now falls back to `widget.token` when the caller doesn't pass one. `buildAxiom` deduplicates collisions across steps (two SmartScraper steps in one axiom become `scrape-data` + `scrape-data-2`).
- `scripts/_src/validate-no-code.js` (+ rebuilt bundle) — new structural check: a widget that declares a vocab token must ship a non-empty step token. The check is permissive on the *name* (callers may rename) and strict on presence.
- `examples/no-code/scrape-and-write-sheet.json` — scraper step now carries `token: "scrape-data"`.
- `references/automation-template-schema.md` — prose now documents the token fallback + dedup behavior.

Discovery credit: end-user smoke test — "the built scraper runs ok, but the Get Data step doesn't give you a token."

## 0.7.8 — fix: generated no-code steps were missing `method`, `modes`, and `index` (axioms imported but hung on about:blank)

A user built a no-code axiom to scrape `https://axiom.ai/`, imported the JSON, and the run hung on `about:blank` — it never navigated. Comparing the generated JSON against a manually-built automation showed every step was missing three fields the Chrome extension's runner needs: `method` (e.g. `{"driver": "driver.gotoV4070"}` — what the runner dispatches on), `modes` (`["driver"]` / `["browser"]`), and `index` (the step's 0-based position). Without `method`/`modes` the step imports cleanly but never executes.

Root cause: `scripts/build-axiom.js`'s `buildStep` constructed each step without those fields, even though `action-vocabulary.json` carries `method`/`modes` for every widget and the function's own docstring claimed it set `index`. The schema, the validator, and the three reference examples all failed to carry or require them too, so nothing caught the gap — and Claude faithfully reproduced the broken example shape.

Fix, across all four guards:

- `scripts/build-axiom.js` — `buildStep` now copies `method`/`modes` from the widget definition and sets `index` to the 0-based step position.
- `references/automation-template-schema.json` — the widget definition now lists `index` as an allowed property and **requires** `index`, `method`, and `modes` (a correct export carrying `index` previously failed AJV because `additionalProperties: false` didn't permit it).
- `scripts/_src/validate-no-code.js` (+ rebuilt bundle) — structural check now verifies each step's `method`/`modes` match the canonical widget definition and that `index` equals the step position, with an explicit "the run hangs on about:blank" message.
- `examples/no-code/*.json` — all three reference axioms regenerated to carry the fields.
- `references/automation-template-schema.md` — minimal-step example + prose now document the three fields as load-bearing at runtime.
- Regression pinned: `test/no-code/fixtures/claude-emitted/missing-method-modes-index.json` is a known-bad fixture asserting the validator rejects the exact reported shape.

Discovery credit: surfaced by an end-user smoke test — "ran it via the skill but it just hung on about:blank and never went to https://axiom.ai".

## 0.7.7 — fix: all bundled-script invocations in skill docs use the announced skill base directory

Every `node plugins/axiom/skills/axiom/<x>` instruction across the skill docs was a relative path that only resolved when the bash tool's CWD happened to match the marketplace source root — which it usually doesn't. Real-world symptom: every new conversation opened with a scary `Cannot find module …/plugins/axiom/skills/axiom/scripts/check-for-updates.js` error before the skill proceeded normally. The same shape silently broke `signup-and-mint-key.js`, `validate-coded.js`, and three `workflows/index.js` examples.

Additionally, the installed cache layout (`<cache>/skills/axiom/...`) has no `plugins/axiom` segment at all, so the relative path was wrong regardless of CWD.

Fix: all 9 `node` invocations across the skill's docs now reference `<SKILL_BASE_DIR>` — the absolute path Claude is told at skill activation ("Base directory for this skill: …") — quoted for paths with spaces. Sites changed:

- `SKILL.md` — `check-for-updates.js`, `signup-and-mint-key.js` (×2), `workflows/index.js invoke build_no_code`, `validate-coded.js`
- `references/account-setup.md` — `signup-and-mint-key.js` (×2)
- `references/workflows-index.md` — `workflows/index.js` (`list`, `dispatch`, `invoke run_automation`)

Discovery credit: surfaced by an end-user session — `Cannot find module /mnt/.../plugins/axiom/skills/axiom/scripts/check-for-updates.js` on every new chat.

## 0.7.5 — build-axiom is now in-path: BuildNoCodeWorkflow accepts an intent and runs the full pipeline

v0.7.4 added the helper but only documented it in SKILL.md — Claude could still ignore the guidance and hand-compose JSON, in which case the strengthened validator would reject it but Claude might then iterate "fix one error at a time" instead of reaching for the helper. v0.7.5 closes that gap by wiring the helper into the workflow itself.

`BuildNoCodeWorkflow.invoke({intent, outputPath})` now runs the full pipeline internally:

```
buildAxiom(intent)            ← clone canonical shape from widgetActionList
  → validateAutomationTemplate ← structural + schema check
  → writeFileSync(outputPath)  ← persist to disk
  → return import-flow message
```

SKILL.md Step 3 directs Claude through the workflow (not the standalone scripts). The standalone `scripts/build-axiom.js` and `scripts/validate-no-code.js` are retained as power-user / CI escape hatches.

The legacy `opts.artifactPath` shape is preserved as a validate-only mode for re-checking files Claude already wrote — but the strengthened validator still rejects hand-composed shapes and the workflow's error message now nudges back toward `opts.intent` for the fix.

`~` in `opts.outputPath` is expanded to the user's home dir so paths like `~/Downloads/axiom-bbc.json` work without extra shell preprocessing.

New: `test/workflows/build-no-code.spec.ts` — 8 specs covering build-via-intent (with disk side-effect), unknown widget rejection, wrong-param-key rejection, missing outputPath guidance, validate-only acceptance of canonical files, hand-composed rejection with recompose hint, and missing-input guidance. Suite total: 197 → 205 across 16 → 17 suites.

## 0.7.4 — build-axiom helper, strengthened validator, regenerated examples

Live install on a clean machine surfaced a structural bug that affected every no-code axiom the skill produced: the generated JSON imported into the Chrome extension with every step rendering as `undefined: <name>` because the canonical step shape — `original_name`, the full param list with the widget's declared types and metadata — was missing. The schema validator passed because the schema's step item is wide-open (`properties: {}`, `required: []`); the structural mismatch only surfaces at import time.

Three coordinated fixes so this can't happen again:

- **New `scripts/build-axiom.js` helper.** Takes a small "intent" JSON (the user's automation name + the list of steps as `{machineName, values}`) and produces a canonical AutomationTemplate by cloning every param from `widgetActionList`. The caller only specifies `value` overrides for named params; the helper fills in `name`, `type`, `description`, `default_value`, `help`, every other field. Wrong param names (`"URL"` instead of `"Enter URL"`) and unknown widgets fail loudly with messages that name the right alternatives. **SKILL.md Step 3 directs Claude to use the helper; hand-composing is explicitly called out as wrong**.

- **Strengthened `scripts/validate-no-code.js`.** Adds a structural check after AJV that catches what the loose schema doesn't:
  - Each step must have `machine_name`, `name`, `original_name`, `stepNumber`, `params`.
  - `machine_name` must resolve to a widget in `widgetActionList`.
  - The step's params must match the widget's declared params by **count, name (by position), and type**.
  - `original_name` must match the widget's canonical name.

  Plus two in-memory schema patches to align it with the widget vocabulary (the vendored schema is slightly stale): the `type` enum gets widened with every type used in `widgetActionList`, and `help` items can now be either strings or `{name, linkSrc, linkText}` objects (which several widgets ship).

- **Three regenerated examples.** `examples/no-code/visit-example.json`, `scheduled-daily.json`, and `scrape-and-write-sheet.json` were rebuilt through the helper and now serve as canonical reference shapes (not hand-compose patterns).

Two regression fixtures land alongside the new test suite:
- `test/no-code/fixtures/invalid/bbc-search-missing-params.param_count.json` — the exact broken JSON a user produced before this release; the strengthened validator now catches it on four counts.
- `test/no-code/fixtures/invalid/step-missing-original-name.required.json` — minimal repro of the missing-`original_name` failure mode.

Plus 19 new specs in `test/scripts/build-axiom.spec.ts` (param cloning, value override semantics, error paths, end-to-end "helper output passes the strengthened validator"). Suite total: 178 → 197 across 15 → 16 suites.

`npm run build:axiom` is the new entry point.

## 0.7.3 — version bump to exercise the update-check flow

Pure version bump — no functional change. Released so the v0.7.2 update-check
flow can be tested end-to-end: an installer on v0.7.2 starts a fresh
conversation, the Step −1 probe runs, finds 0.7.3 upstream, and surfaces the
heads-up. Confirms the live `gh api` lookup, the semver comparison, and the
user-facing message all work in a real Claude Code session.

## 0.7.2 — per-conversation update check

The skill now checks for newer upstream versions the first time it activates in a conversation and prompts the user to upgrade if one's available. Closes the gap where installers who got the skill weeks ago had no idea that fixes had landed since.

How it works:

- New script `plugins/axiom/skills/axiom/scripts/check-for-updates.js` reads the locally-installed `plugin.json`'s `version`, then probes the upstream `main` branch's `plugin.json` via either `gh api` (best for the current private-repo state) or unauthenticated HTTPS (kicks in once the repo flips public). Whichever returns first wins. Hard 5-second timeout; if both fail, the script exits 0 with no output.
- New **SKILL.md Step −1** tells Claude to run the script once per conversation and, if its output starts with `UPDATE_AVAILABLE`, surface a one-line note to the user: "Heads up: skill v\<latest\> is available — run `/plugin marketplace update axiom-skills` then `/reload-plugins` to upgrade." Claude proceeds with the user's request either way.
- Semver-aware comparison (`0.10.0 > 0.9.9` works), null-safe, malformed-input-safe — the check never raises an alarm it shouldn't.

Honours `LOCAL_VERSION_OVERRIDE` and `REMOTE_VERSION_OVERRIDE` env vars for testing without network. Honours `GITHUB_TOKEN` for the curl fallback.

Tests: 21 new specs in `test/scripts/check-for-updates.spec.ts` (compareSemver / formatOutput / readLocalVersion / fetchRemoteVersion primitives with injected fakes — no real network). Suite total: 157 → 178 across 14 → 15 suites.

## 0.7.1 — ask the user where to save the artifact; default to ~/Downloads

SKILL.md Step 3 now tells Claude to ask the user where they want the JSON (or JS) artifact written before it's emitted, with `~/Downloads/axiom-<short-name>.json` as the suggested default. Downloads is the right default because the Chrome extension's import file-picker opens there — making the path of least friction "click Select file, the JSON is already in front of you".

Claude is reminded to resolve `~` to the user's home dir before writing (via `$HOME/Downloads/…` or equivalent) since most file-writing tools don't expand the tilde themselves, and to fall back to `~/` with a heads-up if `~/Downloads` doesn't exist on the machine.

No code changes; no test changes; the workflow still accepts whatever path Claude passes in `opts.artifactPath` and the file just lands somewhere more sensible.

## 0.7.0 — drop save endpoint, drop sample IRs, recommend VS Code

The skill no longer POSTs the validated AutomationTemplate JSON to a backend save endpoint. That endpoint was always behind an unmerged backend branch and was never available on the public Axiom backend, so any external installer hit a 404 the moment the skill tried to save. The skill now writes the JSON to disk and hands the user the path plus the 4-step import flow:

> 1. Open the Chrome extension's builder.
> 2. Click the **Cog** icon in the left toolbar.
> 3. Open **Import or download** → click **Select file** → pick the JSON.
> 4. Save the automation.
>
> Full docs: <https://axiom.ai/docs/no-code-tool/reference/settings/import-export/sharing>

No API key required to ship the artifact; no network call from `BuildNoCodeWorkflow`; no failure modes beyond schema validation.

Other cleanups landing at the same time:

- **Removed the `references/sample-irs/` corpus.** Three large vendored AutomationTemplate samples that overlapped with the hand-crafted `examples/no-code/*.json`. The remaining reference material (schema JSON, schema prose, action vocabulary, examples) is enough for Claude to compose valid artifacts.
- **README recommends the VS Code extension** for day-to-day building. The `/plugin` install commands still require Claude Code (the CLI), but a new **Step 3** points users at the VS Code extension once install is complete — the extension shares plugin install + `~/.claude/settings.json` env vars with the CLI.

Deleted:
- `plugins/axiom/skills/axiom/scripts/save-to-axiom-lar.js`
- `plugins/axiom/skills/axiom/references/rest-save-endpoint.md`
- `plugins/axiom/skills/axiom/references/graphql-task-mutation.md`
- `plugins/axiom/skills/axiom/references/sample-irs/` (3 files)
- `test/no-code/save-helper.spec.ts` (8 tests gone)

Modified:
- `plugins/axiom/skills/axiom/workflows/BuildNoCodeWorkflow.js` — now pure validate + hand-off; no `require()` of the save helper
- `plugins/axiom/skills/axiom/SKILL.md` — Step 5 rewritten; sample-irs bullet removed from Step 2
- `plugins/axiom/skills/axiom/references/workflows-index.md` — `build_no_code` no longer "saves"
- `plugins/axiom/skills/axiom/references/account-setup.md` — onboarding trigger no longer references the save 401
- `package.json` — `save:no-code` npm script removed
- `.env.example` — `AXIOM_API_KEY` comment now references `run-axiom.js` instead of the deleted save helper
- `README.md` — VS Code Step 3 added; CLI-only callout softened
- Version bumped to 0.7.0 in `package.json`, `plugins/axiom/.claude-plugin/plugin.json`, and `SKILL.md` frontmatter

## 0.6.1 — vendor the full axiom.ai docs corpus into the skill

Replaces a vector-store-backed doc retrieval model with file-based docs Claude reads on demand. Skill now ships the entire user-facing documentation tree (332 markdown files across 41 categories) under `plugins/axiom/skills/axiom/references/docs/`, plus a generated `_index.json` so Claude can scan the catalog before reading any specific file.

Rationale: Claude reads structured indices well, picks files precisely, and ingests whole documents rather than chunks. For a single-turn skill where the model isn't context-constrained, vendored markdown + a Claude-readable index is the right shape; retrieval-augmented generation is overkill.

What landed:
- **`references/docs/_index.json`** — generated catalog: 332 entries grouped into 41 category buckets. Each entry has `path`, `title`, `description`, optional `docCategory` + `order`.
- **`references/docs/<full tree>`** — the 332 markdown files, with Nuxt Content frontmatter and `::ComponentName{}` shortcodes preserved.
- **`SKILL.md` Step 2.5** — "always read `_index.json` before composing", with example prompt-to-doc mappings. Emphasises reading 3-6 well-chosen docs rather than scanning the corpus.

## 0.6.0 — five-workflow architecture: signup, build (no-code + coded), run, handoff

The skill now exposes five workflows in a code-based registry. Each is a class with `key`, `description`, `getRoutes()` (regex matchers), and `invoke()` returning `{response, debug}`. Routing precedence is registry order; first match wins.

Two new user-facing capabilities land alongside the registry:

- **Run/trigger a saved axiom from Claude.** Drives the existing Axiom REST surface — no backend changes. Modes: `list` / `trigger` / `status` / `wait`. Limitations of the underlying name-keyed endpoints flow through to the workflow and are documented in `references/workflows-index.md`:
  - No run identity — status reads ask "is any pod running this name?"; concurrent runs of the same axiom can't be told apart.
  - Status is binary (`Running`/`Finished`); failures are indistinguishable from success.
  - Only Google-Sheets-widget output is recoverable via the status endpoint; other scraped data isn't surfaced.
  - No `cancel` mode — `/v4/stop` requires pod credentials we can't reliably recover. Cancel via the dashboard.
- **Tell the user how to install the Chrome extension.** Pure guidance: returns a message pointing at `https://axiom.ai` and the Chrome Web Store URL, with sign-in-with-same-email instructions so the user's saved axioms appear in the extension dashboard.

The five workflows in routing order:

| Key | Wraps | Purpose |
|---|---|---|
| `signup` | `signup-and-mint-key.js` | Bootstrap account + mint API key |
| `build_no_code` | `validate-no-code` + `save-to-axiom-lar` | Emit + validate + save `AutomationTemplate` JSON |
| `build_coded` | `validate-coded` | Emit + validate `@axiom_ai/api` script |
| `run_automation` | `run-axiom.js` | List / trigger by name / status / wait (see caveats above) |
| `handoff_to_extension` | (inline guidance) | Tell the user how to install the Chrome extension and find their saved axioms |

CLI: `node workflows/index.js list | dispatch --message "..." | invoke <key> [opts-json]`. Used by tests + power users.

Total skill tests: 63 → 102 across 10 → 12 suites.

## 0.5.0 — vendor in-app workflow catalog into the skill

Skill consults a sanitised catalog of in-app chat workflows to recognise build-vs-troubleshooting intent without trying to re-implement multi-turn dispatch:

- **`references/workflows/_catalog.json`** — 32 entries, one per workflow. Each carries `key`, `description`, `category` (build/troubleshooting/settings), and an optional `forcing` flag. Drives Step 1 intent classification.
- **`SKILL.md` Step 1** — new troubleshooting-intent branch points the user back to the in-app chat rather than emitting an artifact.

## 0.4.0 — account onboarding (signup + key mint)

The skill can now bootstrap a user from "no Axiom account" or "no API key" to a working state. New artifacts:

- **`scripts/signup-and-mint-key.js`** — combined helper wrapping the three REST calls (`POST /api/user/create` → `POST /api/user/login` → `GET /api/user/key/create`). CLI flags: `--email`, `--name`, `--existing` (skip create), `--check-only` (report whether a key already exists without minting one). Password read from `AXIOM_PASSWORD` env var (never the CLI). Auto-falls-back from create to login when the server returns `email_exists`.
- **`references/account-setup.md`** — Claude-facing reference for the onboarding flow: when to invoke it, the choreography (one question, password via env, run helper, persist key, retry save), error modes, and the key-rotation gotcha.
- **`SKILL.md` Step 0** — Claude now checks `AXIOM_API_KEY` is set before producing artifacts. If not, it walks the user through the decision (existing account vs new vs paste-a-key) and uses the helper.

## 0.3.0 — marketplace-of-plugins layout for local installability

Restructured to canonical Claude Code plugin-marketplace layout: top-level `.claude-plugin/marketplace.json` lists `axiom` plugin under `./plugins/axiom`. All paths updated: package.json scripts, test spec imports + runtime path resolution.

## 0.2.0 — wire the REST save endpoint

- **`references/rest-save-endpoint.md`** — full contract for `POST /api/v4/automation` (request fields, defaults, error table, curl examples).
- **`scripts/save-to-axiom-lar.js`** — Node helper that POSTs a validated AutomationTemplate to the endpoint. Re-runs schema validation before sending; refuses on invalid. Exposes `saveAutomation()` and `buildRequestBody()` for tests.
- **`SKILL.md` Step 5** — Claude runs the save helper for the no-code path after validation passes.

## 0.1.0 — initial scaffold

- Plugin layout: `.claude-plugin/plugin.json` + `skills/axiom/SKILL.md`.
- Dual-output skill: no-code AutomationTemplate JSON + coded `@axiom_ai/api` script.
- Hand-crafted references: `axiom-api-method-allowlist.json` / `…-blocklist.json`, `axiom-api-surface.md`, `decision-tree.md`, `automation-template-schema.md`.
- Validators: `validate-no-code.js` (AJV) and `validate-coded.js` (acorn AST). Same code Claude runs at skill execution time is what the test suite uses.
- Test suite: Jest + ts-jest, covering valid-corpus + filename-coded negative fixtures + Claude-output regression bank.
