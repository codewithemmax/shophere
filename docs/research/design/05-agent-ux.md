# 05. Agent and AI UX patterns for ShopHere

Scope: how ShopHere shows what its agent is doing and did, asks before acting, explains picks, streams shop answers, shows uncertainty, handles blocked replies, and supports undo. Also how to keep the AI parts from looking like generic "AI" product design.

Read with: the brief (`ShopHere - Claude Code project prompt.md`), `docs/system/trust-and-ux.md` (the spec), `design/shophere-prototype.html` (the prototype).

## How this was researched, and the limit you must know

- Page fetching was blocked for every URL tried. `web_fetch` returned HTTP 403 for pair.withgoogle.com, microsoft.com (HAX), shapeof.ai, nngroup.com, raw.githubusercontent.com and en.wikipedia.org. `curl` from the shell failed with "CONNECT tunnel failed, response 403". The sandbox proxy blocks outbound fetches.
- Web search worked. Every finding below comes from the **search-result snippet** for the listed URL: the title and a short excerpt returned by the search engine. I did not read the full pages.
- So every row in the sources table is marked **blocked** (page not fetched) with "snippet seen". No source is marked "fetched OK", because none was.
- Wording from sources is paraphrased. Short phrases in quotes are from the snippet itself.
- Before anyone quotes these sources publicly, open each URL and check the claim. Section 6 lists what matters most.

---

## 1. Sources

| # | Name | URL | Status |
|---|---|---|---|
| S1 | Microsoft HAX, G11 "Make clear why the system did what it did" | https://www.microsoft.com/en-us/haxtoolkit/guideline/make-clear-why-the-system-did-what-it-did/ | blocked; snippet seen |
| S2 | Microsoft HAX, Pattern 11A Local explanations | https://www.microsoft.com/en-us/haxtoolkit/pattern/g11-a-local-explanations/ | blocked; snippet seen |
| S3 | Microsoft HAX, G9 Support efficient correction | https://www.microsoft.com/en-us/haxtoolkit/guideline/support-efficient-correction/ | blocked; snippet seen |
| S4 | Microsoft HAX, Pattern 9C Undo automated actions | https://www.microsoft.com/en-us/haxtoolkit/pattern/g9-c-undo-automated-actions/ | blocked; snippet seen |
| S5 | Microsoft HAX, G8 Support efficient dismissal | https://www.microsoft.com/en-us/haxtoolkit/guideline/support-efficient-dismissal/ | blocked; snippet seen |
| S6 | Microsoft HAX, G16 Convey the consequences of user actions (and patterns 16A, 16B) | https://www.microsoft.com/en-us/haxtoolkit/guideline/convey-the-consequences-of-user-actions/ | blocked; snippet seen |
| S7 | Microsoft HAX, G17 Provide global controls | https://www.microsoft.com/en-us/haxtoolkit/guideline/provide-global-controls/ | blocked; snippet seen |
| S8 | HAX 18 guidelines poster (G1, G2 wording) | https://www.microsoft.com/en-us/research/uploads/prod/2019/03/AI_Guidelines_Poster_PrintQuality.pdf | blocked; snippet seen |
| S9 | Guidelines list, G10 "Scope services when in doubt" wording | https://api.designprinciplesftw.com/collections/guidelines-for-human-ai-interaction | blocked; snippet seen |
| S10 | Google PAIR Guidebook, chapters index | https://pair.withgoogle.com/guidebook/chapters | blocked (403); snippet seen |
| S11 | Google PAIR Guidebook, Feedback + Control | https://pair.withgoogle.com/guidebook-v2/chapters/feedback-controls | blocked; snippet seen |
| S12 | shapeof.ai, Action plan | https://www.shapeof.ai/patterns/action-plan | blocked (403); snippet seen |
| S13 | shapeof.ai, Stream of Thought | https://www.shapeof.ai/patterns/stream-of-thought | blocked; snippet seen |
| S14 | shapeof.ai, Footprints | https://www.shapeof.ai/patterns/footprints | blocked; snippet seen |
| S15 | shapeof.ai, Verification | https://www.shapeof.ai/patterns/verification | blocked; snippet seen |
| S16 | shapeof.ai, Caveat | https://www.shapeof.ai/patterns/caveat | blocked; snippet seen |
| S17 | shapeof.ai, Filters | https://www.shapeof.ai/patterns/filters | blocked; snippet seen |
| S18 | NN/g, The Proliferation and Problem of the Sparkles Icon | https://www.nngroup.com/articles/ai-sparkles-icon-problem/ | blocked; snippet seen |
| S19 | NN/g, Icon Usability | https://www.nngroup.com/articles/icon-usability/ | blocked; snippet seen |
| S20 | NN/g, Designing AI Agents: 4 Lessons from China's Qwen Agent (summary shown on topic page) | https://www.nngroup.com/articles/designing-ai-agents/ | blocked; snippet seen |
| S21 | NN/g, AI Agents as Users | https://www.nngroup.com/articles/ai-agents-as-users/ | blocked; snippet seen |
| S22 | Smashing, Designing Agentic AI: Practical UX Patterns for Control, Consent, and Accountability (Feb 2026), via daily.dev summary | https://daily.dev/posts/designing-for-agentic-ai-practical-ux-patterns-for-control-consent-and-accountability-smashing--toj1qyuzf | blocked; snippet seen |
| S23 | Smashing, Identifying Necessary Transparency Moments in Agentic AI, Part 1 (Apr 2026) | https://www.smashingmagazine.com/2026/04/identifying-necessary-transparency-moments-agentic-ai-part1/ | blocked; snippet seen |
| S24 | Smashing, Making Immersive LLM Chat Experiences More Accessible (Nov 2026), via daily.dev summary | https://daily.dev/posts/making-immersive-llm-chat-experiences-more-accessible-ofszdv65w | blocked; snippet seen |
| S25 | Smashing, Designing Stable Interfaces for Streaming Content (May 2026) | https://www.smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/ | blocked; snippet seen |
| S26 | OpenAI Operator System Card | https://openai.com/index/operator-system-card | blocked; snippet seen |
| S27 | Operator system prompt as published by a third party (not official) | https://aiengineerguide.com/til/openai-operator-prompt/ | blocked; snippet seen |
| S28 | OpenAI, Buy it in ChatGPT: Instant Checkout and ACP | https://openai.com/index/buy-it-in-chatgpt/ | blocked; snippet seen |
| S29 | Kleio, ChatGPT Shopping after Instant Checkout (third party) | https://www.kleio.ai/article/chatgpt-shopping | blocked; snippet seen |
| S30 | Anthropic, Use Claude in Chrome safely | https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely | blocked; snippet seen |
| S31 | Anthropic, Mitigating prompt injections in browser use | https://www.anthropic.com/research/prompt-injection-defenses | blocked; snippet seen |
| S32 | Perplexity, Shop like a Pro (launch post) | https://www.perplexity.ai/hub/blog/shop-like-a-pro | blocked; snippet seen |
| S33 | Lifehacker AU, Google rolling out agentic checkout | https://au.lifehacker.com/ai/116552/news/google-is-rolling-out-agentic-checkout-to-make-your-purchases-for-you | blocked; snippet seen |
| S34 | AP2 specification (Agent Payments Protocol) | https://ap2-protocol.org/ap2/specification/ | blocked; snippet seen |
| S35 | martech.zone, What is AP2 (third-party summary of mandates) | https://martech.zone/acronym/ap2/ | blocked; snippet seen |
| S36 | accessibility.build, Accessible AI chat interfaces | https://accessibility.build/guides/accessible-ai-chat | blocked; snippet seen |
| S37 | NN/g, Designing AI Products and Features: Study Guide | https://www.nngroup.com/articles/designing-ai-study-guide/ | blocked; snippet seen |
| S38 | kindatechnical.com, Trust and transparency lesson (cites Bansal et al. 2021) | https://www.kindatechnical.com/explainable-ai/lesson-7-trust-and-transparency.html | blocked; snippet seen |

Tried and returned nothing usable: `https://pair.withgoogle.com/guidebook/`, `https://pair.withgoogle.com/chapter/explainability-trust/`, `https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/`, `https://www.nngroup.com/articles/ai-agents/` (all 403).

---

## 2. Findings

Each finding has **Seen** (what the snippet says) and **Inferred** (my reading for ShopHere).

**F1. Explanations should be local, per decision.** Seen: HAX G11 asks systems to let the user see why they behaved as they did, and says an explanation can be global (the whole system) or local (one output) (S1). Pattern 11A applies when a user needs to understand one particular decision (S2). One example: Pinterest shows an explanation on each recommended Pin. Inferred: "Why this shop?" on each answer card is the right granularity. A general "How ShopHere ranks" page is the global layer.

**F2. Correction and dismissal must be cheap.** Seen: G9 says make it easy to edit, refine or recover when the AI is wrong (S3). G8 says make it easy to dismiss a voice assistant that triggers by mistake (S5). Pattern 9C says that if the AI needs frequent correction, let users switch the feature off (S4). Inferred: every voice-built list row needs a one-tap remove and edit. The mic needs a visible "Stop" and "Start again". Settings needs a switch that turns voice-to-agent off entirely.

**F3. When unsure, narrow the service instead of guessing.** Seen: G10 says to disambiguate, or reduce the service, when the system is uncertain about the user's goal (S9). One glossary summary gives the example of offering three suggestions instead of auto-completing one (not verified against HAX itself). G2 says to make clear how well the system can do what it does (S8). Inferred: for a mis-heard word ("gary"), show two or three candidates as buttons. Do not show a percentage.

**F4. Show consequences before and after an action.** Seen: G16 has a feedforward pattern (16A, before the action) and a feedback pattern (16B, after the action) (S6). Inferred: the consent sheet is feedforward ("These 3 shops will get this exact text"). The toast "Oja Fresh asked. Undo" is feedback.

**F5. Global controls over what the AI collects.** Seen: G17 gives the example of restricting what information an app collects (S7). PAIR's Feedback + Control chapter says to give users control over parts of the experience and let them opt out of giving feedback easily (S11). Inferred: the spec's Settings > What ShopHere remembers matches this. Thumbs feedback must stay optional and never block the flow.

**F6. Show the plan before running it.** Seen: shapeof.ai's Action plan pattern has the AI lay out its intended steps before it runs, so users can confirm or adjust (S12). Inferred: the consent sheet should read as a short plan. "1. Ask 4 shops for: bread x2, tomatoes 1 kg, palm oil 1 L. 2. Compare totals with delivery. 3. Show you the cheapest that delivers before 5 pm. Nothing is ordered."

**F7. Keep a trace, and match its depth to the mode.** Seen: Stream of Thought shows the plan, the tools called and the checks made (S13). Footprints has a "verifying mode" for audits that shows which sources were used, what steps were taken and whether sensitive data was handled correctly (S14). Inferred: the shopper sees a short timeline in Orders, and the Judge view shows the full footprint with sent text, reply and guard result. The spec's A5 log already has these fields.

**F8. Verify only where the stakes are high.** Seen: shapeof.ai Verification says low-risk steps such as running a search do not need verification, because the friction costs more than the risk (S15). OpenAI's Operator prompt, as published by a third party, tells the agent to confirm before the final step with side effects, such as submitting a purchase, and not to confirm before adding to cart (S27). The Operator system card lists "confirmation prompts before critical actions" (S26). Inferred: ShopHere should confirm at two points only: sending to shops for the first time, and placing an order. Adding to the basket gets an Undo, not a dialog.

**F9. Two-step authorisation for buying: intent, then cart.** Seen: AP2 describes "Human Present" and "Human Not Present" flows (S34). A third-party summary says that with a person present, the agent captures an intent from the request, presents a cart, and the user approves that cart before payment (S35). Google's agentic checkout asks permission first and buys only after the user confirms shipping and payment details (S33). Inferred: ShopHere's "intent" is the list plus budget plus deadline. The "cart" is the Confirm card. The Confirm card should show the intent next to the cart ("You said under ₦6,000, before 5 pm. This order: ₦5,800, by 4 pm"). Then a mismatch is visible before payment. ShopHere does not need AP2 itself; the demo has no payments.

**F10. Shopping agents moved purchase back to the merchant.** Seen: ChatGPT Instant Checkout launched for single-item purchases from Etsy sellers (S28). A third-party article says that on 24 March 2026 OpenAI deprioritised Instant Checkout, and the purchase now ends on the merchant site (S29, not verified against OpenAI). Perplexity's launch post describes research and purchase in one place (S32). Inferred: ShopHere's choice, where each shop runs its own checkout window and is the only place a name is typed, matches where the market went. Keep it.

**F11. Untrusted content can carry instructions.** Seen: Anthropic says attackers hide instructions in web pages, emails or form fields, and the user may never see them (S30, S31). Claude in Chrome runs one classifier on incoming content and one on every action before it runs; a flagged action is blocked or paused for approval (S30). Inferred: ShopHere's guard should also work at two layers: check the shop reply on the way in, and check the next action on the way out. When it blocks, the UI must say so and show the reason (spec state "Blocked as unsafe").

**F12. Too much transparency backfires.** Seen: Smashing (Yocco) names a "Data Dump" failure, where a constant stream of updates causes notification blindness and users lack context when something breaks (S23). Inferred: do not announce every shop reply to a screen reader. Batch the announcements and give one summary at the end. The spec's "at most every 2 s" rule fits this.

**F13. Six named agent patterns.** Seen: a summary of the Smashing Feb 2026 article lists Intent Preview, Autonomy Dial, Explainable Rationale, Confidence Signal, Action Audit and Undo, and Escalation Pathway (S22). Inferred: ShopHere already has Intent Preview (the consent sheet), Rationale ("Why this shop?") and Audit (the timeline). It lacks an explicit Undo window after an order, and a clear Escalation path ("Call the shop" or "Ask a shop one question").

**F14. Streaming text breaks screen readers if wired naively.** Seen: an accessibility guide says pointing aria-live at a streaming element makes the screen reader speak partial half-words; the fix is silent streaming and one announcement when done (S36). The Smashing piece (via summary) recommends one dedicated live region and announcing only after streaming finishes (S24). Smashing also covers layout shift and motion preferences in streaming UIs (S25). Inferred: arriving answer cards must not push the focused element down. Reserve each card's slot with an "Asking..." placeholder of the same height.

**F15. Sparkle icons are ambiguous.** Seen: NN/g says the sparkles icon has no standard meaning (S18) and that most icons need text labels (S19). Inferred: ShopHere uses no AI icon at all. Agent actions are labelled with verbs: "Ask shops", "Compare", "Why this shop?".

**F16. Agents on familiar patterns, with care for personal data.** Seen: NN/g's Qwen study lists four lessons: support discoverability, reuse familiar patterns, handle personal data carefully, protect user autonomy (S20). NN/g also says agents now use interfaces like humans do, which raises the value of accessible markup (S21). Inferred: this supports the brief's "voice never replaces the buttons" rule. The same semantic HTML that helps screen readers also helps shop agents and judges' tools.

---

## 3. Patterns to copy

| # | Pattern | Source | Take | Leave |
|---|---|---|---|---|
| P1 | Local explanation on each pick | HAX G11, 11A (S1, S2) | One "Why this shop?" per answer card, built from data: price with delivery, runner-up gap, deadline check | Feature-importance bars or token probabilities (the AlphaCode example); shoppers do not need model internals |
| P2 | Action plan before running | shapeof.ai (S12) | Numbered 3-step plan in the consent sheet, ending "Nothing is ordered" | Long editable plans; for 4 shops and one list, a fixed 3-step plan is enough |
| P3 | Confirm only at side effects | Operator card and prompt (S26, S27), shapeof.ai Verification (S15) | Two confirm gates: first send to shops, and place order. Basket adds get Undo | Watch mode and takeover; ShopHere never drives a browser |
| P4 | Intent next to cart | AP2 (S34, S35), Google agentic checkout (S33) | Confirm card shows "You asked" (budget, deadline, items) beside "This order" | Signed mandates and cryptography; out of scope for a static demo |
| P5 | Feedforward and feedback | HAX G16 (S6) | Before: exact text and shop list. After: toast with Undo and a timeline entry | Explaining how feedback trains a model; ShopHere's learning is a small local table |
| P6 | Two-layer injection guard, visible when it fires | Claude in Chrome (S30, S31) | Check reply in, check action out; show "Blocked as unsafe" with the reason and the quoted reply | A silent block; the shopper must see that a shop's answer was dropped |
| P7 | Footprints for audit | shapeof.ai (S14, S13) | Judge view: exact sent text, char count, reply, guard result, "never sent" line | Showing raw model reasoning text; it is long and can leak prompt details |
| P8 | Disambiguate instead of guess | HAX G10, G2 (S9, S8) | "Did you mean: garri / gari flakes / something else" as 48 px buttons | Numeric confidence ("82%"); hard to read aloud and not meaningful to shoppers |
| P9 | Silent streaming, one announcement | accessibility.build (S36), Smashing (S24, S25) | One live region; batched updates; final summary; reserved card slots | aria-live on the whole answers container |
| P10 | Text labels, no AI icon | NN/g (S18, S19) | Verb labels on every agent control | Any sparkle, wand, orb or "AI" badge |

---

## 4. Mistakes to avoid

1. **Confirm fatigue.** A dialog for every step trains people to tap "Yes" without reading. Operator's published prompt says not to confirm cart adds (S27). The spec already replaced three per-shop modals with one sheet (trust-and-ux.md C1, "Shop consent"). Keep it at two gates.
2. **The data dump.** A shop-by-shop stream of announcements causes notification blindness (S23). For screen reader users it also drowns the "what I heard" line.
3. **Explanations as decoration.** A snippet on kindatechnical.com (S38) cites Bansal et al. (2021): explanations raised acceptance whether the AI was right or wrong (not verified against the paper). Inferred risk: a fluent "Why this shop?" can make a wrong pick more convincing. The spec's rule that the template comes from comparison data, and wins over model wording, is the guard (A4).
4. **Caveats as the only safety.** shapeof.ai says it is unclear whether caveats ("AI can make mistakes") build any skepticism (S16). Do not rely on a disclaimer line. Rely on the visible intent-versus-cart check and the confirm gate.
5. **Silent blocking or silent timeouts.** If a shop's reply is dropped and the card just disappears, the shopper thinks the shop had no stock. Show "Blocked as unsafe" and "No answer in 120 s" as separate badges, as the spec lists.
6. **Numeric confidence on prices.** A price is a fact from the shop, not a prediction. A confidence score would suggest ShopHere is guessing the price. Show uncertainty only where ShopHere does guess: the speech transcript and the item match ("Closest match: Golden Penny semovita 1 kg. You said 'semo'").
7. **"Magic" language and AI theatre.** Words like "magic", "smart", "AI-powered" and "let AI handle it" say nothing about what happens (S18 on sparkles; NN/g's study guide (S37) links an article titled "'Powered By AI' Is Not a Value Proposition"). Animated "thinking" orbs and shimmer text also break the brief's no-gradient, no-glass rule.
8. **Autonomy dial by default.** S22 lists an Autonomy Dial. For ShopHere, an "auto-order" setting would break the brief's rule that the agent never orders without an explicit confirm. Offer only the spec's "Ask without confirming each time" for *enquiries*, off by default. Never offer it for orders.

---

## 5. Recommendations for ShopHere screens

Prototype element IDs refer to `design/shophere-prototype.html`.

**Listening screen, "What I heard" line (`#heard-line`) and list rows**
- R1. When a recognised word maps to more than one product, show the row with the amber `alert warn` style already used (prototype line ~1288) plus 2 or 3 candidate buttons and "Something else". Today it asks one yes/no question ("Did you mean garri?"). (P8, S9)
- R2. Keep "Stop" and "Start again" visible while listening. Add "Turn off voice" in Settings > Talking (G8, G17).

**Consent sheet (`#dlg-consent`, heading "Ask these shops?")**
- R3. Add a 3-line plan above the shop toggles: "1. Ask the shops you tick. 2. Compare totals with delivery. 3. Show you the best. Nothing is ordered." (P2)
- R4. Keep the exact request text with its character count and the "Never sent" line. This is the feedforward for HAX G16.

**Results, shop answers (`#answers-region`, `#strip`)**
- R5. Render one placeholder card per asked shop at once, in a fixed slot, with status badge "Asking" (icon plus word). Replace it in place when the answer arrives. No reflow above the focused element. Under reduced motion, no entry animation. (P9, S25)
- R6. Add a "Stop asking" button in the strip header while `aria-busy="true"`. Shops still waiting show "Not asked: you stopped". (G8)
- R7. One `role="status"` region outside the strip. Announce at most every 2 s, then once: "4 of 5 shops answered. 1 blocked as unsafe. Best total ₦5,800 at Oja Fresh." (F12, F14)
- R8. Blocked card: badge "Blocked as unsafe", one line "This answer tried to give ShopHere instructions, so it was not used", and a `<details>` "See what the shop sent" showing the raw reply as escaped plain text. (P6)

**Results, answer card and "Why this shop?" (`#dlg-why`)**
- R9. Keep the data template from spec A4. Add a final line, "What would change this: if Iya Basira drops ₦100, it would be first." This is a what-if explanation in the sense of HAX Pattern 11G (seen in search results only). Build it only if the numbers are cheap to compute.

**Confirm screen (`#screen-confirm`, "Check your order")**
- R10. Add a two-column description list at the top: "You asked" (items, budget, deadline) and "This order" (items, total, earliest delivery). Mark any line that breaks the intent with the warning badge and a sentence ("₦6,200 is ₦200 over your ₦6,000"). (P4)
- R11. Keep "place order" as the only voice phrase that confirms. Keep `#confirm-heard` showing "I heard 'X'. Nothing was ordered." for anything else.
- R12. After Place order, show a 30-second "Cancel order" window on the done panel (`#h-done`) and in a toast. This is a demo, so cancelling just marks the order "Cancelled by you" in the timeline. (P5, HAX 9C)

**Orders, "What ShopHere did" timeline (`#h-tl`)**
- R13. Each entry gets an actor word (You, ShopHere, shop name), a time, one line, and a `<details>` with the A5 fields. The default view stays short. (P7)
- R14. Add a "Read this out loud" button per order, as in the original Shop by Ear design.

**Results aside, "What was shared" (`#h-shared`)**
- R15. Keep the panel beside results on desktop. On 360 px it sits below the strip; put a link "What was shared (4 shops)" in the sticky bar (`#sticky-bar`) so it is one tap away.

**Judge view (shop owner view, `#h-owner`)**
- R16. Show the same log from the shop's side: "You received: ... You replied: ... ShopHere used / blocked your reply because ...". This is the verifying-mode footprint (S14).

**Copy and visuals across all screens (no-slop rules)**
- R17. Agent actions use verbs: "Ask shops", "Compare", "Why this shop?", "Ask one question", "Stop asking". Never "magic", "smart", "AI-powered", "Let AI do it", "Thinking...". Say "Asking 4 shops" instead of "Thinking".
- R18. No agent avatar, face, orb, sparkle or wand. The agent speaks in the first person ("I asked 4 shops") in plain sentences. The "AI key" label in Settings stays, because it names a real credential.
- R19. Waiting states use the static "Asking" badge and a plain text count ("2 of 5 answered"). No shimmer, skeleton gradient or pulsing glow.
- R20. Every agent result ends on a normal editable screen, as the brief requires. This is also NN/g's "reuse familiar patterns" lesson (S20).

---

## 6. Could not verify

- **All 38 sources**: page fetch blocked (HTTP 403 via the tool; curl CONNECT 403). The findings rest on search snippets. Open each URL and check before citing.
- **HAX guideline numbering**: G8, G9, G10, G11, G16 and G17 match the snippets. G10's wording came from a third-party list (S9), not Microsoft. Not verified against the CHI 2019 paper.
- **PAIR Guidebook**: only the chapter index and one Feedback + Control line were seen. The chapter on Explainability + Trust and its advice on showing confidence were not read. Not verified.
- **Smashing Feb 2026 six patterns**: seen only through a daily.dev summary (S22), not the article.
- **Operator confirmation rule**: the "do not confirm before adding items to a cart" text is from a third-party copy of a system prompt (S27), not an official OpenAI document.
- **ChatGPT Instant Checkout deprioritised on 24 March 2026**: from a third-party site (S29). Not verified with OpenAI.
- **AP2 flow details**: the intent-then-cart description is from a third-party summary (S35). Another snippet says v0.2 changed the mandate types. Not verified against the current spec.
- **Bansal et al. 2021 finding on explanations**: second-hand snippet only. Not verified.
- **Anthropic injection-rate figures**: several snippets quote attack success rates. I did not use them because I could not check them.
- **HAX Pattern 11G "What if?" explanations**: seen in a search result title only.
- **Perplexity shopping UX details** (cards, confirm step): not verified beyond the launch post title and snippet.
