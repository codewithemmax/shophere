# 03. Component references from public design systems

Scope: which public design system gives the best reference for each ShopHere component, what its markup and behaviour rules are, and where the prototype (`design/shophere-prototype.html`, spec `docs/system/trust-and-ux.md`) departs from them. ShopHere is plain HTML/CSS/JS, so references are judged on whether their rules survive without a framework.

How this was researched (read this before trusting the table):
- The web fetch tool returned HTTP 403 for every documentation site tried, and `curl` from the sandbox had no route out (status `000`). So no doc website was read directly.
- `git clone` to GitHub worked. Every finding below comes from the docs source files in the public repos, read at the latest commit on 2025 or later. Paths are given so anyone can open them on GitHub.
- Two facts come from web-search snippets only (marked "snippet"). Those pages were not opened.

## 1. Sources

| Name | Where read | Status | Licence (from repo LICENSE) |
|---|---|---|---|
| GOV.UK Frontend (code) | github.com/alphagov/govuk-frontend, `packages/govuk-frontend/src/govuk/components/*` | Cloned OK | MIT, Crown Copyright |
| GOV.UK Design System (guidance) | github.com/alphagov/govuk-design-system, `src/components/*/index.md`, `src/patterns/*/index.md` | Cloned OK | MIT in repo LICENSE. Site text may also be OGL v3: not verified |
| design-system.service.gov.uk | https://design-system.service.gov.uk/components/error-summary/ | Blocked (403) | - |
| ARIA Authoring Practices Guide | github.com/w3c/aria-practices, `content/patterns/*/*-pattern.html` | Cloned OK | W3C Software and Document License |
| USWDS (guidance) | github.com/uswds/uswds-site, `_components/*/guidance/*.md` | Cloned OK | US public domain; CC0 1.0 worldwide (LICENSE.md) |
| designsystem.digital.gov | https://designsystem.digital.gov/components/button-group/ | Blocked (403) | - |
| GitHub Primer (guidance) | github.com/primer/design, `content/components/*.mdx` | Cloned OK | MIT, GitHub Inc. |
| primer.style | https://primer.style/product/ui-patterns/notification-messaging/ | Blocked (403) | - |
| IBM Carbon (guidance) | github.com/carbon-design-system/carbon-website, `src/pages/components/*/{usage,accessibility}.mdx` | Cloned OK | Apache 2.0 |
| Adobe React Spectrum / React Aria docs | github.com/adobe/react-spectrum, `packages/@adobe/react-spectrum/docs/*`, `packages/dev/s2-docs/pages/react-aria/*` | Cloned OK | Apache 2.0 |
| react-spectrum.adobe.com | https://react-spectrum.adobe.com/react-aria/NumberField.html | Blocked (403) | - |
| Radix (docs) | github.com/radix-ui/website, `data/primitives/docs/components/*.mdx` | Cloned OK | MIT, WorkOS |
| Material 3 (web components docs) | github.com/material-components/material-web, `docs/components/*.md` | Cloned OK | Apache 2.0 |
| m3.material.io | https://m3.material.io/components/segmented-buttons/guidelines | Blocked (403) | - |
| Shoelace | github.com/shoelace-style/shoelace, `docs/pages/components/*.md` | Cloned OK | MIT |
| Web Awesome (Shoelace successor) | github.com/shoelace-style/shoelace/blob/next/README.md | Snippet only | MIT core, Pro is commercial (snippet) |
| Nordhealth (Nord) | nordhealth.design, github.com/nordhealth | Blocked; `nordhealth/design-system` repo not found | Not verified |
| Duet | duetds.com, `duetds/duet` repo | Blocked; repo not found | Not verified |
| Atlassian Design System | https://atlassian.design/components/flag/usage | Blocked (403); no public docs repo found | Not verified |

## 2. Findings

Each entry: the best reference for the component, what its source says (seen), then what the prototype does (seen by grep, line numbers in `design/shophere-prototype.html`).

### 2.1 Dialog / bottom sheet
- Reference: APG `content/patterns/dialog-modal/dialog-modal-pattern.html`, USWDS `_components/modal/guidance/accessibility.md`.
- Seen: APG says focus moves into the dialog; if content has lists or several paragraphs, put `tabindex="-1"` on a static element at the start and focus that. For an action that is hard to undo (deleting data, a payment), focus the least destructive action. Escape closes. USWDS: label the modal with its heading via `aria-labelledby`, trap focus, and avoid complex forms or long content in a modal.
- Prototype: five native `<dialog>` elements opened with `showModal()` (l.1861), `aria-labelledby` on each, heading `h2 tabindex="-1"` focused on open, focus returned to the opener on close (l.1865). This matches APG.
- Gap: the checkout form (name, phone, address) lives inside a modal (l.832-848). USWDS says avoid complex forms in modals. "Clear all your data?" (l.871) is a destructive confirm with plain `<dialog>`, not `role="alertdialog"`.

### 2.2 Toast / status message
- Reference: React Spectrum `packages/@adobe/react-spectrum/docs/toast/Toast.mdx`; Carbon `src/pages/components/notification/accessibility.mdx`; Primer `content/deprecated-components/toast.mdx`.
- Seen: Spectrum toasts sit in a landmark region labelled "Notifications", have a 5 s minimum timeout, timers pause on focus or hover, and toasts with an action do not auto-dismiss. Carbon: toast and inline notifications contain no interactive elements and never take focus; anything with buttons is an "actionable" notification that holds focus until handled. Primer marks Toast "usage not encouraged" and points to banners and inline messages. Radix `toast.mdx` requires an `altText` describing another way to do the toast's action, and gives an F8 hotkey to reach the toast viewport.
- Prototype: `toast()` (l.1050-1062) appends to a `role="status" aria-live="polite"` container, adds an Undo button, and removes the toast after 6.5 s with no pause on focus or hover.
- Gap: an Undo action inside a toast that vanishes on a timer breaks every reference above. Basket "remove last unit" (l.1918) relies on that toast for Undo.

### 2.3 Segmented control / radio group
- Reference: APG `radio/radio-group-pattern.html`; Primer `content/components/segmented-control.mdx`; USWDS `_components/button-group/guidance/variants/segmented/*`; Radix `toggle-group.mdx`.
- Seen: the references disagree on role. APG radio group: Tab enters on the checked radio, arrows move focus and check. Primer says a segmented control is a list of buttons, explicitly not `radiogroup`, `tablist` or `toolbar`, and limits it to 2-5 text options; more than 5 should become radios or a dropdown. USWDS: wrap in a list or `role="group"`, and consider something else above three buttons on small screens. Radix ToggleGroup `type="single"` uses roving tabindex with pressed buttons.
- Prototype: nine `role="radiogroup"` groups of `role="radio"` buttons with roving tabindex and arrow keys that select on move (l.1980-2001). The demo-state group has 10 options (l.500-510).
- Gap: 10 segments is double Primer's limit. Arrow keys call `setDemoState` on every press, so a keyboard user passing through re-renders the whole app nine times. Settings options (text size, speed, language) are settings, which native `<input type="radio">` in a `<fieldset>` would give for free with no script.

### 2.4 Tabs
- Reference: GOV.UK `src/components/tabs/index.md` and `govuk-frontend/.../tabs/tabs.mjs`; APG `tabs/tabs-pattern.html`.
- Seen: GOV.UK does not use tabs as page navigation, does not disable tabs, repeats the tab label as a heading inside each panel, and its script removes the `tablist`/`tab` roles below the tablet breakpoint so tabs become a list of links on phones (tabs.mjs l.94-174). APG documents both automatic and manual activation.
- Prototype: no tabs. Bottom nav uses links with `aria-current="page"` (l.171, l.1103). That is the right choice for app destinations.

### 2.5 Combobox / search with suggestions
- Reference: APG `combobox/combobox-pattern.html`; USWDS `_components/combo-box/guidance/accessibility.md`.
- Seen: APG requires `aria-autocomplete` matching the real behaviour (`none`, `list`, `both`). USWDS reports usability problems found in assistive-technology testing (links issue uswds-site#1898) and suggests a Select instead for now; it also says never auto-submit when an option is chosen, because screen readers select options as they read them.
- Prototype: plain `<form role="search">` with a labelled `type="search"` input and `autocomplete="off"`, no suggestion popup (l.477-480). This is safer than a half-built combobox.

### 2.6 Quantity stepper
- Reference: APG `spinbutton/spinbutton-pattern.html`; React Aria `useNumberField` (`packages/dev/s2-docs/pages/react-aria/NumberField/useNumberField.mdx`); Carbon `number-input/usage.mdx`.
- Seen: APG spinbutton: Up/Down change value, Home/End jump to min/max, focus stays in the field, editing uses a real text input. React Aria builds the field from an input plus increment and decrement buttons, and the steppers are optional (`hideStepper`). Carbon says disabled controls are unfocusable and unread by screen readers.
- Prototype: `-` button, `<output>`, `+` button, 48 px, labelled "One less bread" / "One more bread" (l.1298-1300, l.1664). Good naming.
- Gaps: in the list, minus at quantity 1 does nothing and says nothing (l.1889). In the basket, minus at 1 deletes the line and re-renders, so the focused button disappears and focus falls to `<body>` (l.1918). List changes are not announced; basket changes announce only the total. The number cannot be typed.

### 2.7 Chips / filter toggles
- Reference: APG `button/button-pattern.html` (toggle button); Material `docs/components/chip.md`.
- Seen: APG: the label of a toggle button must not change when `aria-pressed` changes. Material: chips always come in a set, and the set is a `toolbar`.
- Prototype: filter chips are `aria-pressed` buttons with fixed labels inside `role="group" aria-label="Filters"` (l.641, l.1461). This follows APG.
- Gap: the result-card "Add" button sets `aria-pressed="true"` and also changes its text to "In basket" (l.1517). APG says do one or the other; doing both makes a screen reader say "In basket, toggle button, pressed".

### 2.8 Stepper / progress (order status)
- Reference: USWDS `_components/step-indicator/guidance/{accessibility,usability}.md`.
- Seen: visually hidden text states each step's completion; `aria-current` marks the current step; a real heading sits below the indicator; show "step X of Y" next to it; navigation is separate from the indicator.
- Prototype: `<ol class="order-steps">` with `aria-current="step"` (l.1761). Done steps show only a check icon that is `aria-hidden` (l.1005), so a screen reader hears "Ordered, Packed, On the way, Delivered" with no "done" status.

### 2.9 Timeline (what ShopHere did)
- Reference: Primer `content/components/timeline.mdx`.
- Seen: Timeline breaks are decorative and hidden from assistive tech; each item's own text must carry its status.
- Prototype: `<ol class="timeline">` with `<time>` and `<details>` per entry (l.1770-1774). Blocked and timeout entries are marked by dot colour only (CSS l.276-277). Whether the entry text also says "blocked" was not checked per entry: not verified.

### 2.10 Description list / summary list
- Reference: GOV.UK `src/components/summary-list/index.md`, `govuk-frontend/.../summary-list/template.njk`; `src/patterns/check-answers/index.md`.
- Seen: `<dl>` with each `dt`/`dd` pair in a row `div`, an optional actions `dd`, and visually hidden text on "Change" links ("Change name"). Check-answers pages put a Change link next to each section and name the submit button after its action.
- Prototype: `<dl class="desc">` for parcel totals and checkout summary (l.1665, l.1732). No Change links. The checkout button names the action and amount ("Place demo order · ₦2,200", l.1733), which matches GOV.UK.

### 2.11 Alert / notification banner
- Reference: GOV.UK `notification-banner/index.md` and `template.njk`; APG `alert/alert-pattern.html`.
- Seen: GOV.UK uses `role="region"` plus `aria-labelledby` for neutral banners and `role="alert"` (focused on load) only for success after an action; one banner per page; never with an error summary. APG warns against alerts that disappear on their own and against frequent interruptions.
- Prototype: offline uses `role="alert"` (l.1836), not-heard and budget-over use `role="status"` (l.1214, l.1478), window-blocked uses `role="alert"` plus a focusable heading (l.1722). Inferred, not tested: offline, budget and window-blocked alerts can appear on one screen together, against GOV.UK's one-banner rule.

### 2.12 Switch
- Reference: APG `switch/switch-pattern.html`; Primer `content/components/toggle-switch.mdx`; Carbon `toggle/usage.mdx`.
- Seen: APG: `role="switch"` with `aria-checked`, Space toggles, label does not change with state. Primer: a visible On/Off status text, a short label plus optional separate description, and the switch applies immediately. Carbon: toggles only for binary actions that take effect at once.
- Prototype: `button role="switch"` with visible On/Off text hidden from AT (l.707-768). This matches APG and Primer. Labels carry long explanations in parentheses ("I use a screen reader (ShopHere will not talk over it)"); Primer would split these into label and description. "Don't keep what I said" is a negative label, so "On" means "not kept" (inference: double negatives confuse).

### 2.13 Button hierarchy
- Reference: GOV.UK `src/components/button/index.md`.
- Seen: few calls to action per page; secondary buttons for secondary actions; warning buttons used very rarely; avoid disabled buttons because of poor contrast; guidance on preventing double clicks.
- Prototype: every unadded result card has a primary "Add" (l.1517), so the results screen can show six or more primary buttons. "Clear everything" uses `btn-danger` once (l.871), which matches GOV.UK warning-button use. `aria-disabled` is used on the mic when unsupported (l.1135), which keeps it focusable; good.

### 2.14 Accordion / details
- Reference: GOV.UK `src/components/details/index.md`; Shoelace `docs/pages/components/details.md`.
- Seen: GOV.UK: do not hide information most users need inside details. Shoelace wraps native `<details>`/`<summary>` behaviour.
- Prototype: native `<details>` for demo controls (l.487) and "What was shared" (l.1599, l.1774). Good fit; the information is secondary.

### 2.15 Skip links
- Reference: GOV.UK `src/components/skip-link/index.md`, `govuk-frontend/.../skip-link/skip-link.mjs`.
- Seen: skip link immediately after `<body>` (after the cookie banner if present); script adds a class to the target so it can take focus without a lasting outline.
- Prototype: two skip links ("main content", "mic") after the demo strip `<p>` (l.469-472); `<main id="main" tabindex="-1">` (l.531). The demo strip comes first, which is acceptable since it is static text like a cookie banner.

### 2.16 Error summary
- Reference: GOV.UK `error-summary/index.md`, `govuk-frontend/.../error-summary/template.njk` and `error-summary.mjs`; `src/patterns/validation/index.md`.
- Seen: summary at the top, focused on load, `role="alert"` on an inner wrapper to avoid a focus/announcement race, one link per error to the field, "Error: " prefixed to the page `<title>`. Turn off HTML5 validation with `novalidate` because browser bubbles cannot be styled or relied on with AT.
- Prototype: checkout and key forms have no `novalidate`, no error summary and no inline error messages. The checkout handler returns silently if `checkValidity()` fails (l.1959-1961), so the shopper sees only the browser's native bubble.

## 3. Patterns to copy

1. Error summary focused on submit, linking to each field, with "Error:" in the title. Source: GOV.UK `error-summary`, `patterns/validation`.
2. Actionable toasts never auto-dismiss; plain toasts last 5 s or more and pause on focus or hover. Source: React Spectrum `Toast.mdx`; Carbon notification accessibility.
3. A toggle keeps one label; state goes in `aria-pressed` or `aria-checked`, never in both the label and the attribute. Source: APG button and switch patterns.
4. Step indicator with visually hidden "completed"/"not completed" text, `aria-current` on the current step, and a real heading below. Source: USWDS step-indicator guidance.
5. Summary list rows with a "Change" link carrying hidden context ("Change palm oil size"). Source: GOV.UK summary-list, check-answers.
6. Destructive confirm dialogs focus the least destructive option or a heading, never the destructive button. Source: APG dialog-modal.
7. One notification banner per screen; combine or show only the highest priority. Source: GOV.UK notification-banner.
8. Segmented controls only for 2-5 immediate view switches; bigger choice sets become radios. Source: Primer segmented-control.
9. Switch with visible On/Off status, short label, separate description. Source: Primer toggle-switch.

## 4. Mistakes to avoid

1. Undo inside a timed toast. The prototype's 6.5 s Undo (l.1050-1062) can expire before a screen reader user reaches it. Spectrum and Carbon both rule this out.
2. Relying on HTML5 validation bubbles at checkout (l.1959). GOV.UK says to turn them off.
3. Re-rendering the element that has focus. Basket minus at 1 (l.1918) destroys the focused button. Move focus to the next row, the parcel heading, or the "Removed" message.
4. Changing a toggle's label and its pressed state together ("Add" to "In basket" with `aria-pressed`, l.1517).
5. A 10-option segmented control with select-on-arrow that triggers heavy state changes (l.500-510, l.1993-2000).
6. Silent controls: list minus at 1 does nothing with no message (l.1889). Either announce "Bread is at 1. Use Remove to take it off" or turn minus into Remove at 1.
7. Status by colour only: timeline dots for blocked and timeout (CSS l.276-277), and done steps with an `aria-hidden` check.
8. Building a suggestion combobox for search before it is needed. USWDS reports AT problems with its own tested combobox.

## 5. Recommendations by screen

- **Basket (screen 5).** Replace the timed Undo toast with an inline "Removed bread from Mama Ngozi Bakery. [Undo]" row that stays until the next change; move focus to it. Per parcel, keep the `<dl>`; add a per-row "Change" link only if quantity editing moves off this screen. At quantity 1, show the minus button as "Remove" with a bin icon so the effect is visible before the tap.
- **List that builds itself (screen 2).** Quantity stepper: keep `-`/`output`/`+`; add a polite message per change ("Bread, 3 loaves"); at 1, swap minus for Remove. Keep `role="group"` per row.
- **Results / comparison strip (screen 3).** Make "Add" a plain button whose label changes ("Add bread from Oja Fresh" to "In basket, remove"), and drop `aria-pressed`. Keep one primary button per screen: the best-price card's Add, or "Add best picks to basket". Keep filter chips as they are (APG toggle buttons in a labelled group).
- **Checkout window (dialog).** Add `novalidate`, inline error messages under each field (`aria-describedby`), and a GOV.UK-style error summary at the top of the dialog body, focused on failed submit. On 360 px, consider a full-screen page instead of a sheet; USWDS advises against forms in modals.
- **Confirm / spoken receipt (screen 6).** Present the receipt as a summary list per shop with "Change" links back to the basket row. Keep the action-named submit button.
- **Orders (screen 7).** Order steps: add visually hidden "done", "current", "not yet" text in each `<li>`; add "Step 3 of 4: On the way" as text next to the parcel heading. Timeline: put "Blocked:" or "No answer:" as words at the start of those entries.
- **Settings (screen 8).** Text size, voice speed and language: native `<fieldset>` + `<input type="radio">` styled as segments. Switches: short label plus a description paragraph linked with `aria-describedby`; rename "Don't keep what I said" to "Keep what I said" (default On) or to a radio pair.
- **Judge view / demo controls.** Demo state (10 options): a native `<select>` or a radio list in the existing `<details>`; apply on change, not on every arrow press. Judge view Shopper / Shop owner: keep the 2-option segmented control.
- **Global alerts.** One banner slot under the header: offline beats window-blocked beats budget. Use `role="alert"` only for offline and window-blocked; others become `role="region"` with a heading.
- **Clear my data dialog.** Use `role="alertdialog"` with `aria-describedby` on the "It cannot be undone" line; keep focus on the heading or "Keep my data".
- **Search (header).** Keep the plain search form. If suggestions are added later, follow APG combobox with `aria-autocomplete="list"` and never act on highlight, only on Enter or tap.

## 6. Could not verify

- No documentation website was opened (403 or no network). All guidance comes from the docs source in each GitHub repo, which may differ from the published site.
- Nordhealth (Nord), Duet and Atlassian: no docs read. Their dialog, toast and stepper rules are not verified.
- Material 3 segmented button guidance on m3.material.io: blocked. The `material-web` repo has no segmented-button doc.
- Web Awesome: only search snippets say Shoelace is sunset and Web Awesome core is MIT. Not opened.
- GOV.UK guidance text licence: repo says MIT; whether site content is also under OGL v3 is not verified.
- USWDS combobox issue uswds-site#1898 is cited by USWDS; its content was not read.
- Prototype behaviour was read from source, not run in a browser or with a screen reader. Claims about announcements (for example "In basket, toggle button, pressed") are inferred from APG, not tested.
- Whether timeline entry text says "blocked" in words for every blocked entry: not verified.
