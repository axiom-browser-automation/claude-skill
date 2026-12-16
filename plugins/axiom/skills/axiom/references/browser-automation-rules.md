<!-- GENERATED from axiom_mcp src/catalog/knowledge/browser-automation-rules.md by tools/build-action-vocabulary.js — edit it there. -->
# Browser-automation rules (shared core)

Actor-independent rules for building Axiom browser automations. This is the
single source of truth shared by the Claude builder skill and the OpenHands
setup agent — lessons learned here apply to BOTH. The copy baked into the
agent sandbox image is regenerated from this file by the maintainers' sync step.

Scope: how to research pages, choose selectors, and configure extractions.
Actor policy (credentials, deliverable format, interaction protocol) lives in
each consumer's own skill — not here.

## The runtime is the only truth

- The automation runs inside Axiom's runtime browser — a cloud pod, or the
  desktop app's local browser on the desktop host. Static HTML fetched any
  other way lies: content may be rendered by JavaScript, gated behind consent
  banners, or differ by viewport. Never trust a selector you have not seen
  match in an Axiom browser session.
- Probe before you commit: a `scrape(url, selector, null, 1–3, {})` call is a
  cheap selector test. Keep `max_results` small — larger probes waste the
  user's time and money.
- **Probe ALL columns in ONE call, zipped, with per-column result types.**
  The `selector` argument accepts an array of `{selector, resultType}`
  objects — the same shape the final extract step runs — and returns the
  columns zipped into rows:

      await axiom.scrape(url, [
          {selector: '.item .title > a', resultType: 'textContent'},
          {selector: '.item .title > a', resultType: 'href'},
          {selector: '.item .score',     resultType: 'textContent'},
      ], null, 3, {})

  One call verifies every selector, the href extraction, AND the row
  alignment (mismatched counts corrupt the zip) exactly as the automation
  will run it. Do NOT probe one selector at a time — every `scrape()` call
  re-navigates and re-scrolls the whole page, so N single-selector probes
  cost N page sweeps and N waits for nothing extra. Do NOT try to get URLs
  by passing `resultType` anywhere else (settings, a bare string): a plain
  string selector is always scraped as `textContent` — the array-of-objects
  shape above is the ONLY way to request `href`.
- **Candidate selectors are columns too.** Comparing `.title a` against
  `.row > a`? Put every candidate in the same call as its own column and
  read counts/samples side by side from one sweep. A candidate that matches
  nothing yields empty strings — it cannot fail the call (verified live).
  An entire research phase should rarely need more than 1-2 scrape calls.

## Bot checks (Cloudflare and the like)
A page saying "Verify you are human", "Performing security verification" or
"Just a moment…", with a Cloudflare mark or a Ray ID, is a bot check. It is
not a login wall and not a network problem, whatever its URL says (a `/login`
URL under a bot check is still a bot check): never offer a login session or a
proxy for it, never ask a login question, and never ask the user what to do.
It is met with a setting, in every kind of job:
- Reopen the research browser ONCE with `open_browser`
  `bypass_bot_detection: true` (a repair adds `as_automation` with the
  automation's id) and use the new handle from then on, closing the old
  session once the new one is open. Go to the page again if the new browser
  is not on it, and give the check up to 30 seconds to clear before reading
  it again.
- Once the real page shows, research it like any other page. Every save and
  edit from this research sets the bypass on the automation (`settings_carried`
  in the result), so the verification run passes the check the same way: run
  it as for any automation, and tell the user the setting is on.
- A check can be slow. If the reopened browser still shows it, wait 30
  seconds and read again, twice at most. A check still there after that did
  not clear in time, which is not the site blocking anything: open nothing
  further, save the steps whose targets you could not see without selectors,
  run once, and report the automation UNVERIFIED, naming the bot check. On the
  cloud host, tell the user in plain words that the check did not clear in
  time, that another attempt may get through, and that if it keeps happening
  the Axiom desktop app uses their own connection
  (https://axiom.ai/install-desktop-app). On the desktop host, name the app's
  "Attach to existing Chrome" mode, which runs in a browser the user has
  already validated.

## Sites that refuse the cloud browser
On the cloud host `get_page_html` names a page that is the site turning the
browser away, by what the page itself shows about why. None of them is a page
still loading, and none is helped by reopening, retrying or a run.
- **A refusal signed by a service that screens cloud and datacentre traffic**
  (Akamai's "Access Denied" with its Reference number, Cloudflare's "you have
  been blocked" page once the bypass is on, an Incapsula incident page, "Proxy
  or VPN detected"), or **a notice that the site is not available in this
  country or region, when the read names it a refusal**. Ask nothing about a
  login or the address. The page does
  not prove why, so the user is told what happened and what they could try,
  never that it will work: the site refused Axiom's cloud browser, sites often
  do this to cloud traffic (or: the site says it is not available where the
  cloud browser runs), and the Axiom desktop app uses their own connection, so
  it may work there (https://axiom.ai/install-desktop-app). Never "this site
  blocks cloud browsers", and never the desktop app as a fix. The site's pages
  were never seen, so nothing about the site is presented as built, found or
  nearly done. A job brief says which question to ask and what the final
  message carries.
- **A forbidden page**: "403 Forbidden" or "Access Denied" that says nothing
  about why. That is usually a page that needs a login or an address that is
  wrong. It is no sign that the site refuses cloud browsers: never say so and
  never offer the desktop app for it. A job brief says what to ask.

## Sites that answer by visitor country
A notice that the content is not available in the visitor's country or
region, HTTP 451, or a forced redirect to another country's site is none of
the above while a region is left to try: the session manual's Region section
says what to ask the user and what to do with the answer. Once the browser is
in a region the user chose for the site, or the account has no other region,
`get_page_html` names the notice a refusal, and it is handled as one.

## Elements inside frames
An element inside an `<iframe>` (an embedded form, a payment field, an
editor, a third-party widget) is in a separate document. A session opened
without iframes neither reads it nor reaches it, and a read, step or probe that
misses on a page with frames says so (`frames_hint`).
- Reopen the research browser ONCE with `open_browser` `iframes: true` and use
  the new handle, closing the old session once the new one is open. A bypass
  already on stays on.
- Its reads show each frame's document after the top one, each marked as its
  own; its steps and probes search every frame, child frames first, as the
  run will. Select the element as it appears in its frame's document, never
  through the `<iframe>`, and prove it with a probe.
- Every save and edit from that research sets iframes on the automation
  (`settings_carried` in the result). Every step of a run with iframes on
  searches every frame, which can make a step miss content on a page full of
  embedded frames (ads, video players): run the saved automation and see the
  data it returns before you report it working.

## Login walls

A page that asks for a username and password is a login wall; a URL ending
in `/login` is not evidence of one until the page is read, and a bot check
there is a bot check. When your brief says the user's own browser session is
loaded for that host, read the page and reload it once first: the session
usually answers the wall. A page still logged out after the reload is asked
with a workflow question offering both ways through: "Share my login session"
(`store_cookies`), which works for any kind of login, and "Log in with saved
credentials" (`login_credentials`), for a username-and-password form. A
share that comes back `done` with `data.empty` found no signed-in session
for the site in the user's browser: say so, say that signing in to the
site in another tab and sharing again will work, and ask the login
question again with both choices, the share offered again once. A login
the user skipped or declined is asked again, with the share first, when they
later say they are signed in or will not give a password; never answer that
with advice about the desktop app or the Store cookies run option. A
`login_credentials` done result hands you the credential's id in
`data.credential_id`; the secret never reaches you.
- First log your research session in with that id: the `step` tool's
  `loginWithCredentials` (the pod fetches and types the secret). Check the
  page is past the wall, and configure the pages behind the login from what
  they show, never from a guess.
- Add a "Log in with credentials" step (`WidgetDriverUnattendedLogin`) in
  front of the walled step with that id. The step's own entry — `list_actions`
  on it, or its note in the action vocabulary — says what the step types,
  what must follow it, and how a two-step login is built.
- A login that is not a form at all (an SSO button, a magic link) cannot be
  built from credentials: offer the login session only.
- A username or password the user wrote in their request is no exception: a
  secret is never typed into a step or saved in the automation, whoever
  supplied it. The compiler removes a step that types literal text into a
  password field, and a Code step that sets one.
- A value another step produces at run time is not a saved secret: a sign-up
  form's generated password is typed into its password fields as that step's
  data token alone.

## Cookie/consent overlays

Most news and EU sites open under a consent wall. If probes return consent
text ("We use cookies", "Accept", "Let me choose"), you are looking at the
overlay, not the page. Three obligations, always all three:

1. Dismiss it in your research session first — only trust probes taken after.
2. Dismiss it in THE AUTOMATION: every fresh run starts with a clean profile
   and hits the wall again, so the automation needs a click step that
   dismisses the overlay BEFORE any extract step. An automation without one
   scrapes the wall.
3. Make that click OPTIONAL. The banner is absent on many runs — stored
   consent, another country, an A/B variant, a page that remembers the
   dismissal — and a required click on a missing element fails the run
   before any extract. No-code: the Click step's `"Optional click": true`
   (the no-code validator rejects a consent click without it). Coded / MCP:
   `click(selector, 'left', true)` — the third argument. How long either
   form waits for the banner, and how to change it, is the step's own entry.

A banner whose buttons sit in an iframe is the exception: it does not cover
the page for a session without iframes, and reaching it turns iframes on for
the whole automation. When the content the automation needs reads behind it,
build without the click, keep iframes off, and say in your closing message
that the banner is left open. Reach it with iframes only when it blocks the
content.

## Sessions are scarce and watched

- Batch all probing into ONE script and ONE session per research phase. Each
  open/close cycles the live view a user may be watching, and re-opening is
  slow.
- Close the session when research ends — an open session holds one of the
  account's browser slots, and slots cost money.
- Error semantics: `CONTENT_NOT_FOUND` = the selector matched nothing (try
  another). `SESSION_CLOSED` = the session expired; reopen and continue.
  `CAPACITY` / "all bot allocations in use" = wait a few seconds and retry —
  do not spin.

## Writing selectors

The rules are a manual of their own, `tools/selectors.md`: never a name a
machine generated, what to prefer and in what order, position only when
position is the meaning, how links, form fields, controls, repeated items,
text and iframes are each selected. In short: prefer stable, semantic
selectors (`article.product_pod h3 a`) over positional ones
(`div > div:nth-child(3) > a`), the smallest selector that uniquely
identifies the target, and never an auto-generated id or class.

## Dedicated steps over hand-built click sequences
What you did in the live session is not automatically what the automation
should do. A sequence of clicks reproduces the state the page was in when
you authored; a dedicated step reads the page at run time. Calendars are
the clearest case: N clicks on the next arrow encode the month the widget
happened to open on today and land on the wrong month any other day. Use
`datePicker` / `WidgetDatePicker` (month-title selector, next/previous
button selector, the month text exactly as the title shows it, the day) —
it pages until the title matches. Likewise a dropdown is `selectList` /
`WidgetDriverSelectList`, not an open-click plus an option-click. If the
IR you are about to save has the same click step repeated, ask what state
it is walking to and which step reaches that state directly.

## Multi-column extraction

- One column per scraped field. Each column's CSS must be scoped so every
  column matches the SAME number of elements — the runtime zips matches into
  rows in column order, and misaligned counts shear the rows.
- `resultType` defaults to text; use the link/href variant for URLs and the
  image/src variant for images.
- Verify after configuring: fetch the page and check each column's counts;
  after compiling/emitting, confirm the scraper's selector field actually
  carries your columns. An extract with no columns (or an empty selector)
  produces an EMPTY scraper — a failed deliverable, even if everything else
  works.

## Verify execution and output

- The proof a configuration works is a real run in the Axiom runtime, not the
  code or JSON looking right. Success describes execution, not the requested
  destination rows: conditional branches and disabled steps may not run.
- Define the expected rows, fields and conditional inclusion before the run.
  Check destination data once using authorized reads where available. If the
  destination is inaccessible or a write was skipped, report output as
  unverified. Do not repeat side effects merely to inspect their results.
- A run that fails at a step whose values the user still has to supply (their
  spreadsheet, folder, login) is an EXPECTED failure — everything before it
  succeeding is the verification. Do not spend repair effort on it.
- Skip live verification only when the automation has side effects that must
  not happen twice (orders, messages, account-locking logins) — and say so.

## Do no harm

- No destructive browser actions: no purchases, deletions, or submitting real
  forms unless the task explicitly requires it.
- Stay on the backend you were configured for; never call a different one.
