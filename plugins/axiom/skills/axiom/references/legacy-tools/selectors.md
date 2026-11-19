# Writing selectors — what makes one last

## When to use
Before authoring ANY selector: a scrape column, a click target, a field to
type into, an element to wait for. A selector is what the automation IS on
the page, so durability beats brevity: a longer selector built on stable
attributes outlives a short one built on a generated name. Code measures
whether a selector matches one element and the right one (`scrapeProbe`,
`scrape()`); the rules below are the judgement about which selector lasts.

## The rules
- **Never build on a name a machine generated** — in a class, an id or an
  attribute value. Those names are regenerated on the site's next deploy and
  every automation built on one breaks silently. The families: hashed names
  (`css-1x9f3k`, `sc-bdVaJa`, `jsx-1234567890`, `ssrcss-10kg4w3-NavigationLink`,
  `emotion-*`, `styled-*`); atomic CSS where each rule is one class (`r-sdzlij`,
  `x1lziwak`); whole-alphabet minification with no digit and no prefix
  (`MiOZsd`, `aoI`, `z0`); framework ids (`_r_13_`, `:r0:`, `ember1234`,
  `elptr_5`, anything ending in a counter); attributes a framework writes for
  itself (`jsaction`, `jscontroller`, `jsname`, `data-reactid`, `data-v-<hash>`,
  `ng-reflect-*`). The test: a name a person wrote reads as words (`nav-item`,
  `searchForm`, `MuiButton-root`); if you cannot say what a name MEANS, a
  machine wrote it. Length is no guide. Pairing a generated id with a good
  attribute does not rescue it — `button[id="elptr_5"][aria-label="Reply"]` is
  `#elptr_5`; the answer is `button[aria-label="Reply"]`. Never a class
  beginning `axiom-` or `selectorgadget_` either: the selector tool injects
  those and they are absent at run time.
- **Prefer, in order:** a purpose-built test attribute (`data-testid`,
  `data-test`, `data-qa`, `data-cy`); a meaningful `data-*` that names the
  action or the thing (`data-action="delete"`, `data-tooltip="Delete"`); a
  stable ARIA attribute that identifies this element rather than a group
  (`aria-label="Delete"`); a human-authored id; a semantic class. Describe WHAT
  the element is, not where it sits. Write an attribute with its element type —
  `input[name="q"]`, `a[href="/about"]`, `button[type="submit"]` — never the
  bare attribute. Keep it as shallow as uniqueness allows, anchored on the
  nearest ancestor with a stable hook rather than walked up to the body. Icon
  buttons carry their meaning in `aria-label` or `data-tooltip`.
- **Position only when position is the meaning.** No `:nth-child`,
  `:nth-of-type`, `:first-child`, `:last-child`, no bare tag chains
  (`div > div > div > span`): they encode today's layout, and after a banner or
  one more wrapper they still match — something else — so nothing reports the
  break. Two exceptions, the same idea: the request names a position ("the
  third row"), or the element sits in a list of identical items where nothing
  else can say which one. Then position goes on the repeating container and
  the attribute on the control inside it — `article:nth-of-type(3)
  button[aria-label^="Like"]` — never a bare positional chain.
- **A human-authored id is excellent** (`#search-form`, `#main-nav`): short,
  unique, meant as an anchor. A generated one is a trap, and sits right next to
  what you want on form fields: `<input id="_r_13_" name="email">` is
  `input[name="email"]`, never `#_r_13_`.
- **Links:** the href is what a link IS and survives redesigns that rename
  every class. `a[href="https://example.org"]` with the type. When the href
  carries volatile parts (session ids, `utm_*`, `fbclid`, timestamps, a cache
  hash) match the stable leading part: `a[href^="/products/"]`. Ignore an href
  only when it is a bare `#`, empty or `javascript:`; a fragment naming a target
  is a real href. Href before ARIA. When one href repeats (navigation reappears
  in a mobile menu and a footer) qualify by the landmark it sits in —
  `nav[aria-label="Main"] a[href="/sport"]` — not by `:nth-child`.
- **Form fields** are identified by what they submit. `name` first (the server
  depends on it), then a test attribute, `aria-label` or the text of the
  `<label>` whose `for` matches, a human id, `placeholder` last (visible copy:
  it changes with rewording and under translation). COMBINE attributes rather
  than lengthening the path — `input[type="search"][name="q"]`; `type` alone
  never identifies a field. A `<select>` by its name; an `<option>` by its
  `value`, never by position. A custom dropdown has no `<select>`: select the
  control that opens it like any other button.
- **The control is the answer, never what sits inside it.** A pointer lands on
  a span, an svg or a div inside the button or link that actually does the
  work. A click presses the `<a>` with an href, the `<button>`, `role="button"`,
  `role="link"`, `role="tab"`, `role="menuitem"`, `type="submit"`; typing goes
  into the `<input>`, `<textarea>` or `[contenteditable]`, not its label, its
  wrapper or its placeholder. Never end a selector at a wrapper inside a
  control: `a[href="/home"]`, not `a[href="/home"] > div`.
- **Reach through what is inside, or up to what encloses.** A wrapper with only
  generated classes is identified by a stable thing inside it: `a:has([aria-label="New post"])`
  (Chrome has supported `:has()` since 105). One condition, attribute over
  text, and never a generated class as the thing `:has()` hangs off. Or anchor
  on the enclosing link and select down: `a[href="/explore/"] span`.
- **Partly generated names:** match the readable part only. `a[class*="NavigationLink"]`
  for `ssrcss-10kg4w3-NavigationLink`; `[id^="user-menu"]` for
  `user-menu-_r_13_`. `^=` for a stem, `$=` for an ending, `*=` for a fragment.
  Weaker than an exact attribute, so only when no clean one exists, and keep
  the element type: `a[class*="NavigationLink"][href="/sport"]`.
- **Repeated items** — feeds, tables, search results, card lists — turn two
  rules around. A scrape or ClickMultiple selector describes what every item
  has in common (the attribute or class every row carries), never one item's
  id, unique href or `:nth-child`. And an attribute holding DATA is not an
  identifier: `aria-label="Like. 42 likes"`, "Reply to Alex", "£24.99" differ
  per card and per minute; match the part that is the same on every card —
  `button[aria-label^="Like"]`. Prefer `^=` (it anchors); never `*=` on a
  single word that appears everywhere.
- **Text** only when the element carries nothing stable and its text is unique
  on the page: copy changes and differs under translation. Never text that is
  only digits or punctuation, never a fragment, and never for a link or button
  that has an href — the href is better by every measure and already there.
- **Iframes:** a selector never descends into a frame — `iframe a` matches
  nothing, the frame is a separate document. An element in a frame is selected
  as it appears IN that frame.
- Avoid selectors that depend on state true only while the page is being
  edited: open menus, hover states, focus rings.

## Failure modes
- A selector on a generated name keeps matching until the site's next deploy,
  then matches nothing: the run fails on a step that "worked yesterday".
- A positional selector keeps matching after a layout change — a different
  element — so the data is wrong and nothing fails. Worse than a failure.
- An attribute that holds data (`aria-label="Like. 42 likes"`) matches one
  card today and none tomorrow.
- A selector that ends at a span inside a link clicks the span: the click
  lands, the link is not followed.

## Anti-patterns
- Copying the first class on the element without asking whether a person wrote it.
- `div > div > div:nth-child(3) > a` for an element that has an href.
- `[href="/about"]` without the element type; `#_r_13_` beside `name="email"`.
- A different selector per item of a list, instead of what the items share.
- Text when an href or a stable attribute is right there.
