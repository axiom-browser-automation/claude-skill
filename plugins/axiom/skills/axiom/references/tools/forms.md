# Filling web forms — one control, one step, from a map of the form

## When to use
Any task that types into, chooses in, or submits a form: a sign-up, a contact
form, a Google Form, a checkout, a search box with filters. Read this before
the first step is written and before any run.

## Map the form first
- Read the form's fields before writing a step, and look at the same time for
  a Next control or a page counter (see "A form may run over several pages"):
  for each field its label, the
  control (`input`, `textarea`, `select`, a `role="listbox"`, `role="radio"`,
  `role="checkbox"`, a date input, a file input) and, for a choice, its
  options. One `evaluate` over the form does it in one call; on pages that
  enforce Trusted Types (Google Forms, Gmail) `scrapeProbe` answers 500, so
  use `evaluate` and `get_page_html` there.
- Map the user's words to the form's labels and SAY the map in your report:
  "name → Name, email → Email, how found us → How did you find us?". A word
  that matches no field is a question for the user, never a guess onto the
  nearest field: "reference" does not go into a date field because nothing
  else was free.
- The data comes from the row. Reference each value by its column name,
  `{{row.email}}`, never by a literal copied from the first row.

## One control, one step
- **Name each step after the field it fills**, as the form labels it: the
  step's `name` is "Name", "Email", "How did you find us?", "Submit". The
  builder shows that name on the step, so the user reads the form down the
  step list, and an error names the field: "Error in step 2.3 - \"Email\"".
- **Text and email**: `enterText` on the `<input>` or `<textarea>` the words go
  into, selected by `name`, `aria-label` or its label — never the label, the
  wrapper or the placeholder span.
- **Select lists and dropdowns** take their choice from the row, four ways,
  tried in this order and each proved on the live page before the next.
  1. The select-list step, `WidgetDriverSelectList`, with "Select" on the
     control and "Text" carrying the row's value as a token,
     `{"Select": "select[name=\"team\"]", "Text": "{{row.team}}"}`. It is
     built for a real `<select>` but often works on a custom list too, so
     try it first either way. Never an `<option>` by position.
  2. Two clicks: one on the control to open the list, then one on the option
     the row names. The options are not on the page until the list is open,
     so a single click on the option finds nothing. The option's selector
     comes from data, never from a token written into a selector string:
     a `WidgetDriverCode` step builds it from the row's value, as in the
     options rule below, and the second click takes `{{option}}` as its
     whole selector. For a fixed handful of options, one `if` per option.
  3. A click to open the list, then Press Keys typing the row's value: the
     step's "Data" is the token, "Delimiter" is left empty so each character
     is one key press, and a second Press Keys sends Enter to take the
     highlighted option. For lists that filter as you type.
  4. Where typing does not take either: the script route of way 2, with the
     mapping from the sheet's words to the option's values in the script.
- **Radios, checkboxes and option lists** take their choice from the row.
  Look at what the column holds before building: the `step` method
  `readGoogleSheet` on the user's sheet (the sheets manual) shows the first
  rows, so you can see whether the column's values match the form's
  options exactly, differ in case or wording, or need a mapping. A failed
  option click in the run is a mismatch between the column and the
  options: read the column, repair the mapping, and where the values are
  ones only the user can explain, ask.
  **A data token never goes inside a selector string.** The runtime does
  not substitute it as a value: `div[role="radio"][data-value="[sheetData?*&3]"]`
  matches nothing, every time. A selector that depends on the row is
  produced as data by a JavaScript step, and the click takes that data as
  its whole selector, the builder's "Set selector from data". Two ways,
  tried in this order and each proved on the live page.
  1. A handful of options: one `if` per option inside the loop, testing the
     row's text in words mode, with a click on that option's fixed selector
     in its `then`:
     `{"kind": "if", "data": "{{row}}", "condition": "Spurs", "then": [{"action": "click", "name": "Team: Spurs", "selector": "div[role=\"radio\"][data-value=\"Spurs\"]"}]}`.
  2. Many options, or an attribute the sheet's value only partly matches: a
     `WidgetDriverCode` step assembles the option's selector from the row's
     value and the element's attribute pattern and returns it as a 1×1
     array; the click that follows takes that data as its selector:
     `const value = "{{row.housetrained}}".trim().toLowerCase();`
     `return [[".flex:has(> #petHousetrainedRadio-" + value + ")"]];`
     with `"outputKey": "option"` on the code step and, on the click,
     `{"widgetParams": {"Select": "{{option}}"}}` — the token alone, nothing
     else in the selector. Where the sheet's words and the attribute's
     differ, map them in the script: `const map = {"yes": "true", "no": "false"};`.
  A checkbox click toggles: click it once, for a value that means yes.
- **A date**: three ways, tried in this order, each proved on the live page
  before the next is reached for.
  1. `enterText` into the date field, in the format the field shows
     (`2026-10-06` for `<input type="date">`, otherwise as its placeholder
     reads). Read the field back with `evaluate` to confirm it held the value.
  2. A calendar widget that ignores typing takes the date picker step,
     `WidgetDatePicker`, with its four params: "Select month" (the selector of
     the month title), "Select month change button" (the next or previous
     arrow), "Change month to" (the month text exactly as the calendar shows
     it) and "Change day of month to" (the day). The month and day come from
     the row's date, not typed in as literals.
  3. When neither takes, a `WidgetDriverCode` step runs JavaScript in the
     page: set the input's value and dispatch the `input` and `change` events
     the form listens for. The date reaches the script as a token written
     into the script text — `const date = "{{row.date}}";` — never as a
     literal copied from the first row.
  **Google Forms are the exception.** Their date field does not work like
  the others: typing and the date picker do not set it. Go straight to the
  JavaScript step (way 3), and the date must be in the format the field
  uses — read the field to see its format, and convert the row's date to it
  in the script.
- **Keys are keys.** Press Keys sends keyboard keys, never a row's value: a
  value in the Key field fails the run with "Tried to press the … key". Typing
  is `enterText`; Enter after it is a separate Press Keys step with the Enter
  key alone.
- **Submit last, and DISABLED.** Build the submit click on the real control —
  the `<button type="submit">`, or the `div[role="button"]` carrying the
  action in its `aria-label` — never by generated classes. When no attribute
  gives a selector that holds, select the button by its text: "Submit",
  "Send", "Next", the word on the button, which the builder's selector tool
  sets under Custom → Text. Buttons rarely carry a stable attribute and
  their text rarely changes, so this is often the selector that lasts. Set
  `"disabled": true` on the submit step. A disabled step is saved with the
  automation and skipped by every run, so nothing is submitted until the
  user decides. Never submit on the user's behalf.

## A form may run over several pages
- Check for it while mapping: a Next, Continue or Save and continue control,
  a page counter ("Page 1 of 3"), a progress bar, or fields the user named
  that are not on the first page. Google Forms shows "Next" in place of
  Submit on every page but the last.
- Each page is its own run of steps: fill the page's fields, click its Next,
  then map the page that appears and fill it, until the page that carries
  Submit. Map each page by reading it after the click; the later pages are
  not in the DOM until reached.
- Name the Next step for the page it leaves, "Next: contact details", and
  group each page's steps under the page's heading.
- The Next clicks stay enabled; only the final Submit is built disabled.
- A page that fails to advance usually means a required field on it was
  left empty: the form shows the message beside the field, and the next
  page's selectors then match nothing.

## A form's steps are grouped
- **Every form with four or more fields is grouped, always**: the field
  steps are split into named groups, one per section of the form, so the
  step list reads as the form does:
  `{"kind": "group", "name": "Contact details", "steps": [...]}`,
  then "Address", "How did you find us", and the submit in the last group.
  A form with no sections of its own gets groups of three to five fields
  named for what they hold, "Name and email", "Team and gifts". The
  group's name shows on its collapsed block in the builder, so name it for
  what is inside, as the form's own section heading or the fields it holds.
- A group is organisational only; leave `over` and `item` off it, the loop
  is outside. Inside a loop the groups sit in the body after the goto, and
  the write-back and the closing wait come after the last group.
- A flat run of six or more form steps under a loop is a mistake in the
  build, whatever the form looks like; the groups are part of a finished
  automation, not a tidy-up for later.

## One row, one pass
- **The goto that loads the form is the FIRST step inside the loop body**,
  never before the loop. Every pass must start on a fresh, empty form:
  `{"kind": "loop", "over": "{{rows}}", "item": "row", "body": [
  {"action": "goto", "value": "https://…/form"}, …fields…, …submit…, …wait…]}`.
  A goto placed before the loop opens the form once, so the second row types
  into a form the first row already filled, and the run reports success while
  every entry after the first is wrong.
- The submit is the last form step of the body, and any write-back to the
  sheet (the find-row and write steps of the sheets manual) comes after it,
  still inside the body, before the closing wait.
- **End every pass with a short wait**, 2 seconds, as the last step of the
  body: `{"action": "wait", "name": "Wait for submit", "value": "2000"}`.
  The submit needs that long to reach the server before the next pass's
  goto reloads the page; without it the entry is cut off and the run still
  reports success.
- A group inside the loop keeps the same order: the goto first, in the first
  group or ahead of them, the wait last.
- A required field with no value in the row fails the submit for that row.
  Treat it as a data problem to report, not a step to repair.

## Verification without submitting
- The verification run fills the form for its rows and skips the disabled
  submit, so it creates no entries. Proof of a row is the filled form: after
  the run, read the fields once with `evaluate` and report what each holds.
- TELL THE USER, in the final message: which step is the submit, that it is
  disabled so no data has been sent, and that they enable it in the builder
  (the step's menu, "Enable step") when they are ready to submit for real.

## Track which rows are done, when the form is filled per row
- When the build is complete, offer the user a way to track progress, with
  `ask_user`, before the test-submit offer below. Recommend marking the row:
  `{"kind": "choice", "text": "Shall I track which rows have been submitted? I recommend writing \"submitted\" next to each row once it is sent, and skipping those rows on later runs.", "choices": [{"id": "mark", "label": "Mark each submitted row"}, {"id": "move", "label": "Move submitted rows to a Processed tab"}, {"id": "none", "label": "Don't track"}]}`
- **Mark the row**: by the sheets manual's write-back rule. Once, before
  the loop, a custom data step, `WidgetFilterDataList`, holding the marker
  word — "submitted", or the user's own word — with `outputKey` `marker`.
  Then two steps at the end of the loop body, after the submit and before
  the closing wait: `WidgetFindRowGoogleSheet` on the source sheet and tab
  with a unique value of the row, then `WidgetWriteGoogleSheet` with "DATA"
  `{{marker}}` written into the blank column at the end of the populated
  columns, at `"startingCell": "H[foundRow]"`. "DATA" takes data, so the
  word cannot be typed into the write step itself. Because Submit is built
  disabled, this write runs on the verification run too; say so, and that
  it writes only the marker, never the row's data.
- **Skip what is done**: straight after the read step, before the loop, a
  `WidgetFilterRemoveWord` step with "Data" the read's output, "Words (comma
  separated)" `submitted`, and "Columns (optional)" the marker column, so
  rows already marked drop out. Give it an `outputKey` and loop over that,
  not over the read. A run that stops partway then picks up the unmarked
  rows next time.
- **Move the row** instead: the "Processed" tab method of the sheets manual,
  write the row to the tab, then delete it from the source.

## Then offer a test submit, for a form only
- Once the verification run has proved the fields, ask the user before you
  finish, with `ask_user`: end here with Submit left disabled, or let you run
  one test with Submit enabled. Say what a test does: it submits the form
  for the rows the run works (the test cap, usually 2), so it creates that
  many real entries. Offer this only for a form, and only once.
  `{"kind": "choice", "text": "The fields are filled correctly. Submit is disabled, so nothing has been sent. Shall I run one test with Submit enabled? It will submit 2 real entries.", "choices": [{"id": "submit", "label": "Run a test submit"}, {"id": "end", "label": "End here, I'll enable Submit myself", "terminal": true}]}`
- "End": finish as above, Submit disabled.
- "Run a test submit": set `"disabled": false` on the submit step, re-save with
  the same id, run, then read the page after Submit with `evaluate`.
  - A confirmation: report it, and leave Submit enabled; the user chose it.
  - A validation message beside a field: the field is the thing to fix. A
    wrong format or a wrong control is a form step to repair, by the rules
    above, then one more test. A field with no value, because the row has
    none or no column was mapped to it, is not yours to fill: tell the user
    which field, suggest the value or column to add, and leave Submit
    disabled again until they do.

## Failure modes
- "Couldn't find the element" on a dropdown option: the listbox was not
  opened first, or the option's value does not match the row's text.
- "Tried to press the … key on the keyboard": a data value in a Press Keys
  step. Replace it with `enterText`.
- The run succeeds but the sheet shows nothing: the write-back sits after
  the loop, where the row no longer exists; move it inside.
- Rows after the first carry the first row's values, or fail on a field that
  is "already filled": the goto sits before the loop. Move it to the first
  step of the body.
- The last row of a run never arrives, or every second one is missing: no
  wait at the end of the pass, so the reload cut the submit off.
- A validation message when the user enables Submit: a required field was
  left empty or the format was wrong (a date typed as text, an email
  without @). Fill every required field, in the format the field shows.

## Anti-patterns
- Typing into the first `input[type="text"]` on the page and hoping.
- Press Keys to choose a dropdown value.
- A selector on a Google Forms class such as `.Qr7Oae` or `.KHxj8b`; they are
  generated. The roles and `data-value` attributes are the stable surface.
- A data token inside a selector string. It is never substituted as a
  value; the selector comes from data whole, built by a JavaScript step.
- Bending an unmatched field onto whatever is free instead of asking.
- An enabled submit step, or a run that submits, "to prove it works".
- Reporting a field as working because the run said Success, without having
  read the field's value back in your session.
