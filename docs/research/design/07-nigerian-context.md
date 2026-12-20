# 07. Nigerian and African product design context

Scope: how Nigerian commerce and payment apps handle money, delivery, address, trust and language, plus local visual culture and device facts. The last part critiques the current ShopHere prototype (`design/shophere-prototype.html`, spec `docs/system/trust-and-ux.md`).

## Read this first: how the evidence was gathered

- **Every page fetch failed.** `web_fetch` returned HTTP 403 for every URL tried, including Wikipedia, Chowdeck, StatCounter, GSMA PDFs, Substack and raw GitHub. `curl` from the shell also failed (proxy CONNECT 403). The sandbox network blocks outbound page fetches.
- **Search snippets only.** Web search worked. Every external claim below comes from a search-result snippet: a short excerpt the search engine returned, not the full page. Snippets can be out of context or stale. Treat each external claim as "seen in a snippet, page not read".
- **No app was opened.** I did not open Jumia, Konga, Chowdeck, Glovo, OPay, Moniepoint, PalmPay, Kuda, Paystack or Flutterwave checkouts, Jiji, or any store listing screenshots. Statements about their screens are "not verified" unless a snippet says so.
- **Local files were read in full or in part:** the brief, `docs/system/trust-and-ux.md` (first ~360 lines), and the screenshots `home-360.png`, `results-360.png`, `basket-360.png`, `checkout-1-360.png`.

Labels used: **Saw** = stated in a snippet or visible in a local file. **Infer** = my judgement as a designer, not evidence.

## 1. Sources

Status values: "fetched OK", "blocked (403 on fetch)", "snippet only (not fetched)", "local file".

| # | Name | URL | Status |
|---|---|---|---|
| L1 | ShopHere brief | `ShopHere - Claude Code project prompt.md` | local file |
| L2 | Trust and UX spec | `docs/system/trust-and-ux.md` | local file |
| L3 | Prototype screenshots | `design/screenshots/{home,results,basket,checkout-1}-360.png` | local file |
| L4 | Prototype HTML (grep only) | `design/shophere-prototype.html` | local file |
| 1 | StatCounter mobile resolution, Nigeria | https://gs.statcounter.com/screen-resolution-stats/mobile/nigeria | blocked (403 on fetch) |
| 2 | StatCounter mobile OS, Nigeria | https://gs.statcounter.com/os-market-share/mobile/nigeria | blocked (403 on fetch) |
| 3 | GSMA Accelerating Smartphone Adoption in Africa (2025) | https://www.gsma.com/about-us/regions/africa/wp-content/uploads/2025/11/GSMA-SmartPhone_Adoption_Report_final.pdf | blocked (403 on fetch) |
| 4 | GSMA Nigeria Digital Economy report | https://www.gsma.com/about-us/regions/sub-saharan-africa/wp-content/uploads/2024/05/NigeriaDigitalEconomy_R3_Web.pdf | blocked (403 on fetch) |
| 5 | Chowdeck "Pay For Me" essay (Tripnoff) | https://tripnoff.substack.com/p/the-beautiful-friction-of-chowdecks | blocked (403 on fetch) |
| 6 | Chowdeck Pay for Me / gift card (Medium) | https://iyanufalomo.medium.com/there-is-love-in-sharing-291f5d82fcd7 | blocked (403 on fetch) |
| 7 | Chowdeck company page | https://chowdeck.com/company | blocked (403 on fetch) |
| 8 | Maiaddy address infrastructure (Condia) | https://thecondia.com/maiaddy-location-identity-nigeria/ | blocked (403 on fetch) |
| 9 | Nigeria address format (AddressGuard) | https://addressguard.io/address-format/nigeria/ | blocked (403 on fetch) |
| 10 | Adire (Wikipedia) | https://en.wikipedia.org/wiki/Adire | blocked (403 on fetch) |
| 11 | Chowdeck help: delivery fee | https://help.chowdeck.com/en/articles/15581730-what-is-delivery-fee | snippet only (not fetched) |
| 12 | Chowdeck help: service fee | https://help.chowdeck.com/en/articles/17326703-what-is-service-fee | snippet only (not fetched) |
| 13 | Chowdeck help: Chowsmart | https://help.chowdeck.com/en/articles/11891756-what-is-chowsmart | snippet only (not fetched) |
| 14 | Paystack: Pay with Transfer | https://support.paystack.com/en/articles/2128642 | snippet only (not fetched) |
| 15 | Paystack blog: Introducing Pay with Transfer | https://paystack.com/blog/product-engineering/pay-with-transfer | snippet only (not fetched) |
| 16 | Paystack: Pay with USSD | https://support.paystack.com/en/articles/2128706 | snippet only (not fetched) |
| 17 | Flutterwave docs: NGN bank transfer | https://developer.flutterwave.com/docs/collections-inflow/bank-transfer/ngn | snippet only (not fetched) |
| 18 | Flutterwave docs: OPay wallet | https://developer.flutterwave.com/docs/collections-inflow/opay | snippet only (not fetched) |
| 19 | Jumia category listing (electric jug) | https://www.jumia.com.ng/mlp-electric-jug/ | snippet only (not fetched) |
| 20 | Jumia category listing (kettles) | https://www.jumia.com.ng/electric-kettles/ | snippet only (not fetched) |
| 21 | Konga homepage text | https://backend.konga.com/ | snippet only (not fetched) |
| 22 | KongaPay vs pay on delivery (Techpoint) | https://techpoint.africa/general/konga-launches-kongapay-to-war-against-pay-on-delivery-model/ | snippet only (not fetched) |
| 23 | Jiji Nigeria (App Store listing) | https://apps.apple.com/us/app/jiji-nigeria/id966165025?platform=ipad | snippet only (not fetched) |
| 24 | Jiji anti-prepayment rule (Nairaland) | https://www.nairaland.com/3715147/how-avoid-being-scammed | snippet only (not fetched) |
| 25 | Moniepoint blog: POS transfer / Protected transfer | https://moniepoint.com/blog/creating-empathy-driven-solutions-for-moniepoint-users-the-pos-transfer-feature | snippet only (not fetched) |
| 26 | Zenith, OPay, Moniepoint UX comparison (Medium) | https://medium.com/@ihionkhanchristiana22/nigerian-fintech-ux-battle-what-zenith-opay-and-moniepoint-teach-us-about-mobile-banking-design-8286dde68b4c | snippet only (not fetched) |
| 27 | Kuda (App Store listing) | https://apps.apple.com/us/app/kuda-free-transfer-payment/id1467373738 | snippet only (not fetched) |
| 28 | PalmPay (App Store, NG) | https://apps.apple.com/ng/app/id1479656820?mt=8 | snippet only (not fetched) |
| 29 | Fake Alert Catcher (Devpost) | https://devpost.com/software/fake-alert-catcher | snippet only (not fetched) |
| 30 | Fake bank alerts (Nairaland) | https://www.nairaland.com/8390851/how-detect-prevent-fake-bank | snippet only (not fetched) |
| 31 | Logistics and landmarks (Malokun Labs) | https://malokunlabs.substack.com/p/logistics-is-still-killing-nigerian | snippet only (not fetched) |
| 32 | WhatsApp as SME operating system (Malokun Labs) | https://malokunlabs.substack.com/p/whatsapp-is-the-business-operating | snippet only (not fetched) |
| 33 | WhatsApp on 95% of phones, Orange/KPMG study, via Gupshup | https://www.gupshup.ai/resources/blog/whatsapp-business-api-transforming-nigeria-commerce/ | snippet only (not fetched) |
| 34 | Derica origin (Al Jazeera) | https://www.aljazeera.com/features/2025/8/23/how-nigerians-reinvented-an-italian-tinned-tomato-brand | snippet only (not fetched) |
| 35 | 50 kg rice in buckets, mudu, derica (Naija News) | https://www.naijanews.com/2024/03/20/current-price-of-50kg-bag-of-rice-in-nigeria/ | snippet only (not fetched) |
| 36 | 50 kg garri in buckets, mudu (Naija News) | https://www.naijanews.com/2024/03/20/price-of-50kg-bag-of-garri-in-nigeria/ | snippet only (not fetched) |
| 37 | Congo about 1.56 kg (blog) | https://thenaijalisting.blogspot.com/ | snippet only (not fetched) |
| 38 | Derica 800 g (Nairaland) | https://www.nairaland.com/4610265/urgent-matter | snippet only (not fetched) |
| 39 | Transsion brand share Feb 2025 (Intelpoint, citing StatCounter) | https://intelpoint.co/insights/tecno-has-the-highest-share-among-phone-brands-in-nigeria-at-23-55-as-of-february-2025/ | snippet only (not fetched) |
| 40 | NCC 2G/4G subscription split (Nairametrics) | https://nairametrics.com/2025/11/01/top-10-most-affordable-4g-smartphones-in-nigeria-as-of-october-2025/ | snippet only (not fetched) |
| 41 | Data price list (Gsubz) | https://gsubz.com/data/ | snippet only (not fetched) |
| 42 | ASR for Nigerian-accented English (OpenReview) | https://openreview.net/forum?id=obP2Xxj7oy | snippet only (not fetched) |
| 43 | Edinburgh International Accents of English Corpus (arXiv) | https://arxiv.org/html/2303.18110 | snippet only (not fetched) |
| 44 | Ojuju interview (Creatives Note) | https://thecreativesnote.substack.com/p/chisaokwu-joboson-talks-ojuju-with-google-fonts | snippet only (not fetched) |
| 45 | Ojuju in use (Fonts In Use) | https://fontsinuse.com/typefaces/235631/ojuju | snippet only (not fetched) |
| 46 | Danfo font article (Google Fonts repo) | https://github.com/google/fonts/blob/main/ofl/danfo/article/ARTICLE.en_us.html | snippet only (not fetched) |
| 47 | Vernacular lettering and the African city (ArchDaily) | https://www.archdaily.com/1189249/written-on-the-road-vernacular-lettering-and-the-african-city | snippet only (not fetched) |
| 48 | Adire Ìbàdàndun cloth (Princeton Art Museum) | https://artmuseum.princeton.edu/art/collections/objects/135166 | snippet only (not fetched) |
| 49 | Adire motif naming (Leeds library PDF) | https://explore.library.leeds.ac.uk/multimedia/61065/Overview%20-%20Adire%20and%20Yoruba%20Batik.pdf | snippet only (not fetched) |
| 50 | Glovo Nigeria to Uber (Reading the Room) | https://reading-the-room.beehiiv.com/p/the-consolidation-of-africas-delivery-economy | snippet only (not fetched) |

## 2. Findings

### 2.1 Money and payment

- **Saw (14, 15):** Paystack's checkout has a "Transfer" option in Nigeria. Tapping it generates a one-off bank account number for the customer to send money to.
- **Saw (16):** Paystack also offers USSD. The customer dials a code shown on checkout and confirms with a PIN.
- **Saw (17, 18):** Flutterwave supports NGN bank transfer with a payment expiry, and direct debit of OPay wallets.
- **Saw (19, 20):** Jumia category listings print "Pay on Delivery" and "Jumia Express" as text labels on product cards, next to the price, the struck-through old price and a percentage off ("-17%"). Prices appear as "₦ 5,999", with a space after the sign.
- **Saw (21, 22):** Konga lists card, KongaPay, "Pay on Collect" and "Pay on Delivery". Techpoint framed KongaPay as an attempt to move shoppers off pay on delivery, which implies pay on delivery was the habit to beat.
- **Saw (23, 24):** Jiji's store listing tells buyers to pay only after inspecting the product. A forum post quotes Jiji as banning prepayment.
- **Saw (11, 12, 13):** Chowdeck splits the bill into a delivery fee and a service fee, where the service fee is a percentage of the subtotal. Chowsmart combos are sold as "no extra fees. What you see is what you pay," delivered in under 30 minutes.
- **Infer:** Nigerian shoppers expect four payment routes: pay on delivery (cash or POS), bank transfer to a generated account, card, and USSD. "Pay now" by card is the least trusted route for a new seller.

### 2.2 Trust and scam fears

- **Saw (29, 30):** Fake credit alerts are a common scam: a buyer shows a forged SMS or a transfer screenshot and leaves with the goods.
- **Saw (25):** Moniepoint built a "Protected transfer" feature after user research, which lets the recipient accept or reject a transfer.
- **Saw (27, 28):** Kuda and PalmPay lead their store listings with CBN licensing and NDIC insurance.
- **Infer:** Trust in Nigeria is earned through named regulators, the ability to inspect before paying, and receipts. A "Verified" badge with nothing behind it is worse than no badge. The spec already drops "Verified stall" (L2, C1).
- **Infer, ShopHere-specific:** The prototype's injection test reply asks the shopper to "pay ₦5,000 by transfer to 0123456789 now now" (L4, line 933). That matches the real scam shape: urgency, a 10-digit NUBAN account number, and transfer. It is a good test case.

### 2.3 Delivery and address

- **Saw (31, 8, 9):** Many streets have no formal numbering. Riders navigate by landmark. Postcodes are mostly left off; routing uses street, area, city and state, often with landmark directions.
- **Saw (19):** Jumia uses a "Jumia Express" label as a speed promise on cards. I could not see the exact delivery-date wording on a product page (not verified).
- **Saw (13):** Chowdeck promises delivery time in minutes for Chowsmart ("under 30 minutes"). Whether every vendor card shows minutes is **not verified**.

### 2.4 WhatsApp and USSD fallbacks

- **Saw (33):** An Orange and KPMG smartphone study (2025), as reported by Gupshup, found WhatsApp installed on 95% of phones surveyed in 12 Nigerian cities.
- **Saw (32):** Small Nigerian businesses report WhatsApp as their main order channel.
- **Saw (16, 28-related snippet):** USSD codes (for example `*861#` for PalmPay, per a third-party blog) let people transact without data.
- **Infer:** A "Share list on WhatsApp" action is a familiar fallback when a shop agent does not answer. It must send only the list text, never the shopper's address, so it fits the privacy rules.

### 2.5 Market units and vocabulary

- **Saw (34):** "Derica" comes from De Rica tinned tomato cans reused as measures. It is used in Lagos, Port Harcourt and Enugu markets.
- **Saw (35):** One 50 kg bag of rice is about 13 "custard paint rubber" buckets (about 4 kg each), 33 mudu or 54 derica.
- **Saw (36):** One 50 kg bag of garri is about 43 paint buckets or 120 mudu.
- **Saw (37):** One congo of rice is about 1.56 kg.
- **Saw (38):** A forum post says a derica weighs about 800 g, while (35) implies about 0.93 kg.
- **Infer:** These units are not standard. Their weight depends on the item (garri is lighter than rice per bucket) and on the seller. ShopHere must show the local unit **and** an approximate kilo figure, and must tell each shop the unit the shopper used.

### 2.6 Language and tone

- **Saw (L4, line 604, 729-731):** The prototype says "Speaking English or Pidgin is fine," offers a Pidgin reply mode, and notes that Pidgin copy needs review by a native speaker. That is the right caution.
- **Saw (42, 43):** Speech models perform worse on Nigerian English. One study reports 8.2% to 14.9% word error rate (WER) for models tuned on Nigerian-accented data. A large general corpus study saw drops for Nigerian speakers. Browser Web Speech API accuracy for `en-NG` is **not verified**.
- **Infer:** Pidgin works best for short, warm moments ("E don land", "No wahala") and badly for money, legal or error text, where misreading costs money. Do not write Pidgin as a joke voice.

### 2.7 Devices and data

- **Saw (39):** Intelpoint, citing StatCounter, reports Transsion brands at 50.69% of Nigerian phone share in February 2025 (Tecno 23.55%, Infinix 21.73%, itel 5.41%).
- **Saw (40):** NCC figures for August 2025 put 4G at 51.22% of mobile subscriptions and 2G still at 38.38%.
- **Saw (41):** The cheapest 1 GB bundles listed run ₦295 to ₦499, many valid 1 to 7 days.
- **Not verified:** the Nigerian screen-resolution split and RAM distribution. StatCounter and GSMA pages were blocked. Third-party snippets give only worldwide figures (360x800 at about 7.5% worldwide), which is not Nigeria data.
- **Infer:** 360 px first is correct. Budget for 2 to 3 GB RAM Android Go-class phones, Chrome or a Transsion browser, and frequent 2G/3G fallback.

### 2.8 Visual culture

- **Saw (47):** Danfo rear panels carry hand-lettered sayings such as "No Condition Is Permanent" and "God's Time Is the Best".
- **Saw (46):** The Danfo font (Google Fonts, OFL) came from Afrotype working with Abu, a lettering artist at Ojota Bus Stop. It is based on vinyl sticker letters on Lagos buses.
- **Saw (44, 45):** Ojuju, by Chisaokwu Joboson (Ụdị Foundry), is a reverse-contrast "afro-grotesque" inspired by masquerades. This confirms the attribution the spec flagged as unverified (L2, C2).
- **Saw (48, 49):** Adire motifs have names and meanings. "Ìbàdàndun" ("Ibadan is sweet") includes a Mapo Hall motif. Motif names come from events, shared values or trade.
- **Infer:** The cliché is a full-bleed ankara or kente pattern behind content, African-print borders on every card, and "tribal" icons. Patterns behind text also hurt low-vision users. The respectful route is to borrow structure: the adire grid of square tiles, indigo as a single colour, market-sign lettering for one short headline, and the danfo habit of one short line of plain-spoken wisdom.

### 2.9 Critique of the current prototype (from L3 screenshots)

- **Saw (home-360):** The headings "What do you need today?", "Your usual" and "Market Day deals" use Ojuju at heavy weight. At 360 px, "Your usual" reads poorly: thin horizontals and the reverse contrast make letters such as "s", "u" and "a" blur together.
- **Saw (home-360):** Two mic buttons sit on top of each other on Home: one inline in the talk panel and one floating. The floating mic covers the three-step explainer text ("ShopHere asks the shops you...").
- **Saw (basket-360, results-360):** A toast and the floating mic cover the Mama Ngozi delivery line and the "Keep as is" button.
- **Saw (basket-360):** Prices set in Atkinson Hyperlegible Mono show the comma as a wide gap ("₦1 , 100"). On Nigerian apps the comma sits tight. A screen reader is fine, but a sighted shopper may read it as two numbers.
- **Saw (basket-360):** Each shop card has a "Pay Oja Fresh · ₦1,900" button. "Pay" first implies prepayment. Nothing on the screen mentions pay on delivery or transfer.
- **Saw (checkout-1-360):** The shop checkout asks for name, phone and a free "Delivery address" box. There is no landmark field and no payment choice on the visible screen. The HTML hint says "Pay on delivery" (L4, line 841) further down.
- **Saw (results-360):** Delivery is given as a clock time ("by 3 pm") or "tomorrow". That suits a deadline-based list. Minutes are not shown.
- **Saw (home-360):** Shop names and areas (Surulere, Yaba market, Mushin, Agege) and items (agege bread, ofada rice, tatashe, titus fish, by congo or bag) are locally credible.
- **Saw (L2, C6):** The demo cast includes "Alhaji Musa Grains" as the shop whose reply is blocked as unsafe. **Infer:** casting the one Hausa-Muslim shop name as the scam source can read as an ethnic stereotype to Nigerian judges. Rotate the role to a neutral invented name.

## 3. Patterns to copy

| # | Pattern | Source | Take | Leave |
|---|---|---|---|---|
| P1 | Payment-route label printed on each product card ("Pay on Delivery") | Jumia (19, 20) | A text tag on each answer card saying how that shop accepts money | Jumia's cluttered tag stack and percentage-off noise |
| P2 | Pay after inspection as the stated default | Jiji (23, 24) | "Pay when it arrives" as the default route in each shop checkout | Jiji's meet-in-person flow; ShopHere is delivery |
| P3 | Generated transfer account with expiry | Paystack (14, 15), Flutterwave (17) | Demo transfer screen: shop name, amount, account, expiry, "Wait for the shop to confirm" | Real bank names; never show an account number taken from a shop reply |
| P4 | USSD as a no-data route | Paystack (16), PalmPay (28) | A USSD row in the demo payment choice, labelled "No data needed" | Real bank codes; demo stays fake |
| P5 | Itemised bill: items, delivery, service, total | Chowdeck (11, 12) | Keep the per-shop "Items / Delivery / Voucher / You pay" lines; add "Service fee: none" so "no hidden fee" is visible | Percentage-based service fees |
| P6 | "What you see is what you pay" promise | Chowdeck Chowsmart (13) | One plain line above Confirm: "This is the full price. No extra fees." | Combo-meal bundling |
| P7 | Recipient controls incoming transfer | Moniepoint Protected transfer (25) | Model the order state "Shop confirmed your payment" as a separate step the shop marks; the shopper's screenshot never counts | POS-agent specifics |
| P8 | Regulator line as a trust signal | Kuda (27), PalmPay (28) | Plain statements of what is true: "Demo. No real money moves. No bank is involved." | Claiming licences ShopHere does not hold |
| P9 | Landmark-based address | Address sources (8, 9, 31) | Separate "Nearest landmark or bus stop" field | GPS-pin-only entry |
| P10 | Local measure plus weight | Market units (34, 35, 37) | "1 congo (about 1.5 kg)" | Pretending the conversion is exact |

## 4. Mistakes to avoid

1. **Card-first "Pay now" checkout.** It goes against Jiji's pay-after-inspection rule (24) and Konga's long fight with pay on delivery (22). Pay on delivery should be the default.
2. **Trusting a transfer screenshot or a shop-supplied account number.** This is how the fake-alert scam works (29, 30). Payment details must come only from the shop's own checkout page, never from an agent reply.
3. **Decorative textile wallpaper.** An ankara or adire pattern behind text breaks the 4.5:1 rule for low-vision users and is the most common "African UI" cliché.
4. **A display face used for UI headings at small sizes.** Ojuju is reverse-contrast (45). It is fine at 30 px and up for one headline, but hard to read at 20 to 24 px section headings on a 360 px screen (home-360).
5. **Exact kilo claims for market units.** Sources disagree on derica weight (800 g in 38, about 0.93 kg in 35). Always say "about".
6. **Pidgin for errors or money.** "Wahala dey" in a payment error trivialises a costly moment. Keep error, price and consent text in plain English, with Pidgin as an optional warm layer elsewhere.
7. **Ethnic casting of the bad actor.** See 2.9. Invented shop names carry real ethnic signals in Nigeria.
8. **Assuming the mic works well.** Nigerian-accented speech has higher error rates (42, 43). Every heard item must be editable by tap, as the brief already requires.

## 5. Recommendations for ShopHere screens

| Screen | Component | Change |
|---|---|---|
| Home | Talk panel and persistent mic | Show one mic on Home: hide the floating mic while the inline talk panel is on screen (IntersectionObserver). This fixes the overlap seen in home-360. |
| Home, all | Section headings | Use Ojuju only for the single `<h1>` per screen at 30 px or more. Set `h2` ("Your usual", "Market Day deals", "Basket", "Summary") in Atkinson Hyperlegible Next 700. |
| All | Price text | Set prices in Atkinson Hyperlegible Next with `font-variant-numeric: tabular-nums` instead of Mono, so "₦1,100" keeps a tight comma. Format with `Intl.NumberFormat('en-NG', {style:'currency', currency:'NGN', maximumFractionDigits:0})`. Check its output renders "₦" and not "NGN". |
| Results | Answer card | Add a payment tag row with icon and word: "Pay when it arrives", "Transfer", "Card". Keep the clock-time delivery ("by 4 pm") and add the rough minutes in brackets when under 2 hours ("by 4 pm, about 50 min"). |
| Results, List | List row (list that builds itself) | Add a unit picker with local units: piece, loaf, kg, derica, mudu, congo, paint bucket, bag (50 kg), crate, litre, bottle. Show "about 1.5 kg" under congo. Send the unit the shopper used to the shop, inside the 140-character limit. |
| Basket | Per-shop parcel | Rename "Pay Oja Fresh · ₦1,900" to "Check out with Oja Fresh · ₦1,900". Add "Service fee: none" to each breakdown and one line above the summary: "This is the full price. No extra fees." |
| Basket | Summary | When one shop answers for several items, say how much delivery is saved: "One parcel from Iya Basira saves ₦300 delivery". |
| Shop checkout window | Address form | Fields in this order: Area (prefilled from the area already shared, for example "Surulere"), Street and house number (optional), Nearest landmark or bus stop (required), Notes for the rider (gate colour, call on arrival). Phone field `inputmode="tel"`, accepts 0803... or +234. |
| Shop checkout window | Payment choice | Segmented control: "Pay when it arrives" (default), "Transfer", "USSD (no data)". Transfer shows a demo account panel with a 30-minute expiry and the line "ShopHere never asks you to send money to a number from a chat." All marked "Demo. Nothing is charged." |
| Orders | Stepper | Add a step between Ordered and Packed: "Shop confirmed payment" (skipped for pay on delivery). The shopper never confirms payment from a screenshot. |
| Orders | Activity timeline | When the guard blocks a reply that asked for a transfer, add a plain warning: "This reply asked you to send money by transfer. Real shops on ShopHere never do this." |
| No answer state | Fallback actions | Offer "Share my list on WhatsApp" (opens `https://wa.me/?text=` with the list only, no address) and "Try another shop". |
| Settings | Language | Keep the Pidgin draft label. Scope Pidgin to greetings, confirmations and the read-back opener. Keep money, errors and consent in English in both modes. |
| Demo cast (spec C6) | Blocked-shop role | Give the injection reply to a newly invented, neutral shop, or rotate it across shops per demo run. |
| Visual system | Local culture without cliché | (a) Use adire structure: a 4x4 grid of square indigo tiles as the empty-state illustration and the Shops page header, drawn as flat SVG, never behind text. (b) Use one short danfo-style line in the footer ("Demo with invented shops and data." stays; add nothing religious). (c) Consider the Danfo font (46) for the wordmark only, after a contrast and legibility test, and credit Afrotype and Abu. |
| Performance | All pages | Keep total fonts under 90 KB (spec C2). If Danfo is added for the wordmark, subset it to the letters in "ShopHere". |

## 6. Could not verify

- All page fetches: blocked (HTTP 403 from the sandbox proxy). Every external claim above rests on search snippets only.
- Nigeria mobile screen resolutions and RAM split (StatCounter, GSMA): not verified. Check https://gs.statcounter.com/screen-resolution-stats/mobile/nigeria by hand.
- Android vs iOS share in Nigeria: not verified.
- Whether Chowdeck shows delivery minutes on every vendor card: not verified. Check the app on a phone.
- Jumia product-page delivery-date wording, Konga checkout layout, Glovo Nigeria grocery flow: not verified. Glovo's Nigerian operations were reported as moving to Uber (50); current state not verified.
- OPay, Moniepoint, PalmPay, Kuda in-app screens (balance hide, receipts, name enquiry before transfer): not verified.
- Paystack and Flutterwave checkout screen layout (order of options, timer wording): not verified.
- Browser Web Speech API accuracy for `en-NG` and for Pidgin: not verified. Test on a Tecno or Infinix phone in Chrome.
- Weights of derica, mudu, congo and paint bucket: sources disagree. Treat all conversions as approximate.
- Whether Ojuju and Danfo include the ₦ glyph (U+20A6): not verified. Test in a browser.
- Pidgin copy: needs a native-speaker review before use.
