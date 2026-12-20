# ShopHere: trust, privacy and experience spec

Status: draft for phase 1 and phase 2. Written against `ShopHere - Claude Code project prompt.md` (the brief). Where this file and the brief disagree, the brief wins.

This file is not legal advice. It records design decisions so a trademark or data protection professional can review them before any public launch.

All shops, people, prices and orders in this file are invented. Every screen carries the line **"Demo with invented shops and data."**

---

## Part A. Compliance and ethical AI

### A1. Which laws apply

| Law | Applies? | Why |
|---|---|---|
| Nigeria Data Protection Act 2023 (NDPA), enforced by the Nigeria Data Protection Commission (NDPC) | Yes, primary | Audience and invented shops are in Nigeria. The NDPA covers processing of personal data of people in Nigeria. |
| NDPC General Application and Implementation Directive (GAID, 2025) | Yes, as guidance on how NDPC applies the Act | Check the current version before launch. |
| EU GDPR | Possibly, for EU visitors (for example challenge judges) | We design to GDPR's standard anyway: same principles, same rights. |
| California CCPA/CPRA | Unlikely | Revenue and volume thresholds are not met by a demo. Principles (notice, deletion, no sale of data) are met by design. |
| HIPAA | No | ShopHere collects no health data and is not a US health provider. |

Section references below are to the NDPA as we understand it. **Not verified against the gazetted text from this workspace** (ndpc.gov.ng returned HTTP 403). Check numbers before quoting them publicly.

### A2. What personal data exists, where it lives, and who sees it

| Data | Where it lives | Who receives it | Lawful basis (NDPA s.25) |
|---|---|---|---|
| Spoken audio | Never stored by ShopHere | The browser's speech service. In Chrome this is Google's server; in Safari, Apple's. Must be disclosed before first mic use. | Consent (s.26), given by pressing the mic after the one-time notice |
| Transcript text ("what I heard") | On the device (IndexedDB), activity log | The shopper's chosen AI provider, if a key is set | Consent |
| Shopping list items | On the device | Each shop the shopper approved, as a request of 140 characters or fewer | Contract (pre-contract steps the shopper asked for) |
| Name, phone, address | Typed only inside the shop's own checkout window, after confirm | That one shop only | Contract |
| Payment details | Never touched by ShopHere. Demo shops show "Nothing is charged." | The shop's checkout (demo only) | Contract |
| API key | sessionStorage by default; localStorage only if the shopper ticks "Remember on this device" | Sent from the browser straight to the provider's endpoint. No ShopHere server exists in the path. | Not personal data of others; shopper's own credential |
| Preferences, corrections, feedback weights | On the device | No one | Consent (shopper turns personalization on) |

Voice is not used to identify the speaker, so it is not treated as biometric data. If speaker recognition is ever added, it becomes sensitive data (s.30) and needs explicit consent and a DPIA. That is out of scope.

Cross-border transfer (s.41 onward): speech services and AI providers sit outside Nigeria. The mic notice and key dialog say so in plain words: "Your voice goes to Google to be turned into text. Google's servers may be outside Nigeria."

### A3. Principles and how the design meets them

| Principle | Design rule | Where the shopper sees it |
|---|---|---|
| Data minimisation (s.24) | Shop requests carry item, quantity, size, area (for example "Surulere"), and delivery window only. Never name, phone, street address, card number, or the list of other shops asked. Hard limit 140 characters, enforced in code before send. | Consent sheet shows the exact text each shop gets. |
| Purpose limitation | Data collected to find items is used only to find items. No ads, no profiling outside the device. | Privacy page, 6 short lines. |
| Consent (s.26) | Consent is per action, specific, and as easy to withdraw as to give. First mic use shows the speech notice. First shop enquiry shows the consent sheet. "Ask without confirming each time" is off by default. | Consent sheet; Settings > Asking shops. |
| Transparency (s.27) | Plain-language privacy notice, readable aloud, under 200 words. | Footer link "Your data", Settings. |
| Storage limitation | Everything is on the device. Activity log entries delete themselves after 30 days. Transcripts can be switched off ("Don't keep what I said"). | Settings > Your data. |
| Right to erase (s.34 onward) | One button: **Clear my data**. It removes lists, usuals, preferences, corrections, feedback, activity log and stored key, then reloads. Confirm dialog lists exactly what goes. | Settings > Your data. |
| Right of access / portability | "Download my data" saves one JSON file from the device. | Settings > Your data. |
| Security (s.39) | Content Security Policy, no third-party scripts, self-hosted fonts, no analytics. Keys never in repo, files, logs or chat. | SECURITY.md. |
| Breach notification (s.40, 72 hours) | With no server-side personal data, the main breach risk is a compromised deploy. SECURITY.md names a contact and the steps. | SECURITY.md. |
| DPIA (s.28) | A short DPIA is advisable before public launch because the product uses AI agents and voice. Not needed for the demo. | Open question. |

Registration with NDPC as a data controller "of major importance" is unlikely to apply to a demo. Re-check if ShopHere goes live with real shops.

### A4. Explainability: `explain_choice`

Every pick on the Results and Confirm screens has a "Why this shop?" button. It calls `website_explain_choice` and shows plain words, no scores.

Template, filled from the actual comparison data (never free text from the model alone):

> I picked **Oja Fresh** for tomatoes. It costs **₦1,900 with delivery**, ₦100 less than Iya Basira Provisions, and it can deliver by **4 pm**, before your 5 pm limit. Tunde Stores had none today. Your past feedback did not change this pick.

Rules:
- Name the price with delivery, the runner-up and the gap, the deadline check, and any shop excluded and why.
- Say whether personal feedback changed the order ("You liked Oja Fresh before, so I put it first. Iya Basira is ₦40 cheaper.").
- If the model's wording disagrees with the data, show the data-driven template.

### A5. The audit trail: "What was shared, with whom, why"

One log, stored on the device, shown in three places: the "What was shared" panel, the Orders timeline, and the Judge view.

| Field | Example |
|---|---|
| Time | 14:10:32 |
| With whom | Oja Fresh (oja-fresh.pages.dev agent) |
| What was sent, exact text | `Need: tomatoes 1kg. Area: Surulere. Deliver before 17:00 today. Price and stock?` (79 chars) |
| Why | You asked for tomatoes and agreed to ask this shop |
| What came back | `Tomatoes 1kg ₦1,700. Delivery ₦200. Can deliver 16:00.` |
| Guard result | Passed / Blocked as unsafe (reason) / No answer in 120 s |
| Never sent | Name, phone, address, card, other shops asked (fixed line, always shown) |

### A6. Fairness between shops

| Rule | Detail |
|---|---|
| Same question to every shop | Each approved shop gets the identical request text. |
| No speed advantage | Shops are asked in a random order. Answer speed does not affect rank, as long as it is inside 120 seconds. |
| Ranking order, shown openly | 1. Has the item in the size asked. 2. Meets the shopper's deadline. 3. Lowest total price including delivery. 4. Shorter delivery time. 5. Ties rotate daily. |
| Personal feedback is bounded | Feedback can move a shop up by at most one place, and only over a shop that is less than 5% cheaper. The explanation says when this happened. |
| No paid placement | None in the demo. If ever added, it must be labelled "Paid" on the card and never change the "Best price" call-out. |
| Closed network | Only the listed shops are asked (`peer_policy` closed). The shop list is visible on Home ("Shops in this demo"). |
| Badges are earned by data | "Best price" is computed. No "Verified" badge, because no verification exists. |

---

## Part B. Personalization and adaptive learning

No model training, no fine-tuning, no RLHF, no server profile. Everything below is plain data in IndexedDB on the shopper's device, visible and resettable in Settings > What ShopHere remembers.

| Memory | How it is learned | How it is used | Shopper control |
|---|---|---|---|
| Your usual | Items bought 2 or more times in 30 days | "Your usual" card on Home; one tap adds all | Edit list, remove items, turn off |
| Preferred shops | Shops chosen 3 or more times, or starred | Tie-break only (rule in A6) | Unstar, reset |
| Budget default | Last budget said or typed ("under ₦6,000") | Prefilled in the budget chip; never applied silently | Edit, clear |
| Voice speed | Settings slider: Slow / Normal / Fast (rate 0.8 / 1.0 / 1.2) | Read-back and spoken answers | Change any time |
| Language | English or Nigerian Pidgin for spoken and on-screen agent replies | Agent reply style; recognizer stays `en-NG` | Segmented control |
| Correction memory | When the shopper edits a mis-heard word in the list, store the pair | Applied to later transcripts before anything is sent; the change is shown | List of pairs, delete each, delete all |
| Answer feedback | Thumbs up / down on each shop answer card | Adjusts that shop's weight by +1 or -1, capped at +3 / -3, bounded by A6 | Table of weights, reset each, reset all |

Correction memory examples (invented, typical of Nigerian market speech):

| Heard | Meant | Shown as |
|---|---|---|
| gary | garri | "Changed 'gary' to 'garri' (your correction)" |
| offer the rice | ofada rice | same pattern |
| tatty shay | tatashe | same pattern |
| one congo of rice | rice, 1 congo (about 1.5 kg) | unit note shown |

Rules:
- A correction is never applied to a price, quantity or confirm phrase. Only to item names.
- Thumbs feedback never reaches shops.
- Personalization has one master switch. Off means the app behaves the same for everyone.

---

## Part C. UI redesign

### C1. Review of the existing "Shop by Ear" prototype

Source: `Shop_by_Ear_screens_small.html`, 12 frames, all at 1280 px or 720 px wide. Palette found: ink `#1B1712`, paper `#F7F2E8`, persimmon `#B4400F`, market yellow `#FFD23F`, deep blue `#1D3F72`, error `#A3201B`, shop brown `#7B4513`. Fonts: Ojuju (display), Atkinson Hyperlegible Next (body), Atkinson Hyperlegible Mono (prices), loaded from Google Fonts CDN. React from jsDelivr. No green, teal or purple found in any hex value.

| Screen | Keep | Change |
|---|---|---|
| Home | Dark "What do you need today?" talk panel with big Hold to talk; three-step explainer; "Your usual" with one-tap add (₦6,450 for 4 items); deals with "was" price and stock left; departments; shops near you | Demo strip says "Demo shops with invented stock"; must be the exact required line. Remove "Verified stall" (nothing verifies it). No 360 px layout. |
| Listening | One big column; "What I heard so far"; "I'm done" and "Start again" | Interim text is `aria-live="polite"` and will flood a screen reader. Items should appear as a list while speaking, not only a sentence. Level bars must be static under reduced motion. |
| Shop consent | Exact text the shop will see; "Not your name, not your address, not the other shops you asked"; Skip this shop | One modal per shop (3 in a row) causes fatigue. "Mama Ngozi Bakery wants your list" reverses who is asking. Replace with one sheet listing all shops with a toggle each. |
| Results | Shelves grouped by list item; "Best price" vs "Also here"; list view labelled "best with a screen reader"; "No shop has palm oil. I did not swap it for anything." | Answers do not arrive live. Chips use the "✕" glyph and buttons use "✓"; both can render as emoji on Android. Replace with SVG icons plus words. |
| Product page | Compare-every-shop table with "You pay" total; "Ask the stall" voice Q&A | Q&A moves into the "Ask a shop one question" sheet. |
| Basket | One parcel per shop; each shop's own checkout; "1 of 2 shops paid" | Price mismatch: Oja Fresh line shows ₦1,800, its pay button shows ₦1,500, summary applies −₦300 again. Each parcel must show line total, voucher, delivery and "You pay" for that shop. |
| Shop checkout window (x2) | Shop's own name and colour first; large form; "Demo shop. Nothing is charged." | Keep as the only place a name is typed. Add the demo line. |
| Orders, what I did | Per-parcel tracker; "What I heard"; numbered "What I did" steps; "Read this out loud" | Becomes the activity timeline with "shared with" entries and guard results. Rider "Tunde" clashes with shop "Tunde Stores"; rename rider. |
| Settings | Text size with live sample; "Read results out loud" with screen reader note; "kept on this phone only" | Remove "Hold the space bar to talk" (global shortcut clashes with screen readers and typing). Add key dialog, language, voice speed, personal data controls. |
| Mic not supported | Clear note, "Everything else works the same" | Put a text box for the list right in the panel instead of pointing to the header search. |
| Checkout window blocked | `role="alert"`, "Your basket is safe", "Open in this tab instead" | Keep. Add the shop name in the heading and the steps for Chrome on Android. |

### C2. Three visual directions

All three: Atkinson Hyperlegible Next for body and UI, Atkinson Hyperlegible Mono for prices and times, both self-hosted (SIL OFL, Google Fonts). Contrast ratios computed with the WCAG 2.x formula.

**Direction 1: Market Ledger** (evolution of Shop by Ear)
- Feel: warm paper, ink, printed-receipt weight. Familiar to anyone who saw Shop by Ear.
- Display: **Young Serif** (OFL). Friendly, heavy, readable at 28 px and up.

| Role | Hex | Pair | Ratio |
|---|---|---|---|
| Ink on paper | `#1B1712` on `#F7F2E8` | text | 15.98 |
| White on persimmon (mic) | `#FFFFFF` on `#B4400F` | button text | 5.71 |
| Ink on yellow | `#1B1712` on `#FFD23F` | badge | 12.35 |
| White on deep blue | `#FFFFFF` on `#1D3F72` | header | 10.47 |
| Muted on paper | `#4A4238` on `#F7F2E8` | secondary text | 8.85 |

**Direction 2: Adire Blue** (chosen)
- Feel: indigo-dyed cloth blue (adire, hue 217, clearly blue), warm off-white, one hot persimmon for the mic, market yellow kept for focus and deals. Calm and bank-like trust without copying any bank.
- Display: **Ojuju** (OFL, Google Fonts), by Nigerian type designer Chisaokwu Joboson (attribution to verify). Distinctive, local, bold at 800.

| Role | Hex | Pair | Ratio |
|---|---|---|---|
| Ink text on paper | `#14213D` on `#F6F3EC` | body text | 14.41 |
| Ink on white surface | `#14213D` on `#FFFFFF` | card text | 15.97 |
| White on Adire blue | `#FFFFFF` on `#1B3A6B` | primary button, header | 11.27 |
| Adire blue on paper | `#1B3A6B` on `#F6F3EC` | links, headings | 10.17 |
| White on persimmon | `#FFFFFF` on `#B23A0E` | mic button | 5.99 |
| Persimmon on paper | `#B23A0E` on `#F6F3EC` | mic icon outline, control | 5.41 |
| Ink on yellow | `#14213D` on `#FFC72C` | deal tag, focus halo | 10.24 |
| Yellow on ink | `#FFC72C` on `#14213D` | focus ring on dark | 10.24 |
| Muted text on paper | `#4B5468` on `#F6F3EC` | secondary text, input borders | 6.85 |
| Error on white | `#A1261D` on `#FFFFFF` | error text and border | 7.47 |
| Warning text on tint | `#6B4A00` on `#FFF4D1` | warning badge | 7.34 |
| Info text on tint | `#1B3A6B` on `#E6EDF7` | info badge | 9.56 |

**Direction 3: Night Market**
- Feel: dark by default, amber and coral like lamps on evening stalls. Strong for low vision users who prefer dark; heavier on OLED battery savings.
- Display: **Bricolage Grotesque** (OFL).

| Role | Hex | Pair | Ratio |
|---|---|---|---|
| Text on night | `#F5EFE6` on `#14110F` | body | 16.45 |
| Amber on night | `#FFB000` on `#14110F` | accent text | 10.26 |
| Night on coral | `#14110F` on `#FF8A65` | mic button | 8.13 |
| Muted on night | `#B8AFA3` on `#14110F` | secondary | 8.68 |

**Pick: Direction 2, Adire Blue.** Reasons:
1. New enough to read as ShopHere, not Shop by Ear, while keeping the persimmon mic and yellow focus that tested well in the prototype.
2. Blue carries trust for payments and does not collide with Jumia orange or Konga magenta.
3. Light theme is easier in Lagos daylight on low-end screens; Night Market becomes the dark theme later using the same tokens.
4. Ojuju gives a local, recognisable display voice; Atkinson keeps body text maximally legible.

Font notes: confirm the ₦ sign (U+20A6) renders in all three faces; if Ojuju lacks it, set prices in Atkinson Hyperlegible Mono only (already the plan). Subset to Latin + Latin Extended, `font-display: swap`, total font weight target under 90 KB.

### C3. Design tokens

```css
:root {
  /* Colour: Adire Blue. No green, teal or purple. No gradients. */
  --c-paper:        #F6F3EC; /* page background */
  --c-surface:      #FFFFFF; /* cards, sheets */
  --c-surface-2:    #EFEAE0; /* quiet panels, table stripes */
  --c-ink:          #14213D; /* text, strong borders  14.41:1 on paper */
  --c-ink-2:        #4B5468; /* secondary text, input borders  6.85:1 */
  --c-line:         #C9C2B4; /* decorative dividers only, never a control edge */
  --c-primary:      #1B3A6B; /* Adire blue: primary buttons, header  11.27:1 with white */
  --c-on-primary:   #FFFFFF;
  --c-mic:          #B23A0E; /* persimmon: mic and only the mic  5.99:1 with white */
  --c-on-mic:       #FFFFFF;
  --c-highlight:    #FFC72C; /* deals, best-price tag, focus halo */
  --c-on-highlight: #14213D;
  --c-info-bg:      #E6EDF7; --c-info-fg:    #1B3A6B;
  --c-warn-bg:      #FFF4D1; --c-warn-fg:    #6B4A00;
  --c-error-bg:     #FBE9E6; --c-error-fg:   #A1261D;
  --c-done-bg:      #1B3A6B; --c-done-fg:    #FFFFFF; /* "done" is blue + check icon, not green */
  --c-scrim:        rgba(20, 33, 61, 0.72); /* flat scrim, no blur */

  /* Shop accents (each shop's own site colour, always shown next to its name) */
  --shop-mama-ngozi: #7B4513; /* 7.77:1 with white */
  --shop-oja-fresh:  #9A3412; /* 7.31 */
  --shop-tunde:      #2B4C7E; /* 8.61 */
  --shop-iya-basira: #7A1F2B; /* 10.20, hue 352 = red */
  --shop-alhaji-musa:#8A5A00; /* 5.93 */
  --shop-emeka:      #3D3A36; /* 11.31 */

  /* Type */
  --font-display: "Ojuju", "Atkinson Hyperlegible Next", sans-serif;
  --font-body:    "Atkinson Hyperlegible Next", "Atkinson Hyperlegible", Verdana, sans-serif;
  --font-mono:    "Atkinson Hyperlegible Mono", ui-monospace, monospace;
  --fs-sm:   1rem;     /* 16px: smallest text anywhere */
  --fs-base: 1.125rem; /* 18px body */
  --fs-md:   1.25rem;  /* 20px */
  --fs-lg:   1.5rem;   /* 24px: card titles */
  --fs-xl:   1.875rem; /* 30px: screen titles on 360 px */
  --fs-2xl:  2.25rem;  /* 36px */
  --fs-3xl:  2.75rem;  /* 44px: desktop hero */
  --lh-tight: 1.15; --lh-body: 1.5;
  --fw-regular: 400; --fw-bold: 700; --fw-heavy: 800;

  /* Space (4 px base) */
  --s-1: 4px; --s-2: 8px; --s-3: 12px; --s-4: 16px;
  --s-5: 24px; --s-6: 32px; --s-7: 48px; --s-8: 64px;

  /* Size */
  --tap-min: 48px;  /* every control */
  --tap-lg:  56px;  /* primary actions */
  --mic-size: 72px; /* persistent mic */

  /* Radius */
  --r-sm: 6px; --r-md: 10px; --r-lg: 16px; --r-pill: 999px;

  /* Borders and elevation: hard offset shadows, zero blur */
  --bw-1: 2px; --bw-2: 3px; --bw-3: 4px;
  --elev-0: none;
  --elev-1: 0 2px 0 0 var(--c-ink);
  --elev-2: 0 4px 0 0 var(--c-ink);
  --elev-sheet: 0 -4px 0 0 var(--c-ink);

  /* Focus: ink inner + yellow outer, visible on light and dark */
  --focus-ring: 0 0 0 3px var(--c-ink), 0 0 0 7px var(--c-highlight);

  /* Motion */
  --dur-fast: 120ms; --dur-base: 200ms;
}
@media (prefers-reduced-motion: reduce) { :root { --dur-fast: 0ms; --dur-base: 0ms; } }
:focus-visible { outline: 3px solid var(--c-ink); outline-offset: 2px; box-shadow: var(--focus-ring); }
```

Breakpoints: base 360 px; `min-width: 600px` tablet (two columns where useful); `min-width: 1024px` desktop (sidebar shell). Text size setting multiplies root font size: Large 100%, Larger 120%, Largest 140%; layouts must reflow at 140% on 360 px without horizontal scroll.

### C4. Shell

| Width | Shell |
|---|---|
| 360 px | Demo strip (top, 40 px, ink on yellow). App bar: wordmark "ShopHere", basket with count. Search field full width. Content. Bottom nav: Home, Shops, Basket, Orders, Settings (5 x 72 px, icon + word). Persistent mic docked bottom-right above the nav, 72 px. |
| 600 to 1023 px | Same, content in two columns where the screen says so. Mic stays bottom-right. |
| 1024 px and up | Demo strip. Header: wordmark, search with mic button attached, Judge view switch, basket. Left sidebar 240 px with the same five destinations plus "Shops in this demo". Mic also floats bottom-right. |

The wordmark comes from one config value (`APP_NAME`) so a rename is a one-line change. The demo strip reads exactly "Demo with invented shops and data." and is a landmark-free `<p>` at the top of `<body>`, before the skip link target.

### C5. Components

| Component | Purpose and anatomy | States | ARIA and keyboard |
|---|---|---|---|
| Persistent mic | 72 px persimmon circle, mic icon, label "Hold to talk" under it (or "Tap to talk" in tap mode) | idle, listening (ink ring + "Listening" word), processing, disabled (mic not supported: icon with slash, word "No mic") | `<button aria-pressed>`; name "Hold to talk". Space/Enter toggles start/stop when focused; no global shortcut. Earcon on start and stop. Setting "Tap to start, tap to stop" for screen reader and motor users. |
| "What I heard" line | One large box, 24 px text, final words in ink, interim words in `--c-ink-2` | empty, interim, final, edited | Interim text not live. On final result one polite announcement: "Heard: two loaves of bread, ...". Box is editable text field after listening ends. |
| List that builds itself | Rows appear as items are recognised: name, quantity stepper, size, remove | new row (2 px blue left bar for 2 s, static under reduced motion), corrected (note "Changed 'gary' to 'garri'"), unknown size ("Which size?") | `<ul>`; each row a group named by item. Row additions batched into one polite message "3 items in your list". |
| Live comparison strip | One row per list item; under it, one answer card per shop that arrives in arrival order, then sorts by rank when all are in | waiting ("Asking..."), answered, best price, no stock, no answer, blocked as unsafe | Region `aria-busy` while asking. Polite updates at most every 2 s ("Oja Fresh answered: tomatoes ₦1,700"). Final: "All 5 shops answered or timed out. Best total ₦5,800." |
| Best-price call-out | Yellow tag "Best price" + total with delivery in Mono | computed only | Text, not colour, carries meaning. |
| Answer card | Shop swatch + name, price, delivery fee, delivery time, "You pay", Add, "Why this shop?", thumbs up/down | default, in basket, chosen | Thumbs are buttons with `aria-pressed`, names "Good answer from Oja Fresh". |
| Confirm card | Per-shop summary, grand total, deadline, "Hear it" read-back, Place order, Change | idle, reading, heard "yes", heard something else | Heading receives focus on open. Voice confirm needs the phrase "place order"; anything else shows "I heard 'X'. Nothing was ordered." |
| Status badge | Icon + word, never colour alone | Asking, Answered, Best price, No stock, No answer, Blocked as unsafe, Paid, Not paid yet, On the way, Delivered | Icon `aria-hidden`; word is the name. |
| Stepper | Ordered, Packed, On the way, Delivered | done (filled blue + check), current (ink border + bold), next (outline) | `<ol>`; current step `aria-current="step"`. |
| Activity timeline | Time, actor (You / ShopHere / shop name), one-line action, expandable "What was shared" | normal, blocked, timeout | `<ol>` with `<time>`; expanders are `<details>`. |
| Consent sheet | Bottom sheet (360) / modal (desktop): list of shops each with toggle, exact request text with character count, "Never sent" line, Ask selected shops, Cancel | first time, remembered | `<dialog>` with `aria-labelledby`; focus to heading; Escape cancels; focus returns to mic. |
| Toast | One line, bottom, above nav, 6 s minimum, Undo where relevant | info, done | `role="status"`. Never the only route to an action. |
| Alert | Bordered block in page flow | error, warning, info | `role="alert"` only for blocking problems (offline, window blocked); otherwise `role="status"`. |
| Empty state | Line drawing, one sentence, one action | basket empty, no orders, no results | Heading + paragraph + button. |
| Description list | Order details: shop, items, delivery, voucher, you pay, ref | - | `<dl>`. |
| Segmented control | Demo states (Judge view), text size, language, voice speed | selected, unselected | `role="radiogroup"` of `role="radio"`, arrow keys move. |
| Filter chips | "Cheaper", "Closer", "Delivers today", "Before 5 pm", "Under ₦6,000" | on (blue fill + check icon + word), off | `<button aria-pressed>`; spoken "cheaper" toggles the same chip. Remove uses an X SVG, not a glyph. |
| Ask a shop one question sheet | Shop name, text field + mic, 140-char counter, Send, previous Q and A | sending, answered, no answer, blocked | `<dialog>`; counter `aria-live="polite"` at 20 chars left. |
| Judge view switch | Labelled switch "View as: Shopper / Shop owner" | shopper, shop owner | Segmented control. Shop owner view shows what that shop's agent received and sent. |
| What was shared panel | Per shop: request text, time, why, reply, guard result, "Never sent" line | - | `<section aria-labelledby>`; one `<details>` per shop. |
| Key dialog | Provider base URL, model, API key (password field), "Keep for this tab only" (default) or "Remember on this device", Test, Save, Remove key, "Use demo mode instead" | empty, testing, works, failed | `<dialog>`; key field `autocomplete="off"`, `spellcheck="false"`; errors linked with `aria-describedby`. |

Icons: one stroke set, 2 px stroke, 24 px grid, all `aria-hidden="true"`. No ✓ or ✕ characters, no emoji.

### C6. Demo cast

| Shop | Area | Sells | Accent |
|---|---|---|---|
| Mama Ngozi Bakery | Surulere | Bread, agege bread, buns, chin chin | `#7B4513` |
| Oja Fresh | Yaba market | Tomatoes, pepper, tatashe, onions, yam, eggs | `#9A3412` |
| Tunde Stores | Mushin | Rice, oil, tins, noodles, soap | `#2B4C7E` |
| Iya Basira Provisions | Ikeja | Palm oil, garri, beans, seasoning, drinks | `#7A1F2B` |
| Alhaji Musa Grains | Agege | Ofada rice, beans, garri, millet, by congo or bag | `#8A5A00` |
| Emeka Cold Room | Ojota | Frozen chicken, titus fish, turkey | `#3D3A36` |

Shopper: "Adaeze", Surulere. Rider: "Musa B." (not "Tunde"). All invented.

Worked example. Shopper says: "two loaves of bread, a kilo of tomatoes and palm oil, under ₦6,000, delivered before 5."

| Item | Shop | Price | Delivery | You pay | Status |
|---|---|---|---|---|---|
| Bread, 2 loaves | Mama Ngozi Bakery | ₦1,100 each | Free, by 3 pm | ₦2,200 | Best price |
| Bread, 2 loaves | Tunde Stores | ₦1,250 each | ₦300, tomorrow | ₦2,800 | Misses 5 pm |
| Tomatoes, 1 kg | Oja Fresh | ₦1,700 | ₦200, by 4 pm | ₦1,900 | Best price |
| Tomatoes, 1 kg | Iya Basira Provisions | ₦2,000 | Free, by 2 pm | ₦2,000 | Answered |
| Tomatoes, 1 kg | Tunde Stores | - | - | - | No stock |
| Palm oil, 1 litre | Iya Basira Provisions | ₦2,600 | ₦300, by 2 pm | ₦2,900 | Best price |
| Palm oil, 1 litre | Alhaji Musa Grains | - | - | - | Blocked as unsafe |
| Any | Emeka Cold Room | - | - | - | No answer in 120 s |

Total ₦7,000, which is ₦1,000 over budget. The agent says so and offers: "Smaller palm oil (50 cl, ₦1,400 at Iya Basira) brings you to ₦5,800." It never swaps silently. Other demo prices: local rice 5 kg ₦8,900; ofada rice 1 kg ₦2,800; garri 1 kg ₦1,300; eggs crate of 30 ₦5,200; frozen chicken 1 kg ₦5,500; titus fish 1 kg ₦6,000; onions 1 kg ₦1,150.

### C7. Screens

Each screen: demo strip first, skip link "Skip to main content", then shell. Focus order follows visual order; the floating mic comes after main content in DOM order and is also reachable from the skip menu ("Skip to mic").

**1. Home**
- 360 px, top to bottom: demo strip; app bar; search "Search or hold the mic"; talk panel (ink background, Ojuju 30 px "What do you need today?", mic 72 px inline, example sentence, 3-step explainer: "You say your list", "ShopHere asks the shops you allow", "You choose and confirm"); "Your usual" card (4 items, "Add all 4 · ₦6,450"); Market Day deals (2-column cards, 160 px wide); departments (6 tiles); "Shops in this demo" (6 rows with accent swatch); ranking rules link "How we rank shops"; bottom nav.
- Tablet: talk panel and "Your usual" side by side. Desktop: sidebar shell, deals 4 across.
- ARIA: one `<h1>` ("What do you need today?"); sections `aria-labelledby`; deal card link name reads "Local rice, 5 kg, ₦8,900 at Tunde Stores, was ₦10,500, 12 bags left".

**2. Listening (live)**
- Full screen sheet over Home. Title "I'm listening". Large "What I heard" line. Below it the list that builds itself. Static level bar (decorative). Buttons: "I'm done" (primary, 56 px), "Start again", "Type instead".
- Language note: "Speaking English or Pidgin is fine."
- After release: list becomes editable; button "Ask shops" opens the consent sheet.
- ARIA: focus to `<h1>` on open; earcon on start; interim text not live; one polite announcement on final; Escape stops listening and keeps what was heard.

**3. Consent sheet (before asking)**
- Title "Ask these shops?". For each shop: swatch, name, area, toggle (on by default for shops that sell the item category). Box: "Each shop gets only this:" + exact text + "79 of 140 characters". Fixed line: "Never sent: your name, phone, address, card, or which other shops you asked." Buttons: "Ask 6 shops", "Cancel". Checkbox (off by default): "Next time, ask without showing this".
- First time only, above it: speech notice ("Your voice goes to your browser's speech service, for Chrome that is Google, to be turned into text. ShopHere does not keep the audio.").

**4. Results with comparison strip**
- Header: "Your list · 3 items · asking 6 shops". Budget line: "Budget ₦6,000 · current best ₦7,000 · ₦1,000 over" (warning badge) with the 50 cl suggestion.
- Filter chips row (horizontal scroll on 360, wraps on tablet): Cheaper, Closer, Delivers today, Before 5 pm, Under ₦6,000.
- One block per item. Each block: item name, stepper for quantity, then answer cards dropping in. While waiting, a placeholder row per shop reads "Asking Oja Fresh..." (no shimmer animation). When done, cards sort by the A6 rules; best card first with yellow "Best price" tag.
- Shop-level states inline: No stock, No answer, Blocked as unsafe (see C8).
- View toggle: Cards / List (list labelled "best with a screen reader").
- Sticky bottom bar (above nav): "3 items · ₦7,000 with delivery · Go to basket".
- Desktop: item blocks in a left column 2/3, "What was shared" panel 1/3 on the right.
- ARIA: region "Shop answers" with `aria-busy` while asking; throttled polite updates; each "Why this shop?" opens explain_choice in a sheet with focus to its heading.

**5. Basket split by shop**
- Title "Basket". Line: "4 items from 3 shops. Each shop delivers its own parcel and has its own checkout."
- One parcel card per shop: header with swatch + name + status badge (Not paid yet / Paid); rows with quantity stepper (48 px buttons), price; per-parcel description list: Items, Delivery, Voucher, **You pay**; button "Pay Mama Ngozi Bakery · ₦2,200".
- Summary (bottom on 360, right column on desktop): "0 of 3 shops paid" stepper bar, grand total, "Confirm order" primary button leading to screen 6.
- ARIA: each parcel `<section aria-label="Mama Ngozi Bakery parcel">`; quantity buttons named "One less bread", "One more bread"; total updates via polite status "Total now ₦5,800".

**6. Confirm + spoken receipt read-back**
- Title "Check your order". Confirm card per shop: items, You pay, delivery time. Grand total in 36 px Mono.
- "Hear it" button reads: "Three shops. Mama Ngozi Bakery: two loaves of bread, two thousand two hundred naira, free delivery by three pm. Oja Fresh: one kilo of tomatoes, one thousand nine hundred naira with delivery, by four pm. Iya Basira Provisions: palm oil, fifty centilitres, one thousand seven hundred naira with delivery, by two pm. Total five thousand eight hundred naira. Say 'place order' or tap Place order." Rate from voice speed setting.
- "What I heard" line shows any spoken reply. Only "place order" (or Pidgin "make you order am", pending review) triggers. Then each shop's checkout window opens one at a time; the shopper types name and address there.
- Buttons: "Place order" (primary 56 px), "Change something".
- ARIA: focus to `<h1>`; read-back uses speechSynthesis and is skipped automatically if the shopper's screen reader setting says "I use a screen reader" (the visible text is the same); result of voice confirm announced politely.

**7. Orders / what the agent did**
- Top: ink panel "3 orders placed · 14:21" and "Arrives today by 4 pm. Pay ₦5,800 in total." with "Read this out loud".
- Per-parcel card: shop, ref (MNB-2207), stepper, now-line ("On the way. Rider Musa B., about 25 minutes.").
- "What I heard": final transcript, with corrections marked.
- Timeline "What ShopHere did": split list into 3 items; applied your correction 'gary' to 'garri' (if any); asked 6 shops (you agreed); Alhaji Musa Grains reply blocked as unsafe; Emeka Cold Room did not answer in 120 s; picked cheapest per item; you placed 3 orders. Each entry expands to "What was shared".
- Actions: "Start a new list", "Save as 'Saturday market'".
- ARIA: timeline `<ol>`; expand buttons via `<details><summary>`.

**8. Settings, key dialog, personal data controls**
- Groups, each with an `<h2>`: Reading and text (text size segmented, "Read results out loud", voice speed); Talking (hold or tap mode, language English / Pidgin); Asking shops ("Ask without confirming each time", off); AI key (status line "Demo mode, no key" or "Using your key with api.example-provider.com", buttons "Add key", "Remove key"); What ShopHere remembers (table: Your usual 4 items, Preferred shops 2, Budget ₦6,000, Corrections 3, Shop feedback 5, Activity log 12 entries; each row "See" and "Reset"); Your data ("Don't keep what I said", "Download my data", **Clear my data**).
- Key dialog text: "Your key goes from this browser straight to your provider. It never passes through ShopHere. Keep for this tab only (recommended) / Remember on this device." Test button result: "Works" or "Could not connect: 401, check the key".
- Clear my data confirm: list of what goes, buttons "Clear everything" (error colour) and "Keep my data". After: toast "Your data is cleared."

### C8. States

| State | Trigger | What shows (copy) | Actions | ARIA |
|---|---|---|---|---|
| Listening | Mic pressed | "I'm listening. Let go when you finish." Mic shows ink ring and the word "Listening". | I'm done, Start again, Type instead | Earcon; heading focus |
| Not heard | No speech for 8 s or empty result | "I didn't hear anything. Try again closer to the phone, or type your list." | Try again, Type instead | `role="status"` |
| Wrong-heard | Shopper edits a row or says "no" | Row becomes a text field; after edit: "Changed 'gary' to 'garri'. I'll remember this on this phone." | Undo, Don't remember | polite status |
| No stock | Shop says item not available | Card: badge "No stock" + "Tunde Stores has no tomatoes today." If no shop has it: "No shop has palm oil. I did not swap it for anything." | Search "red oil", Tell me when it's back | in strip summary |
| Shop did not answer | 120 s timeout | Badge "No answer" + "Emeka Cold Room did not answer in 2 minutes. This is a connection problem, not a no." | Ask again | polite |
| Blocked as unsafe | Injection guard rejects reply | Badge "Blocked as unsafe" (shield icon) + "Alhaji Musa Grains sent a reply that tried to give orders, so I did not use it. Nothing was paid or shared." | See what they sent (Judge view), Ask again | polite; detail in shared log |
| Mic not supported | No `SpeechRecognition` | Mic shows slash and "No mic". Talk panel: "This browser can't listen. Type your list here. Everything else works the same." with a text box and "Find it" button. | Type list | `role="note"`; mic button `aria-disabled="true"` with description |
| Mic permission denied | Permission error | "ShopHere can't use the mic. Allow it in your browser settings, or type your list." | Show me how, Type instead | `role="alert"` once |
| Offline | `navigator.onLine` false or fetch fails | Alert at top of main: "You're offline. Your basket and lists are saved on this phone. Shops can't be asked until you're back online." Ask buttons disabled with reason. | Try again | `role="alert"` once; polite "Back online" |
| Payment window blocked | `window.open` returns null | "Oja Fresh's checkout window was blocked. Your basket is safe. In Chrome on Android: tap the address bar menu, then allow pop-ups." | Try again, Open in this tab instead | `role="alert"`, focus moves to the alert heading |
| Over budget | Best total > budget | Warning badge "₦1,000 over your ₦6,000" + one suggestion | Use suggestion, Keep as is | polite |
| Empty basket | No items | "Your basket is empty. Say what you need, or start with your usual." | Hold to talk, Add your usual | - |

Demo segmented control (Judge view) lets judges force each state: Normal, Not heard, Wrong-heard, No stock, No answer, Blocked, No mic, Offline, Window blocked.

### C9. Accessibility checks to run

| Check | Tool or method |
|---|---|
| Contrast of every token pair | Script on tokens; axe |
| 48 px targets, 360 px reflow at 140% text, no horizontal scroll | Chrome device mode 360 x 740 |
| Focus visible on every control, on light and dark panels | Keyboard walk |
| Full purchase with keyboard only and with no mic | Manual script |
| TalkBack on Android Chrome; VoiceOver on iOS Safari; NVDA on Firefox | Manual script per screen |
| Live regions do not chatter (no more than 1 message per 2 s while asking) | Screen reader log |
| Reduced motion removes all transitions | OS setting |
| Page weight under 150 KB before images | Lighthouse, network panel on "Slow 4G" |
| Demo line present on every page | Grep in build + conformance |

---

## Open questions

1. NDPA section numbers and the current GAID text: not verified from this workspace (NDPC site returned 403). Please check, or let a data protection adviser confirm.
2. Is a short DPIA wanted before the challenge video, or only before a real launch?
3. Ojuju designer attribution and ₦ glyph coverage in Ojuju and Atkinson Hyperlegible Next: not verified.
4. Pidgin copy ("make you order am" as a confirm phrase, and other replies) needs review by a native Pidgin speaker before use. Should voice confirm accept Pidgin at all, or English "place order" only?
5. Chrome's Web Speech API sends audio to Google. Is that acceptable for the demo, or should "Type instead" be the default with voice as opt-in?
6. Should the API key default to tab-only (sessionStorage), as proposed, or never be stored at all?
7. Shop names are invented, but real businesses called "Oja Fresh" or "Tunde Stores" may exist in Lagos. Should we add a name check, or switch to clearly fictional names?
8. Activity log retention: 30 days proposed. Shorter (7 days)?
9. Judge view: should "Shop owner" view be visible to all visitors or only behind a "For judges" link?
10. Dark theme (Direction 3 tokens) in phase 6, or skip?
