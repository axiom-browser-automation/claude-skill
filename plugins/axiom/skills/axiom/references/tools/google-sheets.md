# Google Sheets — reading, writing and finding rows

## When to use
Any task that reads from, writes to, clears, finds rows in or creates a
Google Sheet. Read this before the first sheet step is written and before
any run.

## The steps
| Step | Does | Params |
|---|---|---|
| `WidgetReadGoogleSheet` (`readGoogleSheet`) | reads a range into rows | Spreadsheet, Sheet name, First cell, Last cell, Continue when empty |
| `WidgetWriteGoogleSheet` (`writeGoogleSheet`) | writes rows | Spreadsheet, Sheet name, DATA, Write options, Write method |
| `WidgetFindRowGoogleSheet` | finds the row holding given values | Spreadsheet, Sheet name, Values (comma separated), Exact match, Value matching mode, Columns (optional) |
| `WidgetClearGoogleSheet` | clears a range | Spreadsheet, Sheet name, First cell, Last cell |
| `WidgetDeleteRowsFromGoogleSheet` | deletes rows | Spreadsheet URL, Sheet name, First row to delete, Last row to delete |
| `WidgetCreateGoogleSheet` | creates a sheet | Sheet name |
| `WidgetCreateFormattedSheet` | creates a formatted sheet | Sheet |
| `WidgetGoogleDriveFolder` | moves a sheet to a Drive folder | Sheet to move, Folder URL |

## The rules
- **A second sheet step after a read asks where it goes.** When the
  automation reads a sheet and a later step writes, clears, finds or
  deletes in a sheet, never assume that step's sheet. Ask the user once,
  with `ask_user`: the same spreadsheet, and which tab — or a different
  spreadsheet, whose link they paste. A write-back to the row read is
  always the same sheet and tab, so it is not asked; scraped data and
  anything else is:
  `{"kind": "choice", "text": "Where should the results go?", "choices": [{"id": "same_new_tab", "label": "The same spreadsheet, a new tab (tell me its name)"}, {"id": "same_tab", "label": "The same spreadsheet, the tab I read from"}, {"id": "other", "label": "A different spreadsheet (I'll paste the link)"}], "free_text": {"label": "Tab name or spreadsheet link"}}`.
  Carry the answer into the step's "Spreadsheet" and "Sheet name" verbatim,
  and never invent a tab name or a link.
- **Look at the first rows before reading a sheet, and skip a header row.**
  Users usually put labels in row 1 — "Name", "Email", "URL" — and the
  data below. Look with the `step` method `readGoogleSheet`: `{"method":
  "readGoogleSheet", "url": "<the spreadsheet URL>", "sheetName": "<the
  tab>"}` returns the first five rows, read through the Google account the
  user connected to Axiom, the way the sheet steps read. (Never a goto on
  the sheet's URL: the pod browser is not signed in to Google and the step
  tool refuses it.) If row 1 reads as labels — short words, no emails, URLs,
  dates or numbers, unlike the rows under it — start "First cell" on row 2,
  `A2`, and use those labels as the column names in your references,
  `{{row.email}}`. If row 1 is data, start at `A1`. The same look tells you
  what each column holds, which the form and option rules need. When the
  read answers an error (no Google account connected, no access to the
  sheet), ask the user what row 1 holds and never guess.
- **Writing back to the row that was read.** A user asks for this as "mark
  the row sent", "write the result next to each row", "add a column". The
  value goes into the same sheet and tab, on the same row, in a column of
  its own. Which column: the first empty column after the current data
  (count the columns in the rows you looked at and take the next letter),
  unless the user names one; where it is not clear, ask: "Which column
  should I write to? For example H, or the first empty column". Two steps,
  and when the work is a loop they go INSIDE the loop body, at its end,
  after the row's work and its submit, and before the pass's closing wait:
  the row being written is the row being visited, and after the loop there
  is no row. Never after the loop.
  1. `WidgetFindRowGoogleSheet` on the SAME spreadsheet and tab as the read
     step, with "Values (comma separated)" carrying something unique to the
     row from the read, `{{row.email}}`, "Exact match" true, and "Columns
     (optional)" naming that value's column so a match elsewhere cannot
     mislead it. Give the step an `outputKey`, `foundRow`: it returns the
     row's number.
  2. `WidgetWriteGoogleSheet` on the same spreadsheet and tab, "DATA" the
     value to write, "Write options" set to add to the existing data and
     start at the cell made of the column letter and that row number:
     `{"Write options": {"append": true, "startingCell": "H[foundRow]"}}`.
     Inside "Write options" the token is written in bracket form,
     `[foundRow]`; only plain string params have `{{…}}` rewritten.
  "DATA" takes data, never a typed word. The text to write — "sent",
  "submitted", "scraped", "done", whichever word fits the task, the user's
  own word where they gave one — comes from a custom data step placed once
  before the loop: `WidgetFilterDataList` ("Enter custom data") with
  "Custom data" holding that word and an `outputKey`, `marker`; the write
  step's "DATA" is `{{marker}}`. Name the step for the word, "Marker: sent".
  The find step is what makes this safe: it writes to the row by its
  content, not by the loop's count, so a header row, a skipped row or rows
  sorted since the read cannot shift the write onto the wrong line.
- **Scraped data goes to a tab of its own.** When the automation scrapes
  pages and writes to a Google Sheet, the write goes to a new tab in that
  spreadsheet, named for the data, "Scraped data", never onto the tab the
  rows were read from. The write step fails on a tab that does not exist,
  so the tab must be there before the run: name it in the "Sheet name" and
  tell the user to add it, or ask which existing tab to use.
- **In a loop, the write step is inside the loop**, at the end of the body:
  data scraped in a pass exists only in that pass, and a write placed after
  the loop has nothing to write.
- **Ask the user how they want progress tracked**, with `ask_user`, before
  you build the loop. Recommend this: at the end of each pass, move the
  processed row out of the source tab into a "Processed" tab, in this
  order: a find-row step on the source tab with a unique value of the row;
  a write step that appends the row, `{{row}}`, to the "Processed" tab;
  and only then `WidgetDeleteRowsFromGoogleSheet` on the source tab with
  "First row to delete" and "Last row to delete" both the found row number,
  `[foundRow]`. The write comes before the delete, so a row is never lost
  between the two. The source tab then holds only what
  is left to do, so a run that stops partway starts again where it left
  off instead of from the top. Offer the alternative: write a marker back
  to the row instead, "scraped", by the write-back rule above, with a
  `WidgetFilterRemoveWord` step after the read ("Words" `scraped`, "Columns
  (optional)" the marker column) whose output the loop runs over, so marked
  rows are skipped on later runs. That pair, mark then filter, works for
  any per-row loop, forms included. Either way, never write the scraped
  data itself back onto the source row.
  `{"kind": "choice", "text": "How should I track which rows are done? I recommend moving each processed row to a Processed tab, so a stopped run resumes where it left off.", "choices": [{"id": "move", "label": "Move processed rows to a Processed tab"}, {"id": "mark", "label": "Write \"scraped\" next to each row"}, {"id": "none", "label": "Don't track"}]}`
- **Scraped data back onto the source row** is the exception, when the
  user asks for it: it is a single value at most, one cell per row, and it
  goes by the write-back rule, find-row then write to the cell. A table of
  results never goes onto the source row; it goes to its own tab.

## Failure modes

## Anti-patterns
