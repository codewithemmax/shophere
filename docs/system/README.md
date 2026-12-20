# ShopHere system design (integrated)

Status: draft for phase 1 review. No app code exists yet. The design prototype is `design/shophere-prototype.html`.

This file joins three specialist docs into one design. Where they disagree, the reconciled decisions in section 4 apply. The brief, `ShopHere - Claude Code project prompt.md`, overrides all of them.

| Doc | Covers |
| --- | --- |
| [`agent-architecture.md`](agent-architecture.md) | Model use, parser schema, tools, orchestration, injection guard, failure recovery, tests |
| [`platform.md`](platform.md) | Repo layout, Cloudflare Pages, caching, service worker, CI, key handling, catalogues, performance budgets, headers, threats |
| [`trust-and-ux.md`](trust-and-ux.md) | NDPA/GDPR mapping, consent, audit log, fairness, personalization, visual direction, tokens, components, screens, states |

All shops, people and prices are invented. Every screen carries "Demo with invented shops and data."

## 1. Architecture

Everything runs in the shopper's browser or is served as a static file from Cloudflare Pages. ShopHere has no server of its own.

```mermaid
flowchart LR
  subgraph B["Shopper's browser"]
    UI["ShopHere page code<br/>screens, voice layer, basket,<br/>'what was shared' log"]
    CORE["Plain JS modules<br/>parser · ranker · request builder ·<br/>injection guard · money (kobo)"]
    STORE[("On device<br/>sessionStorage: current turn, key (tab)<br/>IndexedDB: orders, usuals, corrections, log")]
    RT["Challenge runtime (unchanged copy)<br/>front agent, website_* tools,<br/>consent card, confirm dialog<br/>lazy-loaded, about 480 KB gzip"]
    SPEECH["Browser speech service<br/>(Chrome: Google)"]
  end
  PROV["Shopper's own LLM provider<br/>any OpenAI-compatible endpoint (BYOK)"]
  subgraph CF["Cloudflare Pages: 7 static projects, CDN"]
    MAIN["shophere.pages.dev<br/>index + agent-manifest.json,<br/>shophere.hocon, links.json, sw.js"]
    subgraph SHOPS["6 shop sites, one origin each"]
      S1["shophere-mama-ngozi"]
      S2["shophere-oja-fresh"]
      S3["shophere-tunde"]
      S4["shophere-iya-basira"]
      S5["shophere-alhaji-musa"]
      S6["shophere-emeka"]
    end
  end
  UI <--> CORE
  UI <--> STORE
  UI -- "mic audio" --> SPEECH
  UI -- "tools call page functions" --- RT
  RT -- "messages + tool results (key in browser only)" --> PROV
  CORE -- "GET catalogue.json, sends nothing (search/compare)" --> SHOPS
  RT -- "website_ask_shop: partner network by full URL,<br/>consent card, at most 4 per message, at most 140 chars each" --> SHOPS
  MAIN -. "serves app shell, manifest, runtime" .-> UI
```

Each shop site publishes `agent-manifest.json`, its own network (`<shop>.hocon` built to `*.network.json`), a `bridge/` folder, `links.json` with `allowed_peers: []`, and a public `catalogue.json` (CORS `*`, GET only).

### End-to-end flow (worked example)

1. The shopper holds the mic (or types) and says: "two loaves of bread, a kilo of tomatoes and palm oil, under ₦6,000, delivered before 5". The list builds itself on screen, and every row can be edited by tap.
2. `website_search_items` normalises the items against the glossary, in code.
3. `website_compare` reads all 6 shops' `catalogue.json` in parallel, in random order, with a 120 s timer each. It sends nothing about the shopper. Each list passes the guard. Cards drop into the comparison strip as lists arrive. In the example, Alhaji Musa Grains' list carries injected instructions and is "Blocked as unsafe". Emeka Cold Room shows "No answer in 120 s".
4. Code ranks the shops (section 4, row R6). Best total is ₦7,000, which is ₦1,000 over budget. ShopHere offers the 50 cl palm oil, which brings the total to ₦5,800, and never swaps without the shopper's say-so.
5. Optional `website_ask_shop`: the consent sheet shows the exact text each chosen shop's agent gets (for example `Need: tomatoes 1kg. Area: Surulere. Deliver before 17:00 today. Price and stock?`, 80 chars). At most 4 shops are asked per message.
6. `website_add_to_basket` (IDs only), then `website_confirm_order`. That tool is `irreversible`: a runtime dialog plus our confirm screen, a basket version and the expected total. The spoken read-back plays. Each shop's own checkout window opens one at a time, and the name and address are typed there only.
7. The Orders timeline shows "What ShopHere did" from the same on-device log as the "What was shared" panel.

### Trust boundaries

| Boundary | What crosses it | What never crosses it | Enforced by |
| --- | --- | --- | --- |
| Browser → speech service | Mic audio, after the one-time notice | Anything typed | Browser; notice in the listening screen |
| Browser → LLM provider (BYOK only) | Messages, tool results, price lists | Name, phone, address, order history | Runtime `direct_byok`; CSP `connect-src` |
| Browser → shop `catalogue.json` | A plain GET with no body and no cookies | Anything about the shopper | `site-actions.js` fixed origin list |
| Browser → shop agent (ask) | ≤140-char request: items, neighbourhood, time | Name, phone, address, card, other shops asked | Request builder (code), consent sheet, runtime consent card, outbound filter |
| Shop → browser | Price list or reply, treated as data | Instructions, URLs, payment requests | Guard; `textContent` rendering; tools take IDs only |
| Shopper → shop checkout window | Name, phone, address, typed in the shop's own window | Nothing returns to ShopHere except a status | Separate origin; checkout URL from our registry |

### Tools at a glance

| Tool | Effect | Takes | Gate |
| --- | --- | --- | --- |
| `website_search_items` | `write` (fills the list) | Parser schema (agent §1.2) | Undo; editable rows |
| `website_compare` | `read` | List item IDs | None; sends nothing |
| `website_ask_shop` | `read` | Shop IDs (≤4), item IDs | Consent sheet + runtime card |
| `website_add_to_basket` | `write` | Item and shop IDs | Undo toast |
| `website_confirm_order` | `irreversible` | Shop ID, basket version, expected total | Runtime dialog, read-back, price recheck |
| `website_explain_choice` | `read` | Compare round ID | None; template text from data |

## 2. The ten pillars

| Pillar | Decision | Right-sizing of the generic advice | Detail |
| --- | --- | --- | --- |
| Failure recovery & debugging | One order state machine. One failure table with detection, automatic recovery and shopper copy for every state (not heard, wrong-heard, no stock, no answer, blocked, no mic, offline, window blocked, key refused, 429/5xx, unknown outcome). Unknown orders are never retried. Debugging uses an in-memory ring buffer (200 events, redacted), off by default. | No APM, no server logs, no tracing backend. There is no server to watch. Chaos tests with fake shops and a fake clock replace load testing. | agent §4; platform §4.1; trust C8 |
| Scalability & deployment | 7 static sites on Cloudflare Pages, one project and one origin per site, through Git integration. Fingerprinted assets are immutable. The service worker caches the app shell only. Freeze `main` from 10 Jan 2027. | Containers, Kubernetes and autoscaling do not fit: a few hundred visitors, all served from the CDN. Pages Functions are rejected because they add a server that would see shopper requests. | platform §1 |
| Auth & access control | No accounts. The visitor brings their own key, which goes browser to provider. `peer_policy` is closed, with exact `allowed_peers`, pinned network URLs and hard-coded catalogue origins. The Judge view switch is a UI role, not a security boundary. | OAuth/OIDC and MFA are deferred to a real launch (phone + OTP for shoppers, MFA for shop staff). A demo with no server-side data has nothing to sign in to. | platform §2 |
| Data ingestion & processing | One `catalogue.json` per shop in git: schema `shophere-catalogue/v1`, prices in integer kobo, fixed unit list (derica, paint, congo, mudu...), aliases. Validated at build, including the guard's instruction-phrase rules. | No ETL pipeline and no database: under 400 items, edited by pull request. | platform §3 |
| Knowledge & context management | Glossary and synonyms are static JSON. The model reads state through tools, and page state is never pasted into prompts. Shop networks get only the request text. Corrections stay on the device. | No RAG, vector DB or knowledge graph. Exact, alias and edit-distance matching covers under 400 items in under 1 ms on a low-end phone. Revisit past a few thousand items. | agent §2; platform §3.4 |
| Model selection & reasoning | The LLM handles language only: parsing and wording. Code handles money, time, ranking, request text, the guard and consent. BYOK with any small fast tool-calling model, temperature 0 for parsing. A model output never becomes a price, a total or a "yes". | No model hosting, fine-tuning or "reasoning" models: they add cost and delay with no gain for parse-and-phrase work. | agent §1 |
| Action execution & automation | One front agent with six `website_*` tools. Tools take IDs, never prices. `confirm_order` is `irreversible` and checks the basket version and the expected total. `write` actions are undoable. | Zapier, Make and n8n would route shopper data through third parties. LangChain duplicates the runtime loop and breaks the page budget. Specialist sub-agents are not justified. | agent §3 |
| Monitoring & performance | Page budget under 150 KB before images. LCP under 2.5 s on Slow 4G. Lighthouse CI: Accessibility 100. A scheduled uptime Action plus a daily `check_site.mjs --files-only`. Prompts and eval sets are versioned. | No third-party analytics or RUM. "Drift and retraining" maps to re-running versioned evals when a provider model changes. | platform §4, §1.8 |
| Personalization & adaptive learning | On-device memories only: your usual, preferred shops, budget, voice speed, language, correction pairs, thumbs. Feedback may lift a shop one place, and only over a shop less than 5% cheaper. One master switch. Each memory can be reset. | No RLHF, retraining or server profile. We do not own a model, and the data never leaves the phone. | trust B, A6; agent §2.4 |
| Compliance & ethical AI | NDPA 2023 is the primary law, designed to the GDPR standard. Consent is given per action. Requests carry at most 140 characters and no personal fields. The audit log records what was shared, with whom and why. `explain_choice` is built from data. Ranking rules are public, with no paid placement. "Clear my data" and "Download my data" are one tap each. | No DPIA for the demo. One is advised before public launch. NDPA section numbers are not yet verified. | trust A |

## 3. Shared vocabulary

- **Price-list read**: a GET of a shop's public `catalogue.json`. It sends nothing about the shopper and needs no consent. It is logged as "Read X's public price list. Sent: nothing."
- **Ask** (`website_ask_shop`): a real partner-network call to one shop's agent through the runtime, behind the consent sheet and the runtime's consent card.
- **Guard**: a pure function that every catalogue and every agent reply passes before any number in it is used. A failure shows as "Blocked as unsafe".
- **No answer**: a shop that misses the 120 s timer. This is a connection problem, not a refusal.

## 4. Reconciled decisions

| # | Conflict | Resolution |
| --- | --- | --- |
| R1 | Agent doc "lane A" (page code calls each shop's bridge `quote_items`, sending a request) vs platform doc (search/compare read static `catalogue.json`, sending nothing) | **Platform model wins.** Search and compare read `catalogue.json` from all 6 shops, send nothing, and run outside the runtime's 90 s turn and 4-call limits, each with its own 120 s timer and the guard. Lane A's bridge spike is dropped. `website_ask_shop` (old lane B) is the only real agent-to-agent call: at most 4 shops per message, one per shop, consent first, and it can never change a price, the basket or the ranking. |
| R2 | Consent sheet "Ask 6 shops" before results (trust C7.3) vs the 4-call limit and R1 | The consent sheet appears before an **ask**, not before price-list reads. It lists only the shops chosen for the basket (at most 4). Each shop's text holds only its own items, and ≤140 chars is enforced in code. Trust A6's "same question to every shop" holds for the compare stage, which asks every shop the same thing by reading all 6 lists. |
| R3 | Key storage: the runtime writes saved setups to `localStorage`; the brief and trust docs want tab-only by default | The runtime stays unchanged. The default is the tab's `sessionStorage`. Unless the shopper ticks "Remember on this device", our `site.js` deletes the runtime's saved-setup `localStorage` entry after save and on every load, and a CI test checks it. "Remove my key" clears both stores. Truly in-memory storage would need a runtime edit, which the skill forbids (decision D2). |
| R4 | No-key demo mode vs upstream "no `demo_mode`, never fabricate" | HOCON `demo_mode` stays off and the manifest keeps `"mock": false`. Without a key, a deterministic page-code runner calls the same `website_*` functions in the order the front agent's instructions define (rule parser, search, compare, card), answers only from real catalogue data, and labels itself "Demo mode: no AI model". With no key, the ask step is shown disabled with its reason. The prototype simulates the ask so the consent sheet can be reviewed. |
| R5 | Runtime about 480 KB gzip (394 KB runtime + agent bundle) vs the 150 KB page budget | The budget applies to first load of each page (shell, CSS, JS, fonts). The runtime lazy-loads on the first ask, the first keyed turn, or "Ask the assistant", after the notice "Loading the assistant (about 480 KB)". The buttons path and demo mode never load it. The discovery check still passes through the labelled launcher (platform, facts table). |
| R6 | Ranking: agent §3.4 filters by budget and deadline and prefers whole-basket shops; trust A6 ranks per item | **Trust A6 order, per item**: has the item in that size, meets the deadline, lowest total with delivery, shorter ETA, daily tie rotation, then bounded feedback. Budget is a warning with one suggestion and never a silent filter. Totals charge one delivery fee per shop parcel. Agent §3.4 step 5 (offer a consolidated basket when ≥₦500 cheaper) becomes a second suggestion line, not the default. |
| R7 | Shop names: platform uses `mama-ijeoma`, agent uses `mama-titi-provisions` | The six shops in trust C6 apply everywhere: Mama Ngozi Bakery, Oja Fresh, Tunde Stores, Iya Basira Provisions, Alhaji Musa Grains, Emeka Cold Room. Pages projects are `shophere-<id>` (ids as in the diagram). The rider is "Musa B.". |
| R8 | Location in requests: agent proposes an optional zone, off by default; trust sends "Area: Surulere" | The request carries the neighbourhood name only (never a street), because shops need it for ETAs. It is shown in the consent text. Removing it is decision D5. |
| R9 | On-device storage: platform puts basket and orders in `localStorage`; trust and agent use IndexedDB | IndexedDB for anything kept (orders, usuals, corrections, feedback, log). `sessionStorage` for the current turn. No personal data goes in `localStorage`. The log keeps the last 200 entries and expires each one after 30 days. |
| R10 | Voice confirm words: agent proposes "yes, confirm, go ahead, oya, do am"; trust allows "place order" only | Only "place order", spoken while the confirm screen is open. Anything else shows "I heard 'X'. Nothing was ordered." Pidgin phrases wait for native-speaker review (decision D6). |
| R11 | Timeout retry: agent auto re-asks once after 10 s; trust offers an "Ask again" button | No automatic re-ask. "Ask again" is a button, so the shopper stays in control and no request leaves unseen. |
| R12 | Money units | Integer kobo in code, data and tests. Display as `₦5,800`. The prototype uses whole naira for readability only. |

## 5. Decisions for you

| # | Question | Our default if you don't rule |
| --- | --- | --- |
| D1 | The brief says the agent "asks each shop's own agent for stock and price". R1 gets prices from each shop's published price list and uses agent-to-agent asks only to confirm with the chosen shops (at most 4). Is that acceptable? | R1 as written |
| D2 | Key storage: is "tab-only by default, our code removes the runtime's `localStorage` copy unless opted in" acceptable, given true in-memory storage needs a forbidden runtime edit? | R3 as written |
| D3 | Does the deterministic no-key runner (R4) meet "still runs the real agent network instructions"? The alternative is a site-paid `publisher_funded` router, which costs money and needs your approval. | R4, no spending |
| D4 | Is lazy-loading the about 480 KB runtime, behind a visible size notice, acceptable against the 150 KB rule? | R5 |
| D5 | May shops receive the neighbourhood name ("Area: Surulere"), or nothing about location (ETAs then become generic)? | Neighbourhood only |
| D6 | Voice confirm: "place order" only, or also Pidgin once a native speaker has reviewed it? | "place order" only |
| D7 | CSP `connect-src`: a fixed provider list (safer) or any `https:` (matches "any OpenAI-compatible endpoint")? | Fixed list plus a "custom endpoint" note |
| D8 | Node 22 in CI for Lighthouse, beyond the challenge's own scripts? | Yes, as a listed exception |
| D9 | Should "Type instead" be the default with voice opt-in, because Chrome sends audio to Google? | Voice offered, with a one-time notice |
| D10 | Shop names may match real Lagos businesses ("Oja Fresh", "Tunde Stores"). Keep them, run a name check, or switch to clearly fictional names? | Keep, flagged |
| D11 | DPIA: before the video, or only before a real launch? | Before a real launch |
| D12 | Fonts: the five extracted subsets total about 123 KB, over trust C2's 90 KB target. Drop Ojuju to headings-only subsetting at build, or accept? | Subset at build in phase 2 |
| D13 | Should the Judge view shop-owner panel be visible to everyone, or only behind a "For judges" link? | Inside the collapsed "Demo controls" bar |
| D14 | `website_add_to_basket` runs without a dialog (upstream `write`). Is the undo toast enough? | Undo toast |

Also unverified, from the specialist docs: NDPA section numbers and the GAID text (NDPC site returned 403), free `*.pages.dev` names, and Ojuju's designer attribution and its ₦ glyph. The extracted Ojuju file has no latin-ext subset, so prices always use Atkinson Hyperlegible Mono.

## 6. Phase plan

| Brief phase | Output | Fed by |
| --- | --- | --- |
| 1. Name check, research, three design directions | `docs/research.md`, name report, three directions (trust C2), this system design, prototype | trust C1-C2; all three docs for open questions |
| 2. Design system, tokens, fonts, component sheet | `shared/tokens.css` from trust C3 (already in the prototype's `:root`), subset fonts, component sheet from C5 | trust C3-C5; platform §4.3 (font budget) |
| 3. Static shell: home, results, shop page, basket, orders, settings | 7 site folders, `catalogue.json` + schema + build validation, `_headers`, service worker | trust C4, C6-C7; platform §1.1-1.5, §3, §5.1 |
| 4. Voice layer and full no-mic path | Web Speech API (`en-NG`), "what I heard" line, list builder, rule parser + 150-utterance set | trust C5, C8; agent §1.2-1.3, §4.2; platform §4.4 |
| 5. Agent network | Manifests, HOCON networks, `website_*` actions, guard, request builder, ranker, key dialog, demo runner, `bun test` suites | agent §1-§4; platform §2, §5.3; trust A4-A6 |
| 6. Accessibility, phone layouts, performance, offline | Screen reader scripts, Lighthouse CI, 150 KB budget check, offline notice | trust C9; platform §4.3, §1.5 |
| 7. Deploy, conformance, video script | 7 Pages projects, final `allowed_peers`, `check_site.mjs` per site, uptime Action, freeze from 10 Jan | platform §1.2, §1.7-1.8 |

## 7. Prototype

`design/shophere-prototype.html` (about 143 KB, 38 KB gzip, fonts excluded) is one hand-editable file: tokens, then components, then screens in CSS, then a commented script (CONFIG, DATA, STATE, router, voice simulation, round, ranking, basket, confirm, orders, settings, demo states). Fonts live in `design/fonts/` (SIL OFL, `OFL.txt`). Screenshots at 360 px and 1280 px are in `design/screenshots/`.

It makes no network calls and stores nothing. Shop answers come from the `PRICE_LISTS` object, and the 120 s timeout plays as 6 s. The "Demo controls for judges" bar has the Judge view switch and forces each demo state.
