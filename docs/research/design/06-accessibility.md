# 06. Accessibility for blind and low-vision mobile shoppers

Scope: WCAG 2.2 AA criteria that matter most for ShopHere, TalkBack with Chrome on low-end Android, and an audit of `design/shophere-prototype.html` (2,045 lines) against them. Spec cross-checked: `docs/system/trust-and-ux.md` C5.

**How the research was done, and its limit.** Every `web_fetch` in this session returned HTTP 403, including `https://example.com`, and `curl` from the sandbox had no network (exit 7). No page could be opened. Everything under "Sources" comes from **web search result snippets only**. All sources are marked "blocked". A snippet is the search engine's excerpt of the page. I used only what the snippet itself says, and I paraphrased it. Before anyone quotes these sources publicly, open each page and check it.

The audit in section 2b is first-hand. I read the HTML, grepped it, and computed contrast ratios with the WCAG luminance formula in Python. No browser was available (no Chrome or Chromium on the box), so nothing was rendered or tested with TalkBack. Each audit item is marked **Seen** (in the code) or **Inferred** (expected behaviour, not tested).

## 1. Sources

| # | Name | URL | Status |
|---|------|-----|--------|
| S1 | W3C Understanding 2.4.11 Focus Not Obscured (Minimum) | https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html | blocked (403); snippet only |
| S2 | W3C Technique C43, CSS scroll-padding | https://www.w3.org/WAI/WCAG22/Techniques/css/C43.html | blocked; snippet only |
| S3 | W3C Understanding 3.3.7 Redundant Entry | https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry | blocked (403); snippet only |
| S4 | W3C Understanding 3.3.8 Accessible Authentication (Minimum) | https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum | blocked (403); snippet only |
| S5 | W3C Failure F109 (blocking paste of codes) | https://www.w3.org/WAI/WCAG22/Techniques/failures/F109.html | blocked; snippet only |
| S6 | W3C Understanding 4.1.3 Status Messages | https://www.w3.org/WAI/WCAG21/Understanding/status-messages.html | blocked (403); snippet only |
| S7 | W3C Understanding 2.5.8 Target Size (Minimum) | https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html | blocked (403); snippet only |
| S8 | W3C Understanding 1.4.10 Reflow | https://www.w3.org/WAI/WCAG21/Understanding/reflow | blocked; snippet only |
| S9 | W3C Technique G225 (horizontal panels within 320 px) | https://www.w3.org/WAI/WCAG22/Techniques/general/G225 | blocked; snippet only |
| S10 | W3C ARIA APG Button pattern | https://www.w3.org/WAI/ARIA/apg/patterns/button/ | blocked; snippet only |
| S11 | WebAIM Screen Reader User Survey #10 (blog) | https://webaim.org/blog/screen-reader-user-survey-10-results/ | blocked (403); snippet only |
| S12 | WebAIM, Using TalkBack to Evaluate Web Accessibility | https://webaim.org/articles/talkback/ | blocked; snippet only |
| S13 | Adrian Roselli, My WebAIM 10th SR User Survey Takeaways | https://adrianroselli.com/2024/02/my-webaim-10th-sr-user-survey-takeaways.html | blocked; snippet only |
| S14 | Adrian Roselli, Defining 'Toast' Messages | https://adrianroselli.com/2020/01/defining-toast-messages.html | blocked (403); snippet only |
| S15 | Adrian Roselli, Block Links, Cards, Clickable Regions | http://adrianroselli.com/2020/02/block-links-cards-clickable-regions-etc.html | blocked; snippet only |
| S16 | Scott O'Hara, output: HTML's native live region element | https://www.scottohara.me/blog/2019/07/10/the-output-element.html | blocked; snippet only |
| S17 | Scott O'Hara, Are we live? | https://www.scottohara.me/blog/2022/02/05/are-we-live.html | blocked; snippet only |
| S18 | Sarah Higley, Playing with state | https://sarahmhigley.com/writing/playing-with-state/ | blocked; snippet only |
| S19 | MDN, aria-pressed | https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-pressed | blocked; snippet only |
| S20 | MDN, ARIA live regions guide | https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions | blocked; snippet only |
| S21 | Vispero (TPGi), Screen reader support for ARIA live regions | https://vispero.com/resources/screen-reader-support-aria-live-regions/ | blocked; snippet only |
| S22 | Deque, Screen Readers: punctuation and symbols | https://www.deque.com/blog/dont-screen-readers-read-whats-screen-part-1-punctuation-typographic-symbols/ | blocked; snippet was empty |
| S23 | Ricky Onsman, Money Talks! Formatting currency | https://onsman.com/money-talks-formatting-currency-in-web-content/ | blocked; snippet only |
| S24 | Chromium issue 478890185 (TalkBack and label changes) | https://issues.chromium.org/issues/478890185 | blocked; snippet only |
| S25 | Google issue 585215913 (TalkBack drops aria-pressed state) | https://issuetracker.google.com/issues/585215913/resources | blocked; snippet only |
| S26 | Chrome for Developers, Respect OS text scale | https://developer.chrome.com/docs/modern-web-guidance/guides/accessibility/respect-os-text-scale | blocked (403); snippet only |
| S27 | Adrian Roselli, Maybe Don't Rely on Google's "Modern Web Guidance" | https://adrianroselli.com/2026/05/maybe-dont-rely-on-googles-modern-web-guidance.html | blocked; snippet said only "No" |
| S28 | GOV.UK, Research with blind users on mobile devices (2016) | https://accessibility.blog.gov.uk/2016/06/09/research-with-blind-users-on-mobile-devices/ | blocked; snippet only |
| S29 | BBC GEL, Routing | https://bbc.github.io/gel/foundations/routing/ | blocked; snippet only |
| S30 | Wang et al., "I Bought This for Me to Look More Ordinary", CHI 2019 | https://klasses.cs.uchicago.edu/archive/2020/winter/20370-1/readings/BlindShopping.pdf | blocked; snippet only |
| S31 | Revamp, online shopping for BLV users (arXiv 2102.00576) | https://arxiv.org/abs/2102.00576v1 | blocked; snippet only |
| S32 | InstaFetch, "All in One Place" (ODU, 2024) | https://www.cs.odu.edu/~sampath/publications/journal/PACM_2024_Yash.pdf | blocked; snippet only |
| S33 | AFB, Barriers to Digital Inclusion survey | https://afb.org/research-and-initiatives/bdis-series/barriers-digital-inclusion-survey/final-thoughts | blocked; snippet only |
| S34 | Paradigm Initiative, Disability policy in Nigeria's digital ecosystem | https://paradigmhq.org/report/assessing-disability-policy-and-practice-in-nigerias-digital-ecosystem-a-policy-brief/ | blocked; snippet only |
| S35 | Accessibility Nigeria (a11yng) | https://a11yng.org/ | blocked; snippet only |
| S36 | Accesstech Innovation and Research Centre, Lagos | https://www.accesstechinnovation.org/ | blocked; snippet only |
| S37 | Nigeria Association of the Blind, Lagos chapter | https://www.nablagos.org/ | blocked; snippet only |

## 2. Findings

### 2a. What the sources say (from snippets)

- **2.4.11 Focus not obscured.** W3C names sticky footers, sticky headers and non-modal dialogs as the usual causes of hidden focus (S1). At AA, partial cover is allowed and full cover fails. W3C technique C43 fixes this with CSS `scroll-padding` (S2).
- **2.5.8 Target size.** The minimum is 24 by 24 CSS px. Exceptions cover spacing, an equivalent control, inline links, user-agent controls and essential cases (S7). ShopHere's own 48 px rule is twice the AA minimum.
- **3.3.7 Redundant entry.** W3C says the browser's autocomplete does **not** count. The site itself has to supply the stored value or avoid asking again (S3).
- **3.3.8 Accessible authentication.** The goal is an easy, secure login without memory or transcription tests (S4). F109 says that blocking a single paste of a password or code fails the criterion (S5).
- **4.1.3 Status messages.** Status messages need a role or property so assistive tech can present them without moving focus (S6).
- **Live regions are unreliable.** TPGi/Vispero calls screen reader support for live regions "disappointingly inconsistent" (S21). MDN says `assertive` interrupts current speech and should be kept for urgent messages (S20). Scott O'Hara describes a toast as a brief status message that must not steal focus (S16).
- **Toggle buttons.** The APG and MDN both say a toggle's label must not change when its state changes (S10, S19). Sarah Higley says start/stop buttons usually change their name instead of using `aria-pressed` (S18). Two Chromium/TalkBack bug reports matter here. One says TalkBack does not announce a button's text or `aria-label` when it changes on activation (S24). The other says TalkBack can drop the `aria-pressed` state when the name comes from text content (S25, reported in WebView).
- **Mobile screen readers.** WebAIM #10 (1,539 responses, Dec 2023 to Jan 2024) reports 91.3% mobile screen reader use, with VoiceOver at 70.6% (S11). The respondents are mostly from North America and Europe, so iOS is likely over-represented compared with Nigeria. That comparison is inferred, and Nigerian figures are not verified. Roselli notes that users with disabilities rate themselves far more proficient (S13).
- **Large text on Android.** Chrome's guide says mobile browsers ignore the OS font size by default. A `<meta name="text-scale">` tag opts a page in, and the browser then scales the root `1rem` (S26). Roselli has a 2026 post titled "Maybe Don't Rely on Google's 'Modern Web Guidance'" (S27). Its content could not be read.
- **Route change.** BBC GEL says that when a screen's markup is replaced, focus resets to `<body>` and the new title is not announced (S29).
- **Reflow.** 320 CSS px equals a 1280 px window at 400% zoom (S8). Horizontally scrolling panels pass if each panel fits within 320 px (G225, S9).
- **Prices and symbols.** Onsman says most screen readers announce common currency symbols such as "$" and "£" (S23). No source I found covers the naira sign, ₦ (U+20A6). Not verified.
- **Blind shoppers.** The CHI 2019 study found blind shoppers work hard to judge how goods look to others (S30). Revamp names two barriers, poor image descriptions and being unable to filter large amounts of information with a screen reader, and was tested with 8 BLV users (S31). InstaFetch, tested with 14 blind users, cut the time needed to go through items by gathering them in one place (S32). In AFB's survey, over 80% of people who order food or shop online reported at least occasional difficulty (S33).
- **Nigeria.** Paradigm Initiative says Nigeria has no national digital accessibility standard and that digital platforms routinely fail basic checks (S34). Possible local testers and partners: Accessibility Nigeria (S35), Accesstech (Lagos, trains blind people in digital skills, S36) and Nigeria Association of the Blind, Lagos (S37).

### 2b. Prototype audit (`design/shophere-prototype.html`)

What already passes (Seen):
- Every button, chip, qty stepper button, nav link, `.link-btn`, `summary` and `.check` row has `min-height` 48 px (lines 171-251). 2.5.8 passes with margin.
- Computed contrast: `--c-ink-2` on `--c-surface-2` is 6.33:1. Warn text is 7.34:1, error 6.37:1, info 9.56:1. White on the Alhaji Musa accent is 5.93:1 and white on the mic is 5.99:1. All pass 4.5:1.
- Route changes set `document.title` (line 1105) and focus the screen's `<h1>` (line 1109). The announcer batches messages, at most one every 2 s (lines 1031-1046). Interim speech words are not live (line 615 comment).
- Reduced motion sets the duration tokens to 0 (line 113). The file contains no `animation` or `transition` rules (grep).

Defects:

| # | Line(s) | Defect | Criterion | Seen or inferred |
|---|---------|--------|-----------|------------------|
| D1 | 168, 297, 288, 359 | On phones the bottom nav (72 px, fixed), the mic dock (fixed, about 100 px tall), the toast stack (fixed, same bottom offset as the mic) and the sticky basket bar all sit over the bottom of the page. The file has no `scroll-padding` or `scroll-margin` (grep: 0 hits). A control that receives Tab focus near the bottom edge can end up fully behind the nav or mic. | 2.4.11 | Seen (CSS); covering not rendered |
| D2 | 288 vs 297 | The toast region and the mic dock share `bottom: calc(var(--nav-h) + var(--s-4))`. Toasts have z-index 40 and the mic 30, so a toast covers the mic for 6.5 s. | 2.4.11 | Seen |
| D3 | 1061, 1918 | Basket "b-minus" to 0 removes the line. The only Undo is inside a toast that is removed after 6.5 s, and the toast sits at line 804, far from the basket in DOM order. A TalkBack user would struggle to swipe to it in time. | 2.2.1, 4.1.3 | Seen (code); timing for TalkBack inferred |
| D4 | 804 | The toast container is `role="status"` and holds a focusable Undo button. Live region content is read as flat text, without button semantics. | 4.1.3 | Seen; announcement wording inferred |
| D5 | 1154, 1109 | `startListening()` calls `go("listen")`, which moves focus to the `<h1>` "I'm listening". A keyboard user who pressed Space on the Home mic is no longer on the mic, so Space cannot stop it. With TalkBack, the heading is read aloud while the microphone is open, and the recogniser may transcribe TalkBack's own speech. | 2.4.3, usability | Seen (code); the TalkBack audio pickup is inferred |
| D6 | 1145, 1142 | The mic sets `aria-pressed` and also changes `aria-label` from "Hold to talk" to "Listening. Press again to stop." and changes the visible word. That breaks the APG rule (S10, S19). TalkBack may not announce the label change at all (S24). | 4.1.2 | Seen; TalkBack behaviour from bug report |
| D7 | 1517 | The answer card "Add" button sets `aria-pressed` and also changes its text to "In basket". Same anti-pattern as D6. | 4.1.2 | Seen |
| D8 | 472, 1117 | The "Skip to mic" link targets `#mic`. On Home, `syncMicDock()` hides `#mic-dock` while the hero mic is visible, so the skip link points at a hidden element. | 2.4.1 | Seen |
| D9 | 1488 | Every arrival and every 20-second wait tick re-renders all of `#item-blocks` with `innerHTML`. `keepFocus` (1444-1449) restores DOM focus only. TalkBack's accessibility focus is separate, so it is likely to jump while the user reads a card. | 2.4.3 | Inferred |
| D10 | 1214, 1478, 1836 | `role="status"` and `role="alert"` boxes are inserted with their content already inside via `innerHTML`. Live regions that are created with content are often not announced (S21). The budget alert at 1478 is also recreated on each re-render. | 4.1.3 | Seen (code); announcement inferred |
| D11 | 1299, 1664 | Quantity uses `<output>`. That element is an implicit live region (S16), and it is re-created on each render. It may announce "2" on top of the `announce("Total now ...")` call (1919), or not at all. | 4.1.3 | Inferred |
| D12 | 1508-1521 | The answer card's shop name is a `<span class="who">`, not a heading. Under each item `<h3>` there are 2 to 3 cards, and each card holds 4 buttons (Add, Why this shop?, thumb up, thumb down) that TalkBack users must swipe past before the next shop. Headings navigation cannot jump from shop to shop. | 1.3.1, 2.4.6 | Seen |
| D13 | 572, 1457, 1501, 1512, 1666, 1733, 1760, 2027 | The middle dot "·" separates figures in labels such as "Add all 4 · ₦6,450" and "Pay Oja Fresh · ₦1,900". Whether TalkBack says "middle dot", pauses, or skips it is not verified. "x 2" (1694, 1732) may be read as the letter "x". | 1.3.1, clarity | Seen; speech output not verified |
| D14 | 95, 175 | `.nav a` has a fixed `height: 72px` while its label uses rem. At 200% text, five columns of 72 px on a 360 px screen with labels like "Settings" are likely to clip or overflow. `.count` (158) has a fixed `height: 28px`. | 1.4.4 | Inferred, not rendered |
| D15 | 5, 116-118 | No `<meta name="text-scale">`. On Android Chrome the OS font-size setting is ignored by default (S26), so only the in-app 120%/140% setting applies. That setting stops at 140%, below the 200% of 1.4.4. | 1.4.4 | Seen; Chrome behaviour from snippet |
| D16 | 837-839, 1706-1712 | Checkout asks for name, phone and address once per shop ("Each shop's checkout opens one at a time"). The fields clear on submit, so three parcels mean typing the address three times. `autocomplete` is present, but per S3 browser autofill does not satisfy 3.3.7. Whether separate shop origins count as "the same process" is a judgement call. | 3.3.7 | Seen |
| D17 | 856 | The API key field is `type="password" autocomplete="off"`. This is not a login, so 3.3.8 does not strictly apply. It still discourages password managers, which blind users rely on for long keys. Paste is not blocked, which is good (F109, S5). | 3.3.8 (spirit) | Seen |
| D18 | 136 | `[tabindex="-1"]:focus { outline: none }` hides the ring on focused headings and `<main>`. That is acceptable for non-interactive targets, but a low-vision user loses the visual cue of where the route change landed. | 2.4.7 (advisory) | Seen |
| D19 | 247, 345-346 | Chips and the comparison strip scroll horizontally (`overflow-x: auto`). Each strip item is at least 148 px wide, so it fits in 320 px, and G225 allows this (S9). But nothing on screen shows that more items exist off to the side, and only "Filters" labels the chip group. | 1.4.10 passes; discoverability | Seen |

## 3. Patterns to copy

1. **Scroll-padding equal to the fixed chrome** (S1, S2). Take: `html { scroll-padding-bottom: calc(nav + mic + 16px) }`. Leave: hand-tuned per-screen offsets.
2. **One persistent, pre-existing polite region, batched** (S20, S21, the prototype's own announcer). Take: inject text into `#sr-status`, which exists on page load. Leave: new `role=status` nodes created with content inside.
3. **Fixed toggle names** (S10, S19, S18). Take: the mic stays "Talk" with `aria-pressed` true or false. Leave: changing both the name and the state.
4. **Focus to the new view's heading and update the title** (S29). Take: what the prototype already does for nav routes. Leave: applying it to the mic-triggered route (D5).
5. **Heading-first cards** (S15, and the SIS card guidance found in search). Take: the shop name as a heading inside each answer card, with the price next in DOM order. Leave: whole-card links that wrap the buttons.
6. **Gather the essentials in one place** (S32, S31). Take: the "List (best with a screen reader)" table view, made the default when "I use a screen reader" is on. Leave: making blind users open each card.
7. **Opt in to OS text scaling** (S26). Take: `<meta name="text-scale">` plus rem-only sizes. Leave: relying on it alone. Google's guidance is disputed (S27), so keep the in-app size control.
8. **Paste and password managers always allowed** (S4, S5). Take: for any OTP or key field, allow paste and use `autocomplete="one-time-code"` or no blocking at all. Leave: split-digit OTP boxes.

## 4. Mistakes to avoid

1. Toasts as the only route to Undo or to a result (S14, D3). Persist the message inline next to the changed item.
2. Re-rendering a region the screen reader is reading (D9). Patch only the card that changed.
3. Asking for the same address once per shop (S3, D16). Collect it once and pass it to each shop's checkout only after confirm.
4. Speaking over TalkBack. The `speak()` call already respects the "I use a screen reader" switch (line 1077). The mic flow does not yet keep TalkBack quiet while recording (D5).
5. Fixed px heights on text containers (D14). They clip at 200%.
6. `role="alert"` for non-urgent states. The prototype uses it correctly only for offline and blocked-window (1722, 1836). Keep it that way.
7. Assuming iOS-centred survey numbers describe Nigerian users (S11). Recruit Android testers locally (S35 to S37).

## 5. Recommendations for ShopHere screens

| Screen | Component | Change |
|--------|-----------|--------|
| All | Shell CSS | Add `scroll-padding-bottom` and `scroll-padding-top` sized to the nav, mic and sticky bar (D1). Move toasts above the mic or to the top on phones (D2). |
| All | `<head>` | Add `<meta name="text-scale" content="scale">`. The value is not verified, so check S26 before use. Raise the in-app maximum to 200%. Replace `height: 72px` on `.nav a` with `min-height` and let labels wrap (D14, D15). |
| All | Skip links | Point "Skip to mic" at whichever mic is visible, or keep the dock in the DOM and hide only the hero mic visually (D8). |
| Home and Listening | Mic button | Fixed accessible name "Talk". State goes only in `aria-pressed`. Visible word "Listening" is shown with `aria-hidden`. After start, keep focus on the mic and do not move it to the heading. Play the earcon, then wait about 300 ms before opening the recogniser so TalkBack's speech ends first. The delay length is a guess and needs testing (D5, D6). |
| Listening | "What I heard" | Keep interim text out of live regions (already done). After stop, announce once, then put the text in an editable field. |
| Results | Answer card | Make the shop name an `<h4>`. DOM order: shop, "You pay ₦1,900 with delivery", delivery time, status, then actions. Group thumbs into one "Rate this answer" control placed after Add and Why (D12). |
| Results | Arrivals | Update only the changed card. Never replace `#item-blocks` wholesale (D9). Keep one batched announcement, at most every 2 s. |
| Results | Budget alert | Render the alert box statically. Send its text to `#sr-status` once, when the round ends (D10). |
| Results | Add button | Keep the text "Add" with `aria-pressed`, or change the text to "In basket" with no `aria-pressed`. Do one or the other, not both (D7). |
| Results | Strip and chips | Add a visible "6 shops, swipe for more" count. Label the chip group "Filter answers". |
| Basket | Quantity | Replace `<output>` with a plain `<span>`. Announce "Bread, 2. Total ₦X" through `#sr-status` (D11). |
| Basket | Remove | Show an inline "Removed bread. Undo" row in place of the line. It stays until the next action (D3, D4). |
| Confirm and checkout | Details | Ask for name, phone and address once on ShopHere's device-only form, then prefill each shop's checkout after the explicit confirm (D16). Privacy check needed against trust-and-ux A3. |
| Settings | Key dialog | Drop `autocomplete="off"` from the key field. Keep paste allowed (D17). |
| All | Prices | Write every price as "₦1,900" with no separator glyphs inside accessible names. Put "naira" in words only in the spoken receipt (already done, `words()` line 1012). Replace "·" with a comma or full stop in accessible names, and "x 2" with "2 of" (D13). |
| Phase 6 | Test plan | Test TalkBack and Chrome on a 2 GB RAM Android Go phone at 200% font and 320 px width, with reduced motion and "I use a screen reader" on. Have each item spoken aloud, recorded and checked by a blind Nigerian tester (S35 to S37). |

## 6. Could not verify

- None of the 37 sources were opened. Every page returned HTTP 403 to the fetch tool, and the sandbox had no other network route. Claims rest on search snippets.
- How TalkBack and Google TTS (en-NG voice) read "₦", "·" and "x 2". No source found. Needs a device test.
- Whether Web Speech recognition in Chrome picks up TalkBack's own speech while listening (D5). Not tested.
- Whether TalkBack announces content inserted together with a new `role=status` node on current Chrome Android (D10). Not tested.
- The exact `content` value of `<meta name="text-scale">` and which Chrome versions support it (S26 snippet gave only the tag name).
- Share of TalkBack versus VoiceOver users in Nigeria. No data found.
- Rendering at 200% text and at 320 px width (D14, D19). No browser was available, so this was not rendered.
- The Deque symbol guide (S22) returned an empty snippet, so its content is unknown.
