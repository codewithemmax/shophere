# 10. Prototype critique: `design/shophere-prototype.html` against e-commerce research

Scope: an expert review of the current prototype (2,045 lines) and all 28 PNGs in `design/screenshots/`, measured against Baymard, NN/g, Laws of UX and Refactoring UI. Hard rules from the brief apply to every fix proposed here (no green, teal or purple; no gradients, glass or blur; no emoji; 4.5:1 text contrast; 48 px targets; 360 px first).

**Network note.** The research step was limited by the network. Every page fetch failed: `web_fetch` returned HTTP 403 for the 13 URLs I tried (Baymard, NN/g, Laws of UX, Refactoring UI, Wikipedia, Medium), and `curl` failed with "CONNECT tunnel failed, response 403". Files 01 and 02 in this folder hit the same proxy block. The search tool did work. So each research claim below comes from the search snippet for that exact URL, not from the full article. No page was read in full, and no statistic appears here unless it was in a snippet.

Method:
- Read the HTML: shell (lines 470 to 535), screens (536 to 790), dialogs (805 to 880), render code (1490 to 1780), event handlers (1880 to 1970).
- Viewed all 28 PNGs with the file reader and noted each one's size and timestamp.
- Mapped each problem to one of Nielsen's heuristics or a Laws of UX entry, then to a research snippet where one existed.
- Ranked by impact on a first-time shopper on a 360 px Android phone. Critical means it blocks or misleads the main task. Major means it slows the task or erodes trust. Minor means polish.

Status key: **blocked** = fetch attempted, HTTP 403, snippet only. **snippet only** = fetch not attempted (the proxy blocks everything), and the claim comes from the search snippet.

## 1. Sources

| # | Name | URL | Status |
|---|---|---|---|
| R1 | Baymard: grocery "Add to cart" should turn into a quantity selector | https://baymard.com/blog/grocery-add-to-cart-buttons | blocked (title only) |
| R2 | Baymard: add "Past Purchases" to cart from the homepage | https://baymard.com/research-articles/grocery-food-delivery-orders | blocked |
| R3 | Baymard: 5 takeaways from 1,100 hours of grocery testing | https://baymard.com/research-articles/grocery-site-ux-launch | blocked |
| R4 | Baymard: product pages should show estimated shipping costs | https://baymard.com/research-articles/show-shipping-costs-on-product-pages | snippet only |
| R5 | Baymard: payment UX standards (order summary on payment step) | https://baymard.com/blog/payment-ux | blocked |
| R6 | Baymard: visually reinforce sensitive fields | https://baymard.com/research-articles/visually-reinforce-sensitive-fields | snippet only |
| R7 | Baymard: buttons for cart quantity | https://baymard.com/blog/auto-update-users-quantity-changes | snippet only |
| R8 | Baymard: quick views (users rely on thumbnails and list info) | https://baymard.com/blog/mobile-desktop-quick-views | snippet only |
| R9 | NN/g: cart feedback | https://www.nngroup.com/articles/cart-feedback/ | blocked |
| R10 | NN/g: mobile checkout | https://www.nngroup.com/articles/mobile-checkout-ux/ | blocked |
| R11 | NN/g: 10 usability heuristics | https://www.nngroup.com/articles/ten-usability-heuristics/ | blocked |
| R12 | NN/g: aesthetic and minimalist design (heuristic 8) | https://www.nngroup.com/articles/aesthetic-minimalist-design/ | snippet only |
| R13 | NN/g: visibility of system status | https://www.nngroup.com/articles/visibility-system-status/ | snippet only |
| R14 | NN/g: cards component | https://www.nngroup.com/articles/cards-component/ | blocked |
| R15 | Laws of UX: Fitts's law | https://lawsofux.com/fittss-law/ | blocked |
| R16 | Laws of UX: Von Restorff effect (French page) | https://lawsofux.com/fr/effet-von-restorff/ | snippet only |
| R17 | Refactoring UI principles summarised in a skill repo (secondary source) | https://github.com/wondelai/skills/blob/main/refactoring-ui/references/advanced-patterns.md | snippet only |
| R18 | Refactoring UI hierarchy summary (secondary source) | https://github.com/edisonmbli/refactoring-ui-skill/blob/main/skills/refactoring-ui/references/02-hierarchy.md | snippet only |
| R19 | Setproduct: card UI anatomy (one primary action per card) | https://www.setproduct.com/blog/card-ui-design | snippet only |
| - | Refactoring UI official preview | https://www.refactoringui.com/previews/building-your-color-palette | blocked, nothing read |
| - | Laws of UX: Hick's law, Von Restorff (English) | https://lawsofux.com/hicks-law/ , https://lawsofux.com/von-restorff-effect/ | blocked, nothing read |

What the snippets say, paraphrased (content rephrased for licensing compliance):
- R1: a grocery item's Add button should change into a quantity stepper once the item is added (title only).
- R2: grocery shoppers buy the same staples repeatedly, so past purchases must sit prominently on the homepage.
- R4: 64% of test users looked for shipping cost on the product page before adding to cart.
- R5: shoppers want to review what they pay for on the payment step, so the order summary must stay visible there.
- R6: users judge parts of a checkout with visible security cues and a "robust" look as safer than other parts of the same form.
- R7: plus/minus buttons fix most quantity problems in the cart.
- R8: users rely on both thumbnails and list-item text to judge products.
- R9: confirm an add with a badge, a popover or page, and a changed button label, while still allowing more of the same item.
- R10: a mobile checkout should cut steps and typing.
- R12: include only elements with high information value. Clarity beats decoration.
- R13: showing the current state keeps users in control and builds trust.
- R16: use emphasis with care so that emphasised elements do not compete with each other.
- R17: one primary action per view.
- R19: one primary action per card, at most two secondary actions.

## 2. Findings

### 2.1 How to read the screenshots
- **Viewport captures (true to a phone or laptop screen):** `check-home-360`, `listening-360`, `consent-360`, `checkout-0/1/2-360`, `check-results-1280`, `check-results-1280-bottom`, `check-orders-1280`, `consent-1280`, `listening-1280`.
- **Full-page captures:** `home-360` (3178 px tall), `results-360` (4261), `basket-360`, `confirm-360`, `orders-360`, `settings-360`, `owner-360`, `list-360`, all `state-*-360`, `home-1280`, `results-1280`, `list-1280`. In these, the fixed bottom nav, mic, toasts and sticky bar appear stuck around y = 580 to 740 in the middle of the page. That position is a capture artefact, not a layout bug. The white sidebar also stops at about y = 1050 in `home-1280` and `list-1280` (`.nav` is `height: 100vh`, line 415). That is the same artefact.
- **Stale captures:** files dated 03:21 (`home-1280`, `list-1280`, `listening-1280`, `consent-1280`, `results-1280`) show the desktop mic at bottom-right, where it covers the "Remove" button of the Tomatoes row (`list-1280`). Files dated 03:27 (`check-*`) show it docked in the sidebar, which matches the current CSS (line 424). In `check-results-1280` the docked mic covers "Alhaji Musa Grains" and "Emeka Cold Room" in the sidebar list. That should not happen: lines 437 to 439 hide that list below 960 px of height. Either the capture predates that rule or the rule does not apply. Not verified.

### 2.2 What I saw, by screen
- **Home, 360 (`check-home-360`, lines 541 to 596).** The first viewport shows the demo strip, the app bar, search, the "Demo controls for judges" bar and the dark talk panel. It contains no product, price or Add button. The first Add button ("Add all 4 · ₦6,450", "Your usual") is below the fold at about y = 870 in `home-360`. The first deal "Add" is at about y = 1300. The departments are outline buttons that only show a toast ("Department pages are built in phase 3", line 1940).
- **Listening, 360 (`listening-360`).** The speech-privacy alert (line 597) fills y = 285 to 560. The "What I heard" box starts at y = 645, under the bottom nav, so it is not visible while the shopper speaks. The floating mic covers the words "Speaking English" (it reads "Speaki... sh").
- **Results, 360 (`results-360`, answer card lines 1503 to 1523).** Each answer card carries four bordered buttons: Add (filled), "Why this shop?" (outline), thumbs up and thumbs down (outline). At 360 px the thumbs wrap onto a second row. The screen has five answer cards, so it shows five filled "Add" buttons, five "Why this shop?" buttons and ten thumbs. The best card differs from the others only by a 4 px border instead of 2 px and a yellow tag. Non-best cards such as "Tunde Stores, Misses 5 pm" still get a filled Add button and a "Why this shop?" button, even though that shop was not chosen. Before any card, the shopper must pass a budget alert with two buttons, five filter chips, a Cards/List segmented control and a "Shop answers" strip that repeats each shop with an "Answered" badge (line 652).
- **Results wording.** The strip and the cards say "Answered" (line 1511) after the app has only read public price lists. A "Next step" card (line 1545) then asks to "Ask 3 shops". The shopper cannot tell what "answered" meant before asking.
- **Basket, 360 (`basket-360`, lines 1652 to 1673).** The screen has four filled primary buttons: "Pay Mama Ngozi Bakery · ₦2,200", "Pay Oja Fresh", "Pay Iya Basira Provisions" and "Confirm order". Every one of them links to `#confirm` (lines 1666 and 1672), which lists all three shops. So "Pay Oja Fresh" does not pay Oja Fresh alone. Each parcel shows a "Not paid yet" badge and a "Voucher: None" row. The parcels give no delivery time, although the data has `eta`. The total rule under "You pay" is broken into two separate lines with a gap, because `dl.desc .total` puts a border on the `dt` and the `dd` separately across a 16 px column gap (line 270). The same split rule shows in `confirm-360` and `checkout-*`.
- **Toast over mic.** `.toasts` (line 288) and `.mic-dock` (line 297) share the same bottom offset, and the toast sits higher in the stack (z-index 40 against 30). Every toast therefore covers the mic for its 6-second minimum. `basket-360` and `confirm-360` show "Best picks added..." over the mic, with only a sliver of the orange disc visible.
- **Confirm, 360 (`confirm-360`, lines 1692 to 1708).** The "Total" card holds "Hear it", a 12-line read-back paragraph, a "What I heard" box, two demo buttons ("Simulate saying 'place order'" and "...'yes please'"), then "Place order", then "Change something". "Place order" is the fifth control in the card. The demo buttons sit in the shopper's own flow, not in the demo controls.
- **Checkout, 360 (`checkout-0/1/2-360`, lines 833 to 847).** The shopper sees the same form three times, once per shop, and types name, phone and address three times. The form is reset after each submit (line 1962). The dialog says "This is the shop's own checkout window. ShopHere does not see what you type here.", yet it is a `<dialog>` in ShopHere's page, in ShopHere's fonts. It shows no shop web address and no "shop 1 of 3" progress. The only payment line is a small hint at the bottom: "Pay on delivery". The demo strip appears twice, once behind the scrim and once inside the dialog.
- **Orders, 360 (`orders-360`).** The header uses "03:21" (24-hour time) while cards use "4 pm". The timeline lists 17 entries, each with a seconds-level timestamp. "What I heard" shows "2 loaves of bread, 1 kg tomatoes, palm oil, sugar, under 6000", which is not what the worked example said. That text is left over from another demo state.
- **Settings, 360 (`settings-360`).** The memory table has 12 outline buttons (See and Reset on each of six rows, stacked). Each switch's "On"/"Off" word wraps above its track. "AI key" and "Personalization" (US spelling; the page is `lang="en-NG"`) are system words.
- **Demo controls (line 488).** The control is a full-width 48 px bar between the header and content on every screen and at every width. It uses the same sliders icon as the Settings tab. When open (`state-notheard-360`), it takes y = 155 to 625 before any app content.
- **Styling.** 2 px ink borders sit on `.card`, `.btn`, `.chip`, `.seg`, `.qty`, `.badge`, `.alert`, `.strip li`, `.list-row`, `.heard-line`, `.mic .word` and `.swatch`. Cards add a hard 2 px offset shadow. The file has 27 plain outline `class="btn"` instances against 20 `btn-primary`. It also has 34 inline `style=` attributes, mostly ad-hoc margins (6 x `margin-top:16px`, 3 x 8 px, 3 x 24 px, 2 x 12 px, 1 x 32 px). Rounding mixes 6 px badges, 10 px buttons and segmented controls, 16 px cards, and pill chips. In `results-360` a pill chip row sits right above a square-cornered segmented control.
- **Numbers.** Prices use Atkinson Hyperlegible Mono, so the comma takes a full character cell: "₦5 , 800" in `basket-360` and "₦2 , 200" in `results-360`. The basket count "0" in the mono face has an inner mark and reads like a "no entry" sign at 28 px (`check-home-360`).
- **Navigation.** The router (lines 1100 to 1103) maps the listen and results screens to "Home" and confirm to "Basket". So `check-results-1280` highlights Home while the shopper is on "Your list". The results `<h1>` "Your list" also repeats the listening screen's `<h2>` "Your list".
- **Hidden cost.** A deal "Add" quietly adds a ₦300 delivery fee (line 1917). The deal card shows no delivery fee. "Your usual" adds with a fee of 0.

### 2.3 What I infer (not tested with users)
- A first-time shopper on a 360 px phone cannot reach a first item in under 5 seconds by tapping, because no item is visible without scrolling. Voice needs mic permission, about 5 s of speech, "Compare shop prices", and then an Add, so it also takes longer than 5 seconds. "Your usual" assumes history that a first-timer does not have.
- The look reads as templated. It combines a numbered 3-step explainer in yellow circles, identical bordered text-only deal tiles with a "Deal" tag, the same weight on every section heading, a hard-shadow "neo-brutalist" card on everything, and a "What was shared" panel that lists six shops with the same timestamp (`results-360`: six rows at 03:21:13). Shoppers get little information from that panel.
- No item has a picture. Baymard (R8) says list items are judged by thumbnail plus text. Text-only tiles slow scanning for low-literacy and sighted shoppers alike.

## 3. Problems ranked by severity

| # | Sev. | Screen | Evidence | Heuristic / law | Fix |
|---|---|---|---|---|---|
| 1 | Critical | Home 360 | `check-home-360`: no item, price or Add above the fold. First Add at about y = 870 (`home-360`) | Recognition over recall (R11). Past purchases on home (R2) | Put a compact item row ("Popular today" for new users, "Your usual" for returning users) with steppers inside the first 740 px. Shrink the talk panel to one row: mic, prompt, "Type". |
| 2 | Critical | Basket | Lines 1666 and 1672: three "Pay [shop]" buttons and "Confirm order" all go to `#confirm` with every shop | Match with real world. Consistency (R11) | Remove the per-parcel Pay buttons. Keep one primary "Check order · ₦5,800" in a sticky footer. |
| 3 | Critical | Listening 360 | `listening-360`: privacy alert fills the view, "What I heard" sits under the nav, and the mic covers the copy | Visibility of system status (R13) | Show the notice once, before the first listen, as a one-line sheet. Pin "What I heard" directly under the title. Hide the floating mic on this screen, since "I'm done" is the control there. |
| 4 | Major | Results | Lines 1517 to 1520: 4 bordered buttons per card, 5 filled Adds, 10 thumbs | One primary per view or card (R17, R19). Von Restorff (R16). Minimalism (R12) | Make only the best card's Add filled. Others get an outline Add. Move "Why this shop?" to a text link on the best card only. Move thumbs to Orders after delivery. |
| 5 | Major | Results 360 | `results-360`: budget alert, 5 chips, segmented control and strip all come before the first card | Minimalism (R12). Hick's law | Lead with a one-line answer ("Best: ₦7,000 from 3 shops, ₦1,000 over"), then the cards. Collapse the chips into one "Filter" row and move the view toggle to Settings. |
| 6 | Major | Checkout | `checkout-0/1/2`, line 1962: three identical forms, retyped each time | Minimise typing (R10). Error prevention | Keep the details in page memory for the session. Ask "Use the same details for Oja Fresh?" Add "Shop 2 of 3". |
| 7 | Major | Checkout | Dialog claims to be "the shop's own checkout window" but is a ShopHere dialog with no shop address | Trust cues near sensitive fields (R6). Match with real world | Say "Demo: in the live app this opens [shop].ng". Show the shop's domain in the header and put "Pay on delivery, nothing charged now" next to the address fields. |
| 8 | Major | All, 360 | Lines 288 and 297: toast covers the mic (`basket-360`, `confirm-360`) | Fitts's law (R15). Visibility of status | Stack the toast above the mic (`bottom: nav + mic + 24 px`), or put it on the left with `right: mic + 32 px`. |
| 9 | Major | Confirm | Lines 1699 to 1706: "Place order" is the 5th control. Demo "Simulate" buttons sit in the flow | One primary per view (R17). Order summary visible (R5) | Order the card as: total, "Place order", "Hear it", "Change". Move the Simulate buttons into the demo controls. |
| 10 | Major | Shell | Line 488: "Demo controls for judges" bar on every screen, with the Settings icon | Minimalism (R12). Consistency | Move it into a small "Judge" button inside the yellow demo strip, opening a side sheet. Use a different icon. |
| 11 | Major | Results | Line 1511: "Answered" before any shop was asked. "Next step: Ask 3 shops" | Speak the user's language (R11) | Use "Price list" before asking and "Confirmed by shop" after. Rename the card to "Check stock with 3 shops". |
| 12 | Major | Home deals | Line 1917: hidden ₦300 delivery on deal Add | Show delivery cost early (R4) | Print "+ ₦300 delivery" on each deal card. |
| 13 | Major | Home, results | No thumbnails anywhere | Users rely on thumbnails (R8) | Add flat 48 px item illustrations (own work, no brand logos). |
| 14 | Minor | Results, deals | Add becomes an "In basket" toggle, not a stepper | Add to stepper (R1). Cart feedback (R9) | After adding, turn the button into a quantity stepper in place. |
| 15 | Minor | Basket, confirm, checkout | Line 270: split total rule | Aesthetic consistency | Put the border on a wrapper row, or use `grid-column: 1 / -1` on a separator. |
| 16 | Minor | All | Mono prices "₦5 , 800" and the "0" count glyph | Legibility | Use body font with `font-variant-numeric: tabular-nums` for prices and counts. Keep mono for codes and the request box. |
| 17 | Minor | Nav | Lines 1100 to 1103: Home is highlighted on listen and results | Where am I (status) | Mark no tab as current on these flow screens. Show a back arrow and title "Your list" in the app bar on these screens. |
| 18 | Minor | Basket | "Voucher: None" and "Not paid yet" on every parcel. No delivery time | Minimalism. Missing key info | Drop empty rows. Show "Arrives by 3 pm" per parcel. |
| 19 | Minor | All | 34 inline `style=` margins. 6, 10, 16 px and pill radii side by side | Refactoring UI spacing system (R18) | Replace with stack utilities on the 4 px scale. Use two radii: 10 px controls, 16 px containers. Chips stay pills. |
| 20 | Minor | Not heard | `state-notheard-360`: "Type instead" appears twice, and the "I'm listening" title shows when nothing is heard | Consistency | Keep one "Type instead". Change the title to "I didn't catch that". |
| 21 | Minor | Orders | `orders-360`: "03:21" against "4 pm". 17 entries with seconds. Leftover "sugar" transcript | Consistency. Minimalism | Use "3:21 am". Group the timeline by shop and collapse it to 5 lines by default. Reset the transcript between demo states. |
| 22 | Minor | Settings | `settings-360`: 12 stacked See/Reset buttons. "Off" wraps above the switch. "AI key" and "Personalization" | Minimalism. User's language | Make each row a link to a detail sheet with Reset inside. Keep the state word on the switch's line. Use "Personalisation" and "Your own AI key (optional)". |
| 23 | Minor | Results 1280 | `check-results-1280`: the strip clips "Iya Basira Provis" with no scroll cue. "What was shared" shows 6 identical timestamps | Visibility. Minimalism | Drop the strip once the cards render. In the panel show "Sent to 6 shops: area and items only", with per-shop detail on demand. |

## 4. Patterns to copy

1. **Add turns into a stepper.** Source: R1 (Baymard grocery). Take: the item's Add morphs in place into `- 1 +`, so a second tap adds more. Leave: any separate "In basket" toggle state.
2. **Past purchases on the homepage.** Source: R2 (Baymard). Take: "Your usual" near the top with one-tap add, which the prototype already has. Leave: showing it to a first-time shopper. Swap in "Popular in Surulere today".
3. **Delivery cost shown before adding.** Source: R4 (Baymard, 64% looked for shipping on the product page). Take: "+ ₦300 delivery" on deal and answer cards. Leave: fees that appear only in the basket.
4. **Clear, persistent add feedback.** Source: R9 (NN/g). Take: the badge count, the changed control label and a short status message. Leave: a toast that covers the main control, the mic.
5. **Order summary on the payment step.** Source: R5 (Baymard). Take: the checkout dialog already lists items and "You pay", so keep it. Leave: the split total rule.
6. **Security cues next to sensitive fields.** Source: R6 (Baymard). Take: a framed address block with the shop's domain and "Pay on delivery, nothing charged now" beside the fields. Leave: fake seals or padlock icons that promise more than a demo can.
7. **Less typing on mobile checkout.** Source: R10 (NN/g). Take: one entry of name, phone and address reused per shop with consent, plus `autocomplete` (already present). Leave: three blank forms.
8. **One primary action per card and per view.** Sources: R17, R19, and R16 (Von Restorff). Take: one filled button per screen region. Leave: five identical filled "Add" buttons.
9. **Plus/minus buttons for quantity.** Source: R7 (Baymard). Take: the existing 48 px `.qty` stepper. Leave: the `<select>` for size on the list row, which should be chips ("50 cl", "1 litre").
10. **Thumbnails plus text in lists.** Source: R8 (Baymard). Take: a small flat illustration on every item row. Leave: photos that cost data on slow connections.

## 5. Recommendations by screen and component

- **Home / talk panel (lines 541 to 567):** cut it to a single 120 px band: prompt, inline mic, "Type a list" text button. Show the 3-step explainer only on first visit, then hide it behind a "How it works" link.
- **Home / first item row (new):** directly under the band, list 4 rows with thumbnail, name, shop, price, "+ ₦300 delivery" and an Add that becomes a stepper. Label it "Your usual" for returning shoppers and "Popular today" for new ones.
- **Home / deals (lines 730 to 735):** make deals a horizontal row of 2.5 visible cards with a thumbnail. Keep "Deal" as the only yellow tag. Show the delivery fee.
- **Home / departments:** turn the tiles into a list of rows with icons, or hide them until phase 3 builds those pages.
- **Listening / speech notice (line 597):** move it to a one-time pre-permission sheet. Put "What I heard" right under the `<h1>`. Hide `#mic-dock` on this route.
- **Results / answer card (lines 1503 to 1523):** card content becomes name, a "You pay" line in large type with delivery and ETA, then one Add. Only the best card's Add is filled. "Why this shop?" becomes a text link on the best card. Move thumbs to Orders.
- **Results / header (lines 640 to 652):** show a one-line verdict and the budget swap, then the cards. Drop the "Shop answers" strip once all cards exist. Move the "List" view toggle to Settings > Reading.
- **Results / next-step card (line 1545):** rename it to "Check stock with 3 shops", with an explanation of one line. Use "Price list" and "Confirmed" badges.
- **Basket / parcel (lines 1660 to 1667):** show swatch, name and arrival time in the header. Remove the Pay button, "Voucher: None" and "Not paid yet". Add a sticky footer "Check order · ₦5,800".
- **Confirm (lines 1692 to 1708):** use this order: total, "Place order" (primary), "Hear it" with the caption collapsed, "Change something". Move the Simulate buttons to the demo controls.
- **Checkout dialog (lines 833 to 847):** add "Shop 1 of 3" and the shop domain, and reuse the shopper's details with consent. Put "Pay on delivery" as a framed line above the submit button. Remove the second demo strip inside the dialog, because the page strip is still visible.
- **Toasts (line 288):** set `bottom: calc(var(--nav-h) + var(--mic-size) + 40px)` on phones.
- **Demo controls (line 488):** replace the bar with a "Judge view" button inside the yellow demo strip that opens a side sheet. Pick a new icon.
- **Tokens:** use body-font tabular numbers for prices. Use two radii. Replace the inline margins with `.stack-*` classes. Keep hard borders on controls only, and give containers a fill change (`--c-surface` on `--c-paper`) instead of a 2 px ink border.

## 6. Could not verify

- I read no Baymard, NN/g, Laws of UX or Refactoring UI article in full (HTTP 403 from the sandbox proxy). Check by hand: R1 and R2 full text (Baymard may paywall the guideline detail), R9, R10, R14 and the refactoringui.com previews.
- Whether lines 437 to 439 actually hide the sidebar shop list at 800 px height. `check-results-1280` shows it visible under the docked mic. Re-capture at 1280 x 800.
- Whether the 03:21 screenshots match the current code. Re-capture all of them after any change.
- The "under 5 seconds to first item" claim comes from the layout, not a timed test. Run a 5-second test with 5 shoppers on a 360 px Android phone.
- How TalkBack handles "Hold to talk" (double-tap-and-hold). Not tested.
- The contrast ratios in the token comments (for example `#4B5468` at 6.85:1). Not re-measured.
- Whether Nigerian shoppers recognise "50 cl" and "congo" in this layout. Not verified.
