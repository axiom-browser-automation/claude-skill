# `@axiom_ai/api` method surface

Authoritative list of methods Claude may emit when producing a coded axiom. Anything not in the allowlist below will fail `validate-coded.mjs`. Source of truth: [`axiom-api/src/axiom-api.js`](../../../../axiom-api/src/axiom-api.js) on the published `@axiom_ai/api` package.

## Lifecycle (always pair these)

| Method | Signature | Notes |
|---|---|---|
| `browserOpen(options?)` | `async browserOpen(options?: object): Promise<string>` | Opens a cloud browser session. Returns the CDP endpoint and caches it on the instance as `axiom.cdpLink`. `options` are the session's settings, below. |
| `browserOpenDetailed(options?)` | `async browserOpenDetailed(options?: object): Promise<{endpoint, region?, regions?}>` | Opens a session as `browserOpen` does, with the same options, and answers what the backend says of its region with the handle: `endpoint` is the CDP endpoint, `region` the region the session was given (`null` for none), `regions` the account's regions (`{default, regions: [{name, label}]}`). `region` and `regions` are absent when the backend's answer does not carry them. |
| `browserClose(cdpLink?)` | `async browserClose(cdpLink?: string): Promise<string>` | Closes the session. Pass `cdpLink` only if you're closing a session from a different instance (rare). |

Every coded axiom must wrap step calls in `try { … } finally { await axiom.browserClose() }` — the validator enforces this for either open.

### Session settings — `browserOpen(options)`

Fixed for the life of the session; to change one, close and reopen. All optional. An option the library doesn't know throws a `TypeError` naming it.

| Option | Use it when |
|---|---|
| `idleTimeoutMs: number` | The script has long gaps between browser commands. Default 30000, clamped to 5000–600000. |
| `record: boolean` | The user wants a replay of the session in their dashboard. |
| `iframes: boolean` | An element visible on the page is reported as not found because it sits inside an `<iframe>` (embedded forms, payment fields, widgets). Off by default — it slows every step. |
| `bypassBotDetection: boolean` | The site answers a normal session with a bot-detection wall (Cloudflare "Verify you are human"). Slower; a page may still need `solveCaptcha()`. |
| `timezone: string` | The site shows times or availability by visitor timezone. IANA name, e.g. `'America/New_York'`. |
| `blockResources: object` | Heavy pages where only the text matters. URL pattern → resource types: `{'*': ['image', 'font']}`. Don't block `script`, `xhr` or `fetch` on client-rendered pages. |
| `proxy: {server, username?, password?}` | The user's code must reach the site through their proxy. A list picks one at random per session. Read the credentials from the environment — never write them into the script. |
| `region: string` | The site answers by visitor country and the user has chosen one of their account's regions: the session's traffic leaves from there. A region name, e.g. `'us-east'`; `browserOpenDetailed` lists the account's. Only on the user's word, never your own choice. The `desktop` target ignores it. |
| `reuse: string \| true` | Reopening after a suspected session loss: returns the old session if it is still alive instead of a second browser. |

## Navigation

| Method | Signature |
|---|---|
| `goto(url, doNotShareLocalstorage?, openInNewTab?)` | URL navigation. Third arg `true` opens a new tab. |
| `switchBrowserTab(selectTab)` | Switch focus to a tab by name/URL substring. |

## Interaction

| Method | Signature |
|---|---|
| `click(select, leftClickRightClick?, optionalClick?)` | Single click. `optionalClick: true` makes the step a no-op when the selector matches nothing within 10 seconds; a number of milliseconds in its place sets that wait. |
| `clickMultiple(select, leftClickRightClick?, maxClicks?)` | Click every match up to `maxClicks`. |
| `clickEngagementButton(select, setValueToCheck)` | Idempotent like/follow/subscribe toggle. |
| `hover(select)` | Mouse-over an element. |
| `clickAndDrag(startCoordinates, endCoordinates)` | Mouse-down at one point, release at another. Coordinates are `{scrollX, scrollY, clientX, clientY}`. |
| `enterText(selectTextField, text, delay?, appendExisting?, customLineBreak?, optionalText?)` | Type text into an input. |
| `pressKeys(key, delimiter?, delay?)` | Fire keyboard events (Enter, Tab, arrow keys, modifier combinations). |
| `selectList(select, text)` | Pick an option in a native `<select>` by visible text. |
| `datePicker(selectMonth, selectMonthChangeButton, changeMonthTo, changeDayOfMonthTo)` | Navigate a calendar widget. |

## Data

| Method | Signature |
|---|---|
| `scrape(url, selector, pager, max_results, settings)` | Smart-scrape rows. `scrape` navigates to `url` (or to each URL in turn if given an array) and extracts matching rows in the same call — `url` is required, do **not** pass `null` (the cloud driver crashes with a 500). Browser session/cookies persist across the internal navigation, so this works after a login flow too — just pass the post-login page's URL. |
| `scrapeMetadata(metadata)` | Extract structured page-level fields (title, OG tags, schema.org blocks). |
| `getClipboardContents()` | Read the cloud browser's clipboard (after a copy step). |

## AI and utility

| Method | Signature |
|---|---|
| `integrateAI(aiOptions)` | Inline LLM call (extract or generate). `aiOptions: {aiFunction, key?, model?, prompt?, extractData?, promptExtract?}`. |
| `solveCaptcha(apiKey?)` | Hand current page's captcha to a third-party solver. Omit `apiKey` to use the one stored on the account. |
| `wait(time)` | Pause on the pod (keeps the session alive) for `time` ms. |
| `restartBrowser()` | Restart Chrome within the same session. |

## Forbidden

- `step()` — internal dispatcher. Emit a named method like `goto()` or `click()` instead.
- Any underscore-prefixed name (`_sleep`, `_pollStepResult`, `_shouldFallBackToPolling`) — private implementation.
- Imports from any path other than `'@axiom_ai/api'`.

## Always

- Import as `import { AxiomApi } from '@axiom_ai/api'`.
- Read the API key from `process.env.<NAME>`, never inline a literal.
- Wrap step calls in `try { … } finally { await axiom.browserClose() }`.
