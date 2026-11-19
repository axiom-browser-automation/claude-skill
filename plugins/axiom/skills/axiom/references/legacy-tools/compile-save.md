# Compile, save, verify

## When to use
The end of every configure/build task: filled IR → save → verify run. The
deliverable is a SAVED automation that has been seen to run.

## Call shapes (MCP tools — they act as the user)
- **`save_automation`** — pass your completed IR via `ir` (+ `name`): it is
  compiled AND saved in one call and returns the saved task id. Treat any
  `warnings` on the result as real defects: fix the IR and re-save with the
  SAME `id` (omitting `id` creates a new automation; passing it updates).
  `data` exists only for automation JSON that came from outside the session
  (e.g. supplied by the user); anything you author goes through `ir`.
- **`compile_ir`** — standalone validation of an IR without saving. Useful
  for checking column shapes mid-flight; never required before
  save_automation (which compiles internally).
- **`run_automation`** — THE way to verify: pass the saved `task_id`. It
  BLOCKS until the run finishes and returns status plus full error context
  inline — no triggering, no polling. Passing `name` + `ir` instead bundles
  the save and the run in one call — the same save as save_automation, then
  a run. The automation is saved whatever the run does; the result carries
  the save (`saved`, `task_id`, `name`) on success and failure alike. Never
  follow it with save_automation for the same IR — that is a duplicate. Scraped data is never returned
  through tools; the automation delivers it to its configured destination
  (sheet, webhook, email). Success describes execution; `outputVerification`
  remains unverified until destination data is checked separately.
  Optional `timeout_sec` is an integer from 30 to 600, default 180. Choose
  the default or a shorter limit for simple runs. Complex nested loops or
  pagination may need a longer bounded limit, such as 480, only within the
  remaining overall job budget with time left to inspect the report and
  hand back the saved automation. Expiry stops the task; it does not leave
  a detached run working in the background.
- **`get_run_report`** — run history/detail: `task_id` (or `name`) alone
  for the newest report, `+ count` for the last N, `id` for one exact
  report.
- **`diagnose_error`** — `errorText` (one error line from a failed run) and
  optionally `stepMachineName` (the failing step's widget, from
  get_automation): the troubleshooting catalogue's matches — description,
  fixes, the widgets each applies to — plus up to three doc passages. Zero
  matches is an answer: the error is not a known pattern.
- **`search_docs`** — `query` (+ `maxResults`, at most 10): the Axiom docs,
  ranked by relevance.
- **`trigger_bot` / `get_run_status` / `stop_run`** — fire-and-forget
  cloud runs monitored separately. Not needed for normal verification.

## IR rules that decide success
- Unknown actions, unsupported step kinds and unpaired control-flow markers
  fail compilation, including when other steps are valid. Fix the diagnostics
  using `list_actions`; a failed compile saves no partial automation. Raw
  try/catch blocks require `WidgetTry`, `WidgetCatch` and `WidgetTryCatchEnd`.
- Extract steps compile from `columns`: one entry per scraped field, each
  an ABSOLUTE CSS selector:
  ```json
  "columns": [{"name": "<field>", "selector": "<absolute css>", "resultType": "textContent"}]
  ```
  Columns zip positionally — the alignment rule in scrape.md applies to the
  final automation verbatim: only ship columns whose match counts you
  verified equal.
- An extract whose selector/columns are empty compiles to an EMPTY scraper
  — a failed deliverable even when everything else passes.
- Every extract step carries `maxResults`: the count the user named, else
  at least the row count your probe verified (it is a ceiling, so a round
  number above the count is fine). Left out, the compiler caps the step at
  20 rows (the step's own default of 1 would keep one row; 20 is the other
  scrapers' default) and the run reports Success at 20 — save_automation
  refuses to run an extract without it.
- `context.url` is the START PAGE for browser steps and is optional: set it
  only when a step works on a page. An automation of AI, sheet, REST or
  data widgets has no page — omit `context`. A spreadsheet or document URL
  is that widget's param, never the start page (as the start page it just
  compiles to a goto that opens a tab nothing reads).
- Give each loop a unique stable `id`. Inside nested loops, reference the
  intended loop's named item (`{{department.name}}`, `{{member.email}}`),
  including when both loops read the same dataset. Do not replace an outer
  reference with the innermost row. Compilation preserves the loop identity;
  the moustache syntax stays the same.
- Groups organize steps; they do not iterate. Use `kind: "loop"` with
  `over`, `item` and `body` for iteration, optionally placing a plain group
  inside its body. A group's `over` is rejected to avoid a silent single pass.
- If a step is skipped only during agent verification, use `disabled: true`
  with `disableReason: "verification"`. For an explicit user constraint such
  as do-not-submit or save-only, use `disableReason: "user"` and preserve it.
  A skipped write has not been verified. Restoring it at handoff does not
  execute it or retroactively verify it.

## Native control flow

Use native runtime steps for iteration, routing, retries and conditional
writes: `kind: "loop"` with `over`/`item`/`body`, and `kind: "if"` with
`then`/`else` (or the appropriate native conditional/jump widget). Keep retry
cycles bounded. Do not replace a workflow or branch tree with a Code step,
or pre-route an entire dataset into branch-specific tables in JavaScript
when a native If can decide for each row. The saved branches must remain
visible and editable in the builder.

Use native extraction followed by a native If for supported existence,
membership and yes/no checks. Do not add a standalone Code step solely to
feed a boolean into that If. Row routing checks the scoped current row or
column; destination membership instead checks the destination's ID dataset
against the scoped current row's ID. Being inside a loop does not mean every
If must use that loop's row as its `Data to check`. Read actual destination
ID cells, not whole-page text or whitespace-split words.

Here is a complete IR example for a row-by-row status decision. The selectors
illustrate a table; replace them with selectors verified on the target page.
`Data to check` is explicitly scoped to the current row's status, not the
whole dataset. `condition` defaults to a word search, not a JavaScript test.

```json
{
  "version": "0.1",
  "initialPrompt": "Route each order by its status",
  "steps": [
    {"id": "read-orders", "kind": "action", "action": "extract", "outputKey": "orders", "maxResults": 10000, "columns": [
      {"name": "id", "selector": "#orders td[data-col=\"id\"]"},
      {"name": "status", "selector": "#orders td[data-col=\"status\"]"},
      {"name": "total", "selector": "#orders td[data-col=\"total\"]"}
    ]},
    {"id": "route-orders", "kind": "loop", "over": "{{orders}}", "item": "order", "outputKey": "routed-orders", "body": [
      {"id": "ready-order", "kind": "if", "data": "{{order.status}}", "condition": "ready",
        "widgetParams": {
          "Data to check": "{{order.status}}",
          "Condition to check": {"evaluateType": "words", "words": "ready", "matchMode": "any", "wordBoundary": true, "javascript": ""}
        },
        "then": [{"id": "ready-message", "kind": "action", "action": "WidgetDisplayMessage", "value": "Ready: {{order.id}}"}],
        "else": [{"id": "other-message", "kind": "action", "action": "WidgetDisplayMessage", "value": "Other status: {{order.id}}"}]
      }
    ]}
  ]
}
```

For a numeric decision in that same loop, set `data` and `Data to check` to
`{{order.total}}` and replace `Condition to check` with:

```json
{"evaluateType": "javascript", "words": "", "matchMode": "any", "wordBoundary": false, "javascript": "return Number('[orders?@route-orders&2]') >= 100;"}
```

This is a small predicate inside the native If; its `return` decides which
native branch runs. It is not a standalone Code workflow. Inside that nested
condition object use native bracket references: `[orders?@route-orders&2]`
means column 2 of the active `route-orders` row. Moustache references inside
the condition object are not rewritten. Do not put a comparison such as
`total >= 100` in plain `condition` and expect numeric evaluation.

For exact destination membership, use a fresh native group whose sole
data-producing step reads destination ID cells, immediately followed by a
native If. Its small predicate compares each ID cell exactly against the
scoped current row ID, preserving spaces, hyphens and quotes instead of
splitting page text or treating a substring as an ID match.

This minimal example requires a populated destination and assumes both tables
are on the current page. For a destination that may be empty, use the verified
state pattern below before the ID scrape. If navigation is needed, navigate
before the group. Cover the full destination with the scrape cap/pager;
unreadable or truncated data is not an empty set.

```json
{
  "version": "0.1",
  "initialPrompt": "Check each order ID against existing destination ID cells",
  "steps": [
    {"id": "read-membership-orders", "kind": "action", "action": "extract", "outputKey": "orders", "maxResults": 10000,
      "columns": [{"name": "id", "selector": "#orders td[data-col=\"id\"]"}]},
    {"id": "check-orders", "kind": "loop", "over": "{{orders}}", "item": "order", "outputKey": "checked-orders", "body": [
      {"id": "destination-check", "kind": "group", "outputKey": "destination-check-result", "steps": [
        {"id": "read-existing-ids", "kind": "action", "action": "extract", "outputKey": "destination-ids", "maxResults": 10000,
          "columns": [{"name": "id", "selector": "#ledger td[data-col=\"id\"]"}]},
        {"id": "already-exists", "kind": "if", "data": "{{destination-ids}}", "condition": "",
          "widgetParams": {
            "Data to check": "{{destination-ids}}",
            "Condition to check": {"evaluateType": "javascript", "words": "", "matchMode": "any", "wordBoundary": false,
              "javascript": "return Array.isArray(input) && input.some(row => String(row[0]) === \"[orders?@check-orders&0]\");"},
            "Reverse condition": false
          },
          "then": [{"id": "present-message", "kind": "action", "action": "WidgetDisplayMessage", "value": "Already exists: {{order.id}}"}],
          "else": [{"id": "absent-message", "kind": "action", "action": "WidgetDisplayMessage", "value": "Absent: {{order.id}}"}]
        }
      ]}
    ]}
  ]
}
```

Here `input` is the fresh group's accumulator populated only by the ID scrape;
setting `Data to check` alone does not bind that JavaScript variable. Keep
that scrape as the only producing step before the predicate. Do not replace
`input` with a destination token embedded in JavaScript: empty or singleton
tokens can render as empty text or scalars rather than an array. Keep any
requested writes in the native branch, and refresh the destination ID data
before later decisions if earlier branches changed it.

First-seen tracking across pages also uses native state. Initialize a `seen`
dataset before the page and row loops. For each row, copy it with native
custom data inside a fresh group, then let a native If check that snapshot.
Only the unseen branch appends the current ID back to `seen`; the duplicate
branch leaves state unchanged. Do not initialize `seen` again on each page.
Keep source first-seen state separate from destination-written IDs, which
must only be updated after a confirmed write.

This complete example reads page links from the current page, then classifies
IDs across those pages without a Code step. Replace the illustrative selectors
with observed ones and set scrape limits/pagers to cover the requested data.
The one-column blank initialization row is not an entry: tracked rows have
two columns, ID and marker. Thus neither a blank ID nor the marker text is a
reserved ID; each is FIRST once and DUPLICATE on later appearances. If the
user instead wants blank IDs skipped, put that decision in a native If.

```json
{
  "version": "0.1",
  "initialPrompt": "Classify first and duplicate IDs across pages",
  "steps": [
    {"id": "read-pages", "kind": "action", "action": "extract", "outputKey": "pages", "maxResults": 1000,
      "columns": [{"name": "url", "selector": "#pages a", "resultType": "href"}]},
    {"id": "init-seen", "kind": "action", "action": "WidgetFilterDataList", "outputKey": "seen", "widgetParams": {"Custom data": " "}},
    {"id": "seen-entry-marker", "kind": "action", "action": "WidgetFilterDataList", "outputKey": "seen-entry-marker", "widgetParams": {"Custom data": "seen-entry"}},
    {"id": "page-loop", "kind": "loop", "over": "{{pages}}", "item": "page", "outputKey": "all-pages-result", "body": [
      {"id": "open-page", "kind": "action", "action": "goto", "value": "{{page.url}}"},
      {"id": "read-orders", "kind": "action", "action": "extract", "outputKey": "orders", "maxResults": 1000,
        "columns": [{"name": "id", "selector": "#orders td[data-col=\"id\"]"}]},
      {"id": "order-loop", "kind": "loop", "over": "{{orders}}", "item": "order", "outputKey": "page-orders-result", "body": [
        {"id": "seen-check", "kind": "group", "outputKey": "seen-check-result", "steps": [
          {"id": "load-seen", "kind": "action", "action": "WidgetFilterDataList", "outputKey": "seen-snapshot", "widgetParams": {"Custom data": "{{seen}}"}},
          {"id": "duplicate", "kind": "if", "data": "{{seen-snapshot}}", "condition": "",
            "widgetParams": {
              "Data to check": "{{seen-snapshot}}",
              "Condition to check": {"evaluateType": "javascript", "words": "", "matchMode": "any", "wordBoundary": false,
                "javascript": "return Array.isArray(input) && input.some(row => row.length === 2 && row[1] === 'seen-entry' && String(row[0]) === \"[orders?@order-loop&0]\");"},
              "Reverse condition": false
            },
            "then": [{"id": "audit-duplicate", "kind": "action", "action": "WidgetDisplayMessage", "value": "DUPLICATE {{order.id}}"}],
            "else": [
              {"id": "make-seen-entry", "kind": "action", "action": "WidgetFilterAppend", "outputKey": "seen-entry",
                "widgetParams": {"Data A": "{{order.id}}", "Data B": "{{seen-entry-marker}}", "Append mode": "horizontal", "Horizontal append start column": "B"}},
              {"id": "remember-id", "kind": "action", "action": "WidgetFilterAppend", "outputKey": "seen",
                "widgetParams": {"Data A": "{{seen}}", "Data B": "{{seen-entry}}", "Append mode": "vertical", "Horizontal append start column": "A"}},
              {"id": "route-first", "kind": "action", "action": "WidgetDisplayMessage", "value": "FIRST {{order.id}}"}
            ]
          }
        ]}
      ]}
    ]}
  ]
}
```

The snapshot copy must be the group's only producing step before its If,
so `input` is the seen dataset. The unseen branch's horizontal append makes
an ID/marker row; the vertical append overwrites the same `seen` output with
the old rows plus that new entry. The native loops, If and append steps keep
the state update and both routes visible in the builder.

An ID-only scrape can fail when a destination is legitimately empty. A generic
"Couldn't find content" error also covers failed reads, so never catch it and
assume an empty set. Inspect the destination and identify its mutually
exclusive populated root and authoritative empty marker. Read those together
with a native presence scrape, then use native If branches to validate exactly
one match. Verify the empty marker's identity and exact observed text. Only
that verified empty branch may proceed without an ID scrape; the populated
branch must still read its ID cells successfully and completely.

This complete example illustrates a table `#ledger` or an explicit paragraph
`#ledger-empty` saying `No entries.`. Replace both selectors and their small
root/text predicates with the inspected page's actual representations. Missing,
ambiguous or unrecognized state stops without writes. An ID read error also
stops; reaching the configured ID cap is incomplete and blocks writes. Add an
observed pager and compare an authoritative row count when available; a cap
alone cannot prove that every expected row was read. Refresh state and ID data
before each write decision, particularly after navigation or earlier writes.

```json
{
  "version": "0.1",
  "initialPrompt": "Check exact destination IDs only after validating populated or explicit empty state",
  "steps": [
    {"id": "read-safe-orders", "kind": "action", "action": "extract", "outputKey": "orders", "maxResults": 10000, "columns": [{"name": "id", "selector": "#orders td[data-col=\"id\"]"}]},
    {
      "id": "check-safe-orders",
      "kind": "loop",
      "over": "{{orders}}",
      "item": "order",
      "outputKey": "safe-orders-result",
      "body": [
        {
          "id": "validated-destination-state",
          "kind": "group",
          "outputKey": "validated-destination-result",
          "steps": [
            {"id": "read-destination-state", "kind": "action", "action": "extract", "outputKey": "destination-state", "maxResults": 2, "columns": [{"name": "state", "selector": "#ledger, #ledger-empty", "resultType": "outerHTML"}]},
            {
              "id": "explicit-empty-destination",
              "kind": "if",
              "data": "{{destination-state}}",
              "condition": "",
              "widgetParams": {
                "Data to check": "{{destination-state}}",
                "Condition to check": {"evaluateType": "javascript", "words": "", "matchMode": "any", "wordBoundary": false, "javascript": "return Array.isArray(input) && input.length === 1 && typeof input[0][0] === \"string\" && /^<p\\b(?=[^>]*\\sid=\"ledger-empty\"(?:\\s|>))[^>]*>\\s*No entries\\.\\s*<\\/p>$/.test(input[0][0].trim());"},
                "Reverse condition": false
              },
              "then": [
                {"id": "safe-empty", "kind": "action", "action": "WidgetDisplayMessage", "value": "Absent: {{order.id}}"}
              ],
              "else": [
                {
                  "id": "populated-destination",
                  "kind": "if",
                  "data": "{{destination-state}}",
                  "condition": "",
                  "widgetParams": {
                    "Data to check": "{{destination-state}}",
                    "Condition to check": {"evaluateType": "javascript", "words": "", "matchMode": "any", "wordBoundary": false, "javascript": "return Array.isArray(input) && input.length === 1 && typeof input[0][0] === \"string\" && /^<table\\b(?=[^>]*\\sid=\"ledger\"(?:\\s|>))[^>]*>/.test(input[0][0].trim()) && /<\\/table>$/.test(input[0][0].trim());"},
                    "Reverse condition": false
                  },
                  "then": [
                    {
                      "id": "safe-id-check",
                      "kind": "group",
                      "outputKey": "safe-id-check-result",
                      "steps": [
                        {"id": "read-safe-ids", "kind": "action", "action": "extract", "outputKey": "safe-destination-ids", "maxResults": 10000, "columns": [{"name": "id", "selector": "#ledger td[data-col=\"id\"]"}]},
                        {
                          "id": "safe-id-read-complete",
                          "kind": "if",
                          "data": "{{safe-destination-ids}}",
                          "condition": "",
                          "widgetParams": {
                            "Data to check": "{{safe-destination-ids}}",
                            "Condition to check": {"evaluateType": "javascript", "words": "", "matchMode": "any", "wordBoundary": false, "javascript": "return Array.isArray(input) && input.length > 0 && input.length < 10000 && input.every(row => Array.isArray(row) && typeof row[0] === \"string\");"},
                            "Reverse condition": false
                          },
                          "then": [
                            {
                              "id": "safe-already-exists",
                              "kind": "if",
                              "data": "{{safe-destination-ids}}",
                              "condition": "",
                              "widgetParams": {
                                "Data to check": "{{safe-destination-ids}}",
                                "Condition to check": {"evaluateType": "javascript", "words": "", "matchMode": "any", "wordBoundary": false, "javascript": "return Array.isArray(input) && input.some(row => String(row[0]) === \"[orders?@check-safe-orders&0]\");"},
                                "Reverse condition": false
                              },
                              "then": [
                                {"id": "safe-present", "kind": "action", "action": "WidgetDisplayMessage", "value": "Already exists: {{order.id}}"}
                              ],
                              "else": [
                                {"id": "safe-absent", "kind": "action", "action": "WidgetDisplayMessage", "value": "Absent: {{order.id}}"}
                              ]
                            }
                          ],
                          "else": [
                            {"id": "incomplete-destination-message", "kind": "action", "action": "WidgetDisplayMessage", "value": "Destination unreadable, ambiguous or incomplete: no writes."},
                            {"id": "incomplete-destination-stop", "kind": "action", "action": "WidgetEndRun"}
                          ]
                        }
                      ]
                    }
                  ],
                  "else": [
                    {"id": "invalid-destination-message", "kind": "action", "action": "WidgetDisplayMessage", "value": "Destination unreadable, ambiguous or incomplete: no writes."},
                    {"id": "invalid-destination-stop", "kind": "action", "action": "WidgetEndRun"}
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

Keep the state probe separate from the fresh ID group's sole producing scrape.
The small predicates validate destination state and decide native branches;
they do not replace the workflow with Code. `End run` deliberately stops an
unverified read: its execution status does not establish a verified destination
or permission to write. Preserve the read failure and tell the user what
prevented verification.

Use Code (`evaluate` / `WidgetDriverCode`) only for a specific unsupported
data transformation or site operation. First check `list_actions`, state the
exact capability gap, and keep the snippet limited to that operation. Keep
iteration, branching, retry bounds and write decisions in native steps
around it; a missing selector is not a capability gap.
That exception does not justify computing supported destination-membership
or existence booleans in Code; their extraction and branches remain native.

## Check the requested output

Before running, define the expected destination, fields, inclusion/exclusion
rules and counts from the user's request. After a successful execution, read
the destination once with authorized read tools where available and compare
actual rows and values. Include rejected/empty branches and duplicate handling
when the task asks for them. A disabled step or an unselected branch may never
run even when execution reports Success.

If the destination cannot be read, report output as unverified and explain
which checks remain. Missing data in a run report is normal; it is not proof
that a scrape failed. Do not repeat writes merely to check them. A repeat-run
test belongs only to an authorized deduplication check or a safe test fixture.

## Widget choice (the wrong widget fails silently)
- Page CONTENT (articles, products, listings, tables, prices) → an extract
  step. NEVER `WidgetDriverScrapeMetadata` for content: it reads META TAGS
  only (title, og:/twitter:) and is right only when the user explicitly
  asked for page metadata.
- A LIST OF LINKS as the deliverable → `WidgetDriverScrapeLinks`
  (purpose-built for link output). But when each link must then be
  VISITED, extract the links into a named output instead and loop over it
  (goto each link → extract inside the loop body).
- Google Sheets: data FROM a sheet → `WidgetReadGoogleSheet` (usually with
  a per-row loop); results TO a sheet → extract, then
  `WidgetWriteGoogleSheet`. They are not interchangeable.
- Before adding a Code step (`evaluate`), apply the capability-gap rule
  above; never use it as a workaround for a selector you have not found.
- A calendar/date picker → `WidgetDatePicker`, never N clicks on the next
  arrow plus a day click: the clicks encode the month the widget opened on
  when you authored and land wrong any other day; the widget pages until
  the month title matches at run time. A dropdown → `WidgetDriverSelectList`,
  not an open-click and an option-click. The same click step repeated in
  your IR is the signal to look for the dedicated step.

## Failure modes
- A timeout or Stopped result is not proof of a configuration defect. Do
  not rerun writes: another run can repeat rows already written. Keep the
  saved `task_id` and any report identity from the result. Inspect that
  exact report with `get_run_report` (`id`) when available; otherwise look
  up the saved `task_id` without attributing an older report to this run.
  Hand back the saved automation and report it as stopped and unverified,
  including how far it got if known. A missing report is not success. Do
  not detach verification or poll indefinitely.
- `warnings` on save_automation are the compiler telling you a field will
  not work — never ship without resolving them.
- A failed verify run: call `diagnose_error` with each error line (and the
  failing step's widget) BEFORE changing anything — it returns the known
  causes and fixes and the doc passages that apply; `search_docs` answers
  step semantics you are unsure of.
- Two failed repair rounds on the same step: ask the user (`ask_user`)
  instead of a third attempt — a guess presented as a fix is worse than a
  question.
- Runs fail legitimately at steps whose values only the user can supply —
  an expected failure at a user-owned empty field is not your bug; a
  failure at a field you filled is.

## Anti-patterns
- Copying compiled JSON between tools — save_automation takes the IR.
- Saving through raw HTTP when the MCP tools are available (the HTTP path
  is the documented fallback, not the default).
- Declaring success without a verify run, or with a verify run that wrote
  the wrong shape/amount of data.
