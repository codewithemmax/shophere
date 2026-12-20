# 01. Shopping app flows: what real grocery and delivery apps do

Scope: home, search, product list, basket split by store, checkout, delivery time, substitutions, order tracking, reorder and empty states in Instacart, DoorDash, Uber Eats, Glovo, Bolt Food, Chowdeck, Jumia, Jumia Food, Konga, Getir, Swiggy Instamart, Zepto and Blinkit. Written for ShopHere phase 1. Binding rules from the brief apply to every recommendation (no green/teal/purple, no gradients/glass/blur, no emoji, 4.5:1 text contrast, 48 px targets, 360 px Android first).

## How this was researched, and the main limit

Every page fetch from this workspace failed. `web_fetch` returned HTTP 403 for all 12 URLs tried, including Wikipedia, and `curl` failed with "CONNECT tunnel failed, response 403". The block is in the sandbox's outbound proxy, so it says nothing about whether those sites block bots.

The only working channel was a web search tool that returns page titles, URLs and text snippets taken from the indexed page. Every finding below rests on those snippets. None of the pages was opened in full. No screenshots were viewed, so **no pixel sizes, colours or exact layouts are verified**. Wherever a sentence describes layout, it says whether that came from a snippet's text or is my inference.

Status key used below:
- **blocked**: fetch attempted, HTTP 403 from the sandbox proxy, nothing read.
- **snippet only**: fetch blocked or not attempted; the claim comes from the search snippet's text for that exact URL.

## 1. Sources

| # | Name | URL | Status |
|---|---|---|---|
| S1 | Mobbin app library | https://mobbin.com/explore/mobile/apps | blocked |
| S2 | Page Flows, Instacart | https://pageflows.com/ios/products/instacart/ | blocked |
| S3 | UI Sources | https://www.uisources.com/ | blocked |
| S4 | Screenlane | https://screenlane.com/ | blocked |
| S5 | Chowdeck, Google Play | https://play.google.com/store/apps/details?id=com.chowdeck.customer&hl=en | blocked |
| S6 | Zepto cart case study (UX Collective Bootcamp) | https://bootcamp.uxdesign.cc/case-study-improving-the-experience-of-the-zepto-app-4f09ee43e16e | blocked |
| S7 | Blinkit teardown PDF (NextLeap) | https://assets.nextleap.app/submissions/BlinkitProductTeardown-30061a02-9d52-425d-8f52-3c0460d19ac1.pdf | blocked |
| S8 | Pratt IXD, Instacart iOS critique 2024/01 | https://ixd.prattsi.org/2024/01/design-critique-instacart-ios-app-2/ | blocked, then snippet only |
| S9 | Baymard: turn "Add to Cart" into a quantity selector | https://baymard.com/blog/grocery-add-to-cart-buttons | snippet only |
| S10 | Baymard: buttons for cart quantity (61% don't) | https://baymard.com/blog/auto-update-users-quantity-changes | snippet only |
| S11 | Baymard: grocery substitution preferences | https://baymard.com/research-articles/grocery-substitutions | snippet only |
| S12 | Baymard: past purchases on the homepage | https://baymard.com/blog/grocery-food-delivery-orders | snippet only |
| S13 | Baymard: price per unit (86% don't) | https://baymard.com/blog/price-per-unit | snippet only |
| S14 | Baymard: "delivery date" not "shipping speed" | https://baymard.com/research-articles/shipping-speed-vs-delivery-date | snippet only |
| S15 | Baymard: time booking interface examples | https://baymard.com/ecommerce-design-examples/time-booking-interface | snippet only |
| S16 | Baymard: payment UX standards | https://baymard.com/blog/payment-ux | snippet only |
| S17 | Instacart Help: order from multiple stores | https://dollarama.instacart.com/help/section/2893565984/1922304386 | snippet only |
| S18 | Instacart Help: separate delivery window per store | https://sephora.instacart.com/help/section/2893565984/2469343326 | snippet only |
| S19 | Instacart Docs: department pages (add button, unit) | https://docs.instacart.com/storefront/pages/department_pages/ | snippet only |
| S20 | Instacart Docs: service options and time slots | https://docs.instacart.com/storefront/fulfillment/service_options/service_options_and_time_slots | snippet only |
| S21 | Instacart Docs: Buy it again collection | https://docs.instacart.com/storefront/recommendations/buy_it_again_collection/ | snippet only |
| S22 | Instacart replacements explainer (third party) | https://www.shopfood.com/4091455/instacart-replacements/ | snippet only |
| S23 | Pratt IXD, Instacart critique 2025/02 | https://ixd.prattsi.org/2025/02/design-critique-instacart/ | snippet only |
| S24 | Pratt IXD, Instacart mobile critique 2024/09 | https://ixd.prattsi.org/2024/09/design-critique-instacart-mobile-app/ | snippet only |
| S25 | Uber Eats Help: change items in my order | https://help.uber.com/en/ubereats/stores/article/change-items-in-my-order?nodeId=efca19f9-501c-418a-9e20-a4a84ff20489 | snippet only |
| S26 | Uber Eats Help: item I ordered is out of stock | https://help.uber.com/en/ubereats/stores/article/den-vare-jeg-bestilte-er-udsolgt?nodeId=7d5c8144-aca4-40c1-a92b-8e13eb899fcc | snippet only |
| S27 | Uber Help: courier guidance on out-of-stock items | https://help.uber.com/en/driving-and-delivering/article/handling-out-of-stock-items?nodeId=d55fd4db-15e8-4846-9c06-0e2f0ccb9a8f | snippet only |
| S28 | Uber Eats Help: reorder from Orders tab | https://help.uber.com/am/ubereats/restaurants/article/the-order-status-shows-payment-processing?nodeId=21a6532e-51da-49a2-8991-2c2ce411ed2e | snippet only |
| S29 | DoorDash Help: customer substitution preferences | https://help.doordash.com/es-us/consumers/article/what-are-customer-substitution-preferences | snippet only |
| S30 | DoorDash Help: grocery orders (add items while shopping) | https://help.doordash.com/es-us/consumers/article/doordash-customer-grocery-orders | snippet only |
| S31 | DoorDash store listing with swap rule in item text | https://www.doordash.com/food-delivery/ozark-mo-restaurants/french-macarons/ | snippet only |
| S32 | Chowdeck Help: vendor cancels, refund to wallet | https://help.chowdeck.com/en/articles/16849079-what-happens-if-a-vendor-cancels-or-rejects-my-order | snippet only |
| S33 | Chowdeck Help: request redelivery | https://help.chowdeck.com/en/articles/11794466-how-do-i-get-my-order-after-a-failed-delivery | snippet only |
| S34 | Chowdeck Help: modify order after paying | https://help.chowdeck.com/en/articles/11891863-can-i-cancel-or-modify-my-order-after-i-ve-paid | snippet only |
| S35 | Chowdeck Help: refund policy, missing item | https://help.chowdeck.com/en/articles/7967223-refund-policy | snippet only |
| S36 | "Pay for Me" on Chowdeck (Substack essay) | https://tripnoff.substack.com/p/the-beautiful-friction-of-chowdecks | snippet only |
| S37 | Paystack: Pay for Me announcement | https://paystack.com/blog/product-engineering/pay-for-me | snippet only |
| S38 | Jumia Food design review (Hashnode) | https://designjunkkie.hashnode.dev/insights-on-the-jumia-food-mobile-app-design-review | snippet only |
| S39 | Jumia Food multi-meal ordering redesign (Medium) | https://toluoshiyemi.medium.com/jumia-foods-a-redesign-of-the-user-experience-when-ordering-multiple-meals-at-a-time-21553bce023f | snippet only |
| S40 | Jumia pickup station share (Substack analysis) | https://open.substack.com/pub/notadeepdive/p/jumia-is-not-a-doorstep-delivery | snippet only |
| S41 | Konga PWA case study (web.dev) | https://web.dev/case-studies/konga | snippet only |
| S42 | CCPA fines Zepto for drip pricing and basket sneaking (BusinessWorld) | https://www.businessworld.in/article/nine-digital-platforms-penalised-as-ccpa-tightens-action-on-dark-patterns-618327 | snippet only |
| S43 | Same story, regulator wording (MSN / HT) | https://www.msn.com/en-in/news/other/zepto-physicswallah-among-seven-firms-fined-for-dark-patterns/ar-AA29yz7K | snippet only |
| S44 | Quick-commerce fee stacking (Economic Times) | https://economictimes.indiatimes.com/tech/newsletters/morning-dispatch/q-comm-adds-fees-to-cart-curefoods-joins-ipo-queue/articleshow/122149828.cms | snippet only |
| S45 | Zepto default payment switched to pay on delivery (News18) | https://www.news18.com/explainers/zeptos-dark-patterns-go-viral-why-this-quick-commerce-company-keeps-making-news-9461339.html | snippet only |
| S46 | eBay Playbook: numeric stepper accessibility | https://playbook.ebay.com/design-system/components/numeric-stepper?tab=accessibility | snippet only |
| S47 | eBay Evo: number input accessibility | https://opensource.ebay.com/evo-web/components/number-input/accessibility | snippet only |
| S48 | Quantity stepper UX (dev.to, Flownato) | https://dev.to/flownato/quantity-stepper-ux-zero-stock-limits-and-failed-updates-4emj | snippet only |
| S49 | Glovo purchase flow wireframe (Medium) | https://medium.com/@chiacchio.rosa/glovo-wireframe-user-flow-for-purchases-8164d3a76ab5 | snippet only |
| S50 | Bolt Food App Store reviews (Latvia store) | https://apps.apple.com/lv/app/bolt-food/id1451492388?see-all=reviews | snippet only |
| S51 | Instacart Help: tip split across stores (Kohl's storefront) | https://kohls.instacart.com/help/section/2893565984/2936616438 | snippet only |
| S52 | Instacart Docs: product details page | https://docs.instacart.com/storefront_pro/products/items/product_details_page | snippet only |

No usable source was found for Getir, Swiggy Instamart or Blinkit screens beyond fee and dark-pattern news. See section 6.

## 2. Findings

Each finding starts with what the source says (**Seen**), then my reading of it (**Inferred**) where I added one.

**F1. Product list: "Add" becomes a stepper in place.** Seen: Baymard says grocery users mostly add products from the product list and build carts of dozens of items. A static "Add to Cart" button forces them back to the cart to check what went in (S9). Inferred: the familiar Blinkit/Zepto/Instacart tile, where "Add" turns into "− 1 +" on the same tile, is the answer to this. I could not view those screens to confirm the exact control.

**F2. Quantity uses buttons, not a dropdown or a bare text field.** Seen: in Baymard's benchmark, 61% of sites use a dropdown or text field for cart quantity, and switching to buttons, or buttons plus a field, "generally resolves" users' problems (S10). eBay's design system labels the field "Quantity" and gives the delete button the name "Remove item from cart" (S46). eBay Evo disables "decrease" at the minimum and "increase" at the maximum (S47). A dev.to review warns against wrapping a fixed value such as a free item in disabled buttons just because the component always renders them (S48).

**F3. Unit and unit price belong on the product card.** Seen: Instacart's storefront docs say that for produce sold more than one way, the quantity control spells out the unit (S19). Instacart's product page shows price and price per unit (S52). Baymard says list items should show price per unit next to the pack price, and 86% of sites don't (S13). Inferred: for ShopHere this means "Garri, 1 kg · ₦1,300" and "Rice, 5 kg bag · ₦8,900 (₦1,780 per kg)". This matters more in a market where congo, mudu and bag are common units.

**F4. A basket from several stores means one delivery, window and rating per store.** Seen: an Instacart order from several stores becomes a "multiple delivery order" with separate shoppers and separate delivery windows (S17). The shopper must pick a delivery window for each store (S18). Ratings are per shopper. One Instacart help page says tips can be per shopper (S17) and another says the tip is split automatically (S51). Inferred: the parcel-per-shop basket in ShopHere's spec (C7 screen 5) follows a pattern people already know. Delivery time has to be chosen per parcel, not once for the whole basket.

**F5. Delivery time: dates and windows, not speed labels.** Seen: Instacart offers three service options: scheduled windows, a standard ETA and a priority ETA (S20). Baymard says to show an estimated delivery date for each option rather than a speed name (S14), and to lay date and time slots out in a clear hierarchy (S15). Inferred: date first ("Today", "Tomorrow, Sat 12"), then windows under it, each with its own fee. Full and unavailable windows should stay visible with a reason.

**F6. Substitutions: three standard choices, set once, overridable per item.** Seen:
- Instacart offers "Find best match", "Pick specific replacement" and "Don't replace" with a refund (S22). A Pratt critique credits Instacart for setting these up front with progressive disclosure (S23).
- Uber Eats offers "Replace with any similar item" or "Require my approval to replace". With approval on, the shopper can approve the suggestion, ask for a different one, or remove the item (S25, S26). Uber tells couriers to suggest items of equal or lower price with matching size and quantity (S27).
- DoorDash: if the customer chose "Contact me" but does not reply, the shopper may pick a substitute for them (S29). Some DoorDash merchants write the swap rule into the item description, for example "will be substituted with a dessert of the same price" (S31).
- Baymard found substitutions among the hardest grocery tasks: 76% of test users had some difficulty. Choosing per item took some users more than 10 minutes. Baymard recommends one global default plus prompts only for items likely to run out (S11).

**F7. Reorder lives on home and on each past order.** Seen: Baymard recommends putting past purchases on the homepage with add-to-cart there (S12). Instacart has a "Buy it again" collection, page and header link (S21). Uber Eats has a "Reorder" button in Orders history (S28). ShopHere's "Your usual" card already matches this.

**F8. Order tracking: per-order actions and plain failure paths.** Seen: in DoorDash grocery, the customer can tap "Add" on the tracking page while the Dasher is still shopping (S30). Chowdeck refunds to the in-app wallet automatically when a vendor cancels (S32), offers "Request Redelivery" from Order Details after a failed delivery (S33), and handles post-payment changes only through support chat (S34). For missing items it asks for a photo within 3 hours (S35). A Glovo flow write-up says that after confirming, the app returns to the home page instead of showing the order map (S49). A Bolt Food review asks for tipping after delivery, not before (S50).

**F9. Nigerian context: pickup, data cost, sharing the bill.**
- Seen: one analysis reports that 74% of Jumia packages in Q1 2026 went through pickup stations, up from 67% a year earlier (S40). I could not check this against Jumia's own filings.
- Seen: Konga's PWA used 92% less data on first load and 82% less to complete the first transaction than its native app (S41).
- Seen: Chowdeck's "Pay for Me" turns a basket into a link someone else pays (S36). Paystack's version shows the payer only the recipient's name and the products, and keeps the address with the seller (S37).
- Inferred: "Pay for Me" fits ShopHere's privacy model, because the payer never sees the address. It is out of scope for now. I list it so it is not forgotten.

**F10. Jumia Food reviews point to missing feedback and a missing running total.** Seen: one review says users got no real-time feedback when adding to cart and could not see the total while ordering (S38). Another says users ordering several meals were told to type each meal's items into an order note (S39). Both are student or bootcamp reviews, not company research.

**F11. Fees revealed late are now a regulatory issue.** Seen: India's CCPA fined Zepto ₹7 lakh. Zepto had shown a lower price, then added a handling charge and a Zepto Pass membership at checkout. The regulator called these "drip pricing" and "basket sneaking" (S42, S43). The Economic Times reports quick-commerce handling, convenience and small-cart fees of ₹6 to ₹30, user complaints about hidden charges, and a government request for self-audits (S44). News18 reports a user saying Zepto switched the default payment to pay on delivery (S45).

**F12. Home screens overloaded with banners slow people down.** Seen: a Pratt critique says Instacart's wide homepage banners distract from choosing a store and force long scrolling (S24). Another Pratt critique asks for filters by delivery time, cost and pickup (S8).

## 3. Patterns to copy

1. **Add-to-stepper on the tile.** After the first tap, "Add" becomes "− qty +" on the same card, so the shopper never leaves the list to check the basket. Source: S9 (Baymard). Blinkit, Zepto and Instacart use the same pattern, but I did not verify it from their screens.
2. **Quantity with buttons and a named field.** Minus, value, plus. At quantity 1 the minus button becomes "Remove" with a bin icon and its own name, never a silent disabled minus. Source: S10, S46, S47.
3. **Unit spelled out, plus price per unit.** "1 kg", "5 kg bag", "1 congo", with "₦1,780 per kg" in smaller text. Source: S13, S19.
4. **One parcel per shop, each with its own delivery window and fee.** Source: S17, S18 (Instacart).
5. **Date-first delivery picker.** Date row, then windows with fee and an exact range ("2 pm to 4 pm · ₦300"), plus "As soon as possible · about 45 min" where a shop offers it. Source: S14, S15, S20.
6. **One global substitution default, a per-item override, and approval as the default.** Options: "Ask me first" (default), "Same size, same price or cheaper", "Don't replace, refund me". Wording is adapted from Uber's "Require my approval" and Instacart's three options. Source: S11, S22, S25, S26, S27.
7. **Reorder from home and from every past order.** "Your usual" on home, and "Order these again" on each order card. Source: S12, S21, S28.
8. **The failure path is a button, not a support chat.** "Request redelivery", "Report a missing item", and automatic refunds explained in one line. Source: S32, S33, S35 (Chowdeck).
9. **Full price from the first screen.** Show delivery and every fee on the answer card and in the basket. No line appears for the first time at confirm. Source: the inverse of S42, S43, S44.

## 4. Mistakes to avoid

1. **Drip pricing and basket sneaking.** Never add a fee, membership, tip or donation after the shopper has seen a total, and never pre-tick one. The CCPA fined Zepto for exactly this (S42, S43).
2. **Silent substitution when the shopper doesn't answer.** DoorDash lets the shopper choose for an unresponsive customer (S29), and some merchants write a swap rule into the item text (S31). For ShopHere, with blind users and a voice agent, an unanswered question has to mean "don't replace". This is already the rule in the spec ("It never swaps silently").
3. **Making people set substitutions item by item.** This took some Baymard test users more than 10 minutes (S11).
4. **A static Add button with no count.** Shoppers end up going back to the basket to check what went in (S9). The Jumia Food reviews report the same lack of feedback (S38).
5. **Changing a default the shopper relies on.** One user reported Zepto changing the default payment method (S45). ShopHere must never change payment, delivery window or substitution defaults without saying so in a visible line.
6. **Sending the shopper home right after they confirm.** Reported for Glovo (S49). Confirmation should land on the order's own screen.
7. **A banner-led home.** Reported for Instacart (S24). It also costs data on slow networks, where Konga's numbers show data cost matters (S41).
8. **Free-text notes as the only way to give structured details.** Reported for Jumia Food (S39). This one is a direct risk for ShopHere's voice-to-list flow: spoken details such as "the big one", "not too ripe" or "the 50 cl" must land in structured fields on the row, not in a note.

## 5. Recommendations for ShopHere screens

Screen names and component names match `docs/system/trust-and-ux.md` (C5, C7). The current prototype is `design/shophere-prototype.html`.

**Home, Market Day deals: Deal card.** The prototype's deal card (about line 2029) shows badge, name, shop, price, was-price, stock left, then "Add".
- Change the order to: name; size and unit ("5 kg bag"); price in Mono, with price per unit below it in `--c-ink-2`; was-price with the "was" read aloud; shop swatch and name; stock line; then the Add button.
- After the first tap, Add turns into the Stepper at full card width (48 px buttons, value between them) and a polite announcement reads "Local rice added, 1 in basket".
- Inferred: price before shop matches what the quick-commerce cards emphasise. The only evidence I have is a LinkedIn comment, which I did not cite, so test this order.

**Home: "Your usual".** Keep "Add all 4 · ₦6,450". Add a per-item stepper inside a "Change before adding" disclosure, so that reorder never forces all-or-nothing (S12).

**Results with comparison strip: Answer card.** Always show "You pay" (price plus delivery) as the largest number, and give the delivery fee its own line. Under the price, add one substitution line taken from the shop's reply, for example "If out of stock: Oja Fresh will ask you first." This turns F6 into something the shopper can see for each shop.

**Results: sticky bottom bar.** The prototype already has `.sticky-bar` (line 359).
- Make its text "3 items · 3 shops · ₦5,800 with delivery". Make "Go to basket" a 56 px primary button.
- Keep it above the bottom nav and clear of the 72 px mic, as the CSS already does with `margin-right`.
- When a total changes, update the bar's text only. Do not animate it.
- Inferred: an always-visible running total is the fix for the Jumia Food complaint (S38).

**Basket split by shop: Parcel card.**
- Add a **Delivery window** row to each parcel's description list, with a "Change" button that opens a bottom sheet. The sheet shows a date segmented control first (Today / Tomorrow / Sat 12), then window rows as radio buttons, each reading "2 pm to 4 pm · ₦300". Full windows stay in the list as disabled rows that say "Full" (S14, S15, S18, S20).
- Where the shop offers pickup, add **Pickup or door**, as a parcel-level choice. Jumia's pickup share (S40) suggests Nigerian shoppers are used to it.
- Stepper: at quantity 1 the minus button becomes "Remove bread from basket", using the bin icon and an Undo toast (S46, S48). Never show a disabled minus.

**Basket: substitution default.** Above the parcels, one row: "If a shop runs out: Ask me first" with a Change link. It opens a radio group of three options (pattern 6). Each item row gets a small "If out: ..." line that can override the default. Voice can set the default ("don't replace anything"), and the "What I heard" line echoes it back (S11, S25).

**Confirm + spoken receipt.** The read-back already lists every fee. Add one fixed line before "Place order": "Nothing else will be added. This is the full amount." It is the visible answer to F11. Read it aloud as part of the spoken receipt.

**Orders / what the agent did: Parcel card.**
- After "Place order", land here, not on Home (S49).
- On each parcel: the Stepper (Ordered, Packed, On the way, Delivered), then these actions: "Order these again" (S28), "Report a missing item" and, in a failed-delivery state, "Request redelivery" (S33).
- Add a timeline entry for every substitution question, saying who asked, what was offered and what the shopper said. An unanswered question is logged as "No reply, so nothing was replaced."
- If a shop cancels, show the refund line in the order card itself, for example "Refunded ₦1,900 to how you paid", following Chowdeck's automatic-refund pattern (S32). Do not hide it in a toast.

**Empty states.**
- Keep the prototype's empty basket ("Say what you need, or start with your usual", with Hold to talk and Add your usual).
- Add an empty state for no delivery windows ("No windows left today at Oja Fresh. Tomorrow from 9 am.") with a "Pick tomorrow" button.
- Add an empty state for no reorder history ("Your first order will show here, so you can order it again in one tap.").

**Data cost (all screens).** No banner carousel on Home. Product art stays as flat SVG illustrations, in line with the brief and Konga's data result (S41).

## 6. Could not verify

- **Mobbin, Page Flows, UI Sources and Screenlane screens: none viewed.** The sandbox proxy returned 403 for every fetch. Check by hand, logged in: the product tile and stepper in Blinkit, Zepto and Instacart; the basket bar in Swiggy Instamart and Getir; the multi-store cart in Instacart; tracking in Glovo and Bolt Food.
- **Every pixel size, colour and placement** ("56 px bar", "stepper replaces Add on the same tile") is unverified for all 13 apps. Section 3 marks these as inferred.
- **Getir, Swiggy Instamart, Blinkit:** no flow-level source read. Only fee and dark-pattern news (S42 to S45) was found.
- **Jumia and Konga checkout and delivery-option screens:** not seen. The 74% pickup figure (S40) comes from a third-party Substack and was not checked against Jumia's reports.
- **Chowdeck grocery substitutions:** no source found. The help pages cover refunds, redelivery and support-chat changes only.
- **Jumia Food:** whether the service still runs in Nigeria is not verified. Check this before treating it as a live reference. The design reviews cited are not company research.
- **Instacart tipping across stores:** two help-centre variants give different answers (S17 against S51). Not resolved.
- **Full text of the Baymard articles:** only the snippets were read. Recommended design details beyond those snippets are not verified.
