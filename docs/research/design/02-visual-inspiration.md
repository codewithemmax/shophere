# 02. Visual inspiration: markets, receipts, signage and Nigerian commerce

Status: research note for phase 1. Written against the brief's hard rules: no green, teal or purple; no gradients, glass or blur; no emoji in the interface; text contrast 4.5:1; 48 px targets; 360 px Android first.

## How this was researched, and the big limitation

- **Every page fetch failed.** `web_fetch` returned HTTP 403 for every URL tried, including Wikipedia, GitHub and raw.githubusercontent.com. `curl` from the sandbox has no network (status `000`). So no page in this file was opened and read in full.
- What I did have: a web search tool that returns titles, URLs and short snippets. Every "Seen" line below comes from one of those snippets, or from the local screenshots in `design/screenshots/`. Snippets are short, so many details (exact sizes, colours, layouts) are **not verified**.
- Because of the no-slop rule ("cite only URLs you actually fetched"), every row in the sources table is marked **blocked**. I list a URL only if the search tool returned it. I invented no URLs. Before anyone quotes these sources publicly, open them by hand (section 6).
- Dribbble, Behance, Pinterest, Godly, Siteinspire, Land-book and Httpster showed up only as gallery or index pages in search. I could not open any single shot on them, so they appear here as leads, not evidence.
- Content from sources is paraphrased. Short quoted phrases are under 30 words.

## 1. Sources

All fetches returned HTTP 403. The "Evidence" column says what the search snippet gave me.

| # | Name | URL | Status | Evidence |
|---|---|---|---|---|
| 1 | It's Nice That: Barkas gives Kuda an identity "with the pace of Lagos" | https://www.itsnicethat.com/articles/barkas-kuda-graphic-design-project-131026 | blocked | snippet |
| 2 | Creative Review: Kuda rebrand by Barkas | http://www.creativereview.co.uk/digital-bank-kuda-rebrand-barkas/ | blocked | snippet |
| 3 | Barkas: Kuda project page | https://barkas.com/projects/kuda/ | blocked | snippet (image file names only) |
| 4 | Rebrand Gallery: Kuda 2026 | https://www.rebrand.gallery/bento/kuda | blocked | snippet |
| 5 | Google Fonts: Danfo article (GitHub) | https://github.com/google/fonts/blob/main/ofl/danfo/article/ARTICLE.en_us.html | blocked | snippet |
| 6 | A Type of Amigo: Danfo | https://atypeofamigo.com/fonts/danfo/ | blocked | snippet |
| 7 | Creatives Note: Seyi Olusanya of Afrotype | https://thecreativesnote.substack.com/p/seyi-olusanya-of-afrotype-on-getting-into-type | blocked | snippet |
| 8 | It's Nice That: The View From Lagos, type design | https://www.itsnicethat.com/articles/the-view-from-lagos-type-design-typography-graphic-design-041125 | blocked | snippet |
| 9 | It's Nice That: Nollywood movie poster nostalgia | https://www.itsnicethat.com/articles/the-view-from-lagos-nollywood-movie-poster-graphic-design-070225 | blocked | snippet |
| 10 | Caveat Emptor: Nigerian vernacular design archive | https://caveatemptorarchive.substack.com/p/part-documentation-part-celebration | blocked | snippet |
| 11 | Fonts In Use: Paystack Commerce website | https://fontsinuse.com/uses/33936/paystack-commerce-website | blocked | snippet |
| 12 | Paystack blog: brand characters and shape language | https://paystack.com/blog/engineering-design/shape-language | blocked | snippet |
| 13 | Paystack on Medium: The New Paystack (2016) | https://medium.com/@paystack/the-new-paystack-b58ce5f6cd74 | blocked | snippet |
| 14 | Chowdeck on the App Store | https://apps.apple.com/us/app/chowdeck-food-groceries/id1530676376 | blocked | snippet |
| 15 | Jiji Nigeria on the App Store | https://apps.apple.com/us/app/jiji-nigeria/id966165025 | blocked | snippet |
| 16 | BUCK: Picnic illustrations | https://buck.co/work/picnic-illustrations | blocked | snippet |
| 17 | A Hundred Monkeys: Oda | https://www.ahundredmonkeys.com/case-study/oda/ | blocked | snippet |
| 18 | Awwwards SOTD: re_grocery | https://www.awwwards.com/sites/regrocery | blocked | snippet |
| 19 | Awwwards nominee: BeeVrac | https://www.awwwards.com/sites/beevrac | blocked | snippet |
| 20 | Hugging Face DESIGN.md, on Gumroad's 2021 redesign (second-hand) | https://huggingface.co/spaces/ilhamdev/rembg/blob/main/DESIGN.md | blocked | snippet |
| 21 | Superdesign: brutalist e-commerce | https://superdesign.dev/styles/brutalism/ecommerce | blocked | snippet |
| 22 | Httpster: about | https://httpster.net/about/ | blocked | snippet |
| 23 | Dribbble: receipt tag | https://dribbble.com/tags/receipt-page | blocked | snippet (shot titles only) |
| 24 | Behance: Gromuse grocery app | https://www.behance.net/gallery/194163227/Grocery-Shopping-Delivery-App-UIUX-Design | blocked | snippet |
| 25 | Pinterest: receipt typography pin | https://fr.pinterest.com/pin/864057878506322966/ | blocked | snippet (alt text only) |
| 26 | Utsubo: 12 signals that drop trust | https://www.utsubo.com/blog/built-with-ai-trust-signals-2026 | blocked | snippet (headings list) |
| 27 | Paralect: 21 patterns that look AI-generated | https://www.paralect.com/blog/signs-of-ai-slop-in-design | blocked | snippet |
| 28 | DEV: making an AI-built site not look AI-generated | https://dev.to/motionmart/how-to-make-an-ai-built-website-not-look-ai-generated-1dg3 | blocked | snippet |
| 29 | daily.dev: LLM UI smells | https://daily.dev/posts/llm-ui-smells-and-how-to-avoid-them-yblk22brf | blocked | snippet |
| 30 | Night Marquee: AI-slop check | https://slop.nightmarquee.com/ | blocked | snippet |
| 31 | GitHub: anti-ai-default-ui | https://github.com/JaeSang1998/anti-ai-default-ui | blocked | snippet |
| 32 | The CSS Agency: fintech website examples | https://www.thecssagency.com/blog/fintech-website-design-examples | blocked | snippet |
| 33 | Godly, Siteinspire, Land-book (index pages) | https://godly.design/ , https://www.siteinspire.com/ , https://land-book.com/ | blocked | snippet (no relevant work found) |

Local evidence, opened and viewed: `design/screenshots/home-360.png`, `design/screenshots/results-360.png`, and the CSS tokens in `design/shophere-prototype.html`.

## 2. Findings

Each item has **Seen** (from the snippet or a screenshot), **Inferred** (my reading), **Take** and **Leave**.

**F1. Kuda rebrand by Barkas (sources 1 to 4).**
Seen: the snippets mention chunky geometric letterforms, a custom Naira sign, hand-drawn illustrations, and a typeface called Kuda Modena by Erkin Karamemet. Rebrand Gallery lists 4 colours and 2 typefaces. Barkas's image file names include "Naira-sign" and "UI-transactions".
Inferred: a major Nigerian brand treated the ₦ glyph as a design object.
Take: draw the ₦ on purpose. Check how it looks in the display face and in the body face at price sizes.
Leave: Kuda's colour is purple (sources 5 and 6 of the search). The brief bans purple.

**F2. Danfo typeface by Afrotype (sources 5 to 7).**
Seen: Danfo was made with Abu, a lettering artist at Ojota bus stop. It draws on the cut-out vinyl sticker lettering on Lagos danfo buses. It is a variable font with an "Element Shape" (ELSH) axis that changes the cut-outs inside each letter. It is released under OFL.
Inferred: the prototype already uses Ojuju, which `design/fonts/` holds. I believe Ojuju is also an Afrotype release (not verified here). Danfo comes from the same local typographic source and is louder.
Take: use Danfo only for shop wordmarks on partner shop sites, at 28 px or larger.
Leave: never set body, prices or buttons in Danfo. It is caps-only and decorative (source: the justfreefonts snippet), so it will not read well at small sizes or with low vision.

**F3. Nigerian vernacular signage and posters (sources 8 to 10).**
Seen: It's Nice That says self-taught sign painters' letterforms shaped a distinctly Nigerian typographic identity. It describes 90s Nollywood posters as "brilliantly garish". Caveat Emptor documents hand-painted signs on streets, buses, walls and markets, and notes they are now rare.
Inferred: a market board, meaning an item name on the left and a big price on the right in heavy type on a flat colour, is a familiar format for the audience.
Take: flat blocks of colour, heavy type, and price as the loudest element.
Leave: the garish layering of posters. It conflicts with screen reader order and with low-vision zoom.

**F4. Paystack (sources 11 to 13).**
Seen: the Paystack Commerce site used the typefaces A2 Boing Semibold and Graphik. The team chose large fonts and bold colours, inspired by Readymag and Framer, and noted that bigger fonts on mobile made browsing quick. Paystack has a mascot named "Chairman". The 2016 logo note says the rounded edges made the mark "friendlier without being too playful and cliché".
Take: large type on mobile is a deliberate choice, not a lack of density.
Leave: the mascot. A character in the voice flow would compete with the "what I heard" line.

**F5. Chowdeck and Jiji, Nigerian marketplaces (sources 14 and 15).**
Seen: Chowdeck's App Store text puts groceries ("Chowstore") next to restaurant meals, and its help page lists local markets. Jiji's App Store text says pay on delivery, inspect before you pay, and "just say no" if unhappy. A LinkedIn case study snippet (not in the table, not fetched) says scam fear is Jiji's top app-review complaint.
Take: put the trust promise in plain words on the screen where the money decision happens. For ShopHere that line is "Nothing is charged", followed by pay on delivery.
Leave: Jiji's classified-ad density. Not verified: what Jiji's screens actually look like.

**F6. Picnic illustrations by BUCK (source 16).**
Seen: BUCK made an illustration language owned by the brand, plus a set of "Foodie Friends" characters.
Take: a small set of flat product drawings in one style (loaf, tomato, oil bottle, garri bag). This fits the brief's "flat illustrations of your own".
Leave: characters. Picnic's colours and look are not verified.

**F7. Oda (source 17).** Seen: the name comes from "ode". The snippet gives no visual detail. Take: nothing visual until someone checks it by hand.

**F8. Awwwards grocery sites (sources 18 and 19).** Seen: re_grocery won Site of the Day for a package-free grocer. BeeVrac's agency says its site was built to "move, surprise and engage". Inferred: award sites favour motion and scroll effects. Take: little. Leave: motion as a goal. On low-end Android and with reduced motion turned on, it costs data and causes confusion.

**F9. Neo-brutalism (sources 20 to 22).**
Seen: a second-hand account says Gumroad's 2021 redesign used thick black borders, flat primary colours and offset drop shadows. Superdesign describes brutalist shops with hard-bordered product tiles, editorial type breaks, and one accent colour kept for hover and add-to-cart. Httpster describes its picks as having "typography with teeth".
Take: one accent colour reserved for the main action. Flat colour. Hard edges.
Leave: offset shadows and a border on every tile. See tell T3 below. The prototype already has the bordered-tile problem.

**F10. Receipts in galleries (sources 23 and 25).** Seen: Dribbble's receipt tag is full of "Daily UI 017 Purchase Receipt" concept shots. The Pinterest pin is a Freepik receipt template. Inferred: receipt UI is common as a concept and rare in shipped grocery apps (not verified). Take: the format (narrow column, rules, items with prices right-aligned, total). Leave: the zigzag torn edge and the barcode decoration.

**F11. Green grocery default (source 24).** Seen: the Gromuse case study explains its palette as nature-inspired greens and earth tones for freshness. Inferred: this is the category default, and the brief bans green. Leaving green out is also how ShopHere stands apart.

**F12. Fintech trust (source 32).** Seen: the best fintech sites show price and risk next to the action button, state legal status where decisions happen, and back every number with a source and date. Take: show the total, delivery fee and "Nothing is charged" next to the confirm button. Show "answered 3:21 pm" on every shop price.

**F13. The current prototype (local screenshots, viewed).**
Seen:
- Palette: paper `#F6F3EC`, ink `#14213D`, primary navy `#1B3A6B`, mic `#B23A0E`, highlight `#FFC72C`.
- Fonts: Ojuju for display, Atkinson Hyperlegible Next for body, Atkinson Hyperlegible Mono for prices and times.
- On `home-360.png`, almost every block is a rounded card with a 2 px ink border: the hero, Your usual, each deal, each department, each shop answer.
- On `results-360.png`, each shop answer card has its own bordered "Add" and "Why this shop?" buttons, plus two bordered thumb buttons.
- The floating "Hold to talk" mic sits over content. On home it covers the right end of the "Type your list instead" row. On results it covers the budget alert's buttons.
- On results, a dark "0 items in basket" toast covers the top of the shop answers.

Inferred: the palette and fonts are a strong, local base. The problems are the box-in-box structure, competing controls, and overlays. These match the tells in section 4.

## 3. Patterns to copy

1. **Price as the loudest element, set like a market board.** Item on the left, price right-aligned in heavy type. Source: F3 (sources 8 and 10).
2. **Receipt format for totals and read-back.** Narrow column, item rows, mono figures right-aligned, a thin rule, then the total. No torn edge. Source: F10 (sources 23 and 25).
3. **One accent colour reserved for the main action.** In ShopHere, mic orange `#B23A0E` for the mic and navy for Add and Confirm. Nothing else uses those fills. Source: F9 (source 21).
4. **A ₦ glyph drawn and checked on purpose.** Price sizes need tabular figures and a ₦ that looks right in both faces. Source: F1 (sources 1 and 2).
5. **Local display type for shop identity only.** Danfo or Ojuju for partner shop wordmarks, Atkinson for everything that must be read. Source: F2 (sources 5 and 6).
6. **The trust line sits next to the money action.** "Nothing is charged. Pay the shop on delivery." goes beside the confirm button, not on a policy page. Sources: F5 (source 15) and F12 (source 32).
7. **Large type on mobile on purpose.** Sources: F4 (source 11).
8. **An owned set of flat product drawings in one style.** Source: F6 (source 16).

## 4. Mistakes to avoid, including AI-slop tells

AI-slop tells. Each one is backed by at least one snippet, and some of these sources say outright that the tells are evidence, not proof:

- **T1. Blue-to-purple gradient, glowing blobs or "orbs".** Sources 26 and 31, plus the Cloudspress article (search only). Already banned by the brief.
- **T2. Default fonts: Inter, Geist, Space Grotesk, Instrument Serif, or one italic serif word inside a sans headline.** Sources 26, 28 and 30. The prototype avoids these.
- **T3. A border around every section and every item inside it (boxes in boxes).** Source 27; nested bordered cards also appear in source 29. **The prototype currently shows this tell** (F13).
- **T4. A small label or pill above every heading, including mono "eyebrow" labels.** Sources 28, 29 and 30. Keep mono for figures and times only.
- **T5. A centred hero with a generic headline, two buttons with arrows, then three equal icon cards.** Sources 26, 28 and 31.
- **T6. Pulsing or glowing "live" dots on things that are not changing.** Source 29. Use motion only when a shop's answer actually arrives.
- **T7. Emoji as icons or emoji-prefixed headings.** Sources 26 and 29. Already banned.
- **T8. Plastic 3D illustration.** Source 26 (heading "The Plastic AI Illustration").
- **T9. Cream page background as an unexamined default.** Source 28 lists it. The prototype uses `#F6F3EC`. Keep it only if the choice is deliberate, meaning paper for the receipt and board look. Otherwise test a plain white page with navy blocks.
- **T10. Body text under 14 px, tinted icon tiles on every row.** Sources 30 and 31.

Other mistakes:

- **M1. Floating controls over content.** The mic and the toast cover buttons (F13). That breaks WCAG 2.2 "Focus Not Obscured" for keyboard and switch users. That last point is my inference from the screenshots, not tested yet.
- **M2. Too many equal-weight buttons per answer.** Each answer shows Add, Why, thumb up and thumb down. That is 4 targets of similar weight per answer on a 360 px screen.
- **M3. Copying a neighbour brand's look.** Kuda is purple and Gromuse is green, both banned. The brief also says not to copy any brand.
- **M4. Award-site motion.** F8. It costs data on slow connections and fights reduced-motion settings.
- **M5. Decorative receipt clichés (zigzag edge, fake barcode).** F10. They add images or CSS weight and mean nothing to a screen reader.

## 5. Recommendations for ShopHere screens

| Screen | Component | Change |
|---|---|---|
| All screens | Mic dock | Move "Hold to talk" out of the floating position into a fixed bottom bar that reserves its own height (about 72 px) above the tab bar, so nothing scrolls under it. Mic orange stays the only orange fill. Fixes M1. |
| All screens | Toast | Show toasts above the mic dock, inside the reserved area, never over content. Keep them in a polite live region. |
| All screens | Surfaces | Drop the border from most cards. Group with spacing and 1 px rules (`--c-line`) instead. Keep a 2 px border only on things you can act on (inputs, secondary buttons) and on the receipt. Fixes T3. |
| Home | Hero | Replace the boxed hero with a flat navy band: one Ojuju line ("What do you need today?"), the example sentence in body type, and "Type your list instead" as a full-width secondary button. The mic lives in the dock, not in the band. |
| Home | Market Day deals | Change the 2-column bordered cards into a price-board list: item and shop on the left, price in large Ojuju on the right, the old price struck through below it, and an "Add" button of at least 48 px. One row per deal. This reads faster at 360 px and on zoom. Pattern 1. |
| Home, Basket | Your usual | Show it as a receipt strip: item rows with mono prices right-aligned using tabular figures, a rule, then one "Add all 4 · ₦6,450" button. Pattern 2. |
| Results | Shop answer row | Each answer is one row: shop colour square, shop name, "You pay ₦2,200", delivery time, and "answered 3:21 pm". Keep one primary "Add" button. Put "Why this shop?" in a text link. Move thumbs to one "Was this list right?" question at the end. Fixes M2; pattern from F12. |
| Results | Best price mark | A flat yellow `#FFC72C` label with an icon and the words "Best price", one per item, no rotation. "No stock", "Did not answer" and "Blocked as unsafe" use the same label shape with their own icon and word. |
| Confirm | Spoken receipt | A real receipt panel: shop name, items, delivery fee, total, then "Nothing is charged. Pay the shop on delivery." directly above the Confirm button. "Read it to me" is a secondary button. Patterns 2 and 6. |
| Orders | What the agent did | A ledger: time in mono on the left, the action in plain words, the shop name, and "what was shared". Separate rows with rules, not cards. |
| Partner shop sites | Wordmark and header | Each of the 5 or 6 shops gets a sign-painter header: flat shop colour block with the name in Danfo (or an Ojuju weight), 28 px or larger. Body text stays in Atkinson. Pattern 5. |
| All screens | Product images | Commission one set of flat drawings in a single style, about 12 staples, as inline SVG. No photos are needed for the demo. Pattern 8. |
| Design system | Naira | Test ₦ in Ojuju, Atkinson Next and Atkinson Mono at 16, 24 and 40 px. If any face falls back to another font for ₦, subset a ₦ glyph from a face that has one. Pattern 4. |

## 6. Could not verify (check by hand)

- **Every source above.** Open each URL in a normal browser and confirm the snippet's claim. Sandbox fetches were blocked (403).
- Not verified: the actual look of Chowdeck, Jiji, Jumia and Konga screens. App Store and Play Store screenshots could not be opened.
- Not verified: Kuda Modena details, the Kuda palette beyond "purple-led", and how Barkas drew the Naira sign.
- Not verified: the Gumroad 2021 details. They come second-hand from a Hugging Face file, not from Gumroad.
- No specific works on Dribbble, Behance, Pinterest, Godly, Siteinspire, Land-book or Httpster were opened. The brief's target of 12 or more named references with links still needs a person with a logged-in browser. Search terms to use: "receipt UI", "price board", "market signage", "Lagos", "Naira", "grocery list app".
- Not verified: whether Ojuju is an Afrotype release, whether each bundled font has a native ₦ glyph (fontTools is not installed here), and Danfo's legibility at 28 px for low-vision users.
- Not verified: Mobbin and Pageflows. They were not tried because both need a login.
- The overlap problems in F13 come from full-page screenshots. Check them on a real 360 px Android phone with TalkBack and a keyboard before acting on M1.
