# 09. Low bandwidth and low-end devices

Scope: lessons from lite apps, data-saver signals, loading states, offline-first, honest stale prices, image and font strategy, CSS and JS budgets, Nigerian data costs, and a measurement of `design/shophere-prototype.html`. Written against the brief's hard rules and `docs/system/trust-and-ux.md`.

**Method note, read first.** Every `web_fetch` from this sandbox returned HTTP 403 (proxy block). I tried infrequently.org (2024 and 2026 posts), web.dev (font article, Jumia case study), engineering.fb.com and design.google. `curl` to MDN and raw.githubusercontent.com also failed (exit 7). PyPI and npm returned 403, so fontTools could not be installed. Web search worked. Every external finding below therefore comes from a search-result snippet, and every row in the sources table is "blocked". The measurements in Findings F1 to F8 are my own, run on the files in this repo, and are not affected by the block.

## 1. Sources

Status key: "blocked, fetch tried" = I called `web_fetch` on this exact URL and got 403. "blocked, snippet only" = I did not retry after the block was confirmed; the evidence is the search snippet.

| # | Name | URL | Status |
|---|------|-----|--------|
| S1 | Alex Russell, The Performance Inequality Gap, 2026 | https://infrequently.org/2025/11/performance-inequality-gap-2026 | blocked, fetch tried; snippet seen |
| S2 | Alex Russell, The Performance Inequality Gap, 2023 | https://infrequently.org/2022/12/performance-baseline-2023/ | blocked, snippet only |
| S3 | Alex Russell, Can You Afford It? (2017) | https://infrequently.org/2017/10/can-you-afford-it-real-world-web-performance-budgets/ | blocked, snippet only |
| S4 | Infrequently Noted, page 5 (connection-count budgets) | https://infrequently.org/page/5/ | blocked, snippet only |
| S5 | Facebook Engineering, How we built Facebook Lite | https://engineering.fb.com/2016/03/09/android/how-we-built-facebook-lite-for-every-android-phone-and-network/ | blocked, fetch tried; snippet seen |
| S6 | Tech at Meta, Facebook Lite: Made in Tel Aviv | https://tech.facebook.com/engineering/2020/8/facebook-lite-made-in-tel-aviv/ | blocked, snippet only |
| S7 | Twitter blog, Introducing Twitter Lite | https://blog.x.com/en_au/topics/company/2017/introducing-twitter-lite | blocked, snippet only |
| S8 | TechSpot, Twitter Lite data saver | https://www.techspot.com/news/68832-twitter-launches-lite-mobile-web-service-faster-more.html | blocked, snippet only |
| S9 | Google Design, Making YouTube Go | https://design.google/library/making-youtube-go | blocked, fetch tried; snippet seen |
| S10 | TechCrunch, Google Go launches worldwide | https://techcrunch.com/2019/08/20/googles-lightweight-search-app-google-go-launches-to-android-users-worldwide/ | blocked, snippet only |
| S11 | web.dev, Flipkart Lite case study | https://web.dev/case-studies/flipkart | blocked, snippet only |
| S12 | web.dev, Jumia PWA case study | https://web.dev/case-studies/jumia | blocked, fetch tried; snippet seen |
| S13 | web.dev, Jumia 2016 push case study | https://web.dev/case-studies/jumia2016 | blocked, snippet only |
| S14 | MDN, Save-Data header | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Save-Data | blocked, snippet only |
| S15 | MDN, NetworkInformation.saveData | https://developer.mozilla.org/en-US/docs/Web/API/NetworkInformation/saveData | blocked, snippet only |
| S16 | http.dev, Save-Data | https://http.dev/save-data | blocked, snippet only |
| S17 | MDN, prefers-reduced-data | https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-data | blocked, snippet only |
| S18 | Polypane, complete guide to CSS media queries | https://polypane.app/blog/the-complete-guide-to-css-media-queries/ | blocked, snippet only |
| S19 | NN/g, Skeleton Screens 101 | https://www.nngroup.com/articles/skeleton-screens/ | blocked, snippet only |
| S20 | Sprout Social Seeds, Skeleton usage | https://seeds.sproutsocial.com/components/skeleton/usage/ | blocked, snippet only |
| S21 | Chrome for Developers, workbox-strategies (GitHub source) | https://github.com/GoogleChrome/developer.chrome.com/blob/main/site/en/docs/workbox/modules/workbox-strategies/index.md | blocked, snippet only |
| S22 | web.dev, preload optional fonts | https://web.dev/articles/preload-optional-fonts | blocked, snippet only |
| S23 | Google Developers, font-display (2016) | https://developers.google.com/web/updates/2016/02/font-display | blocked, snippet only |
| S24 | fontTools subset docs | https://fonttools.readthedocs.io/en/latest/subset/ | blocked, snippet only |
| S25 | Nico Verbruggen, font subsetting made easy | https://nicoverbruggen.be/blog/font-subsetting-on-the-web-made-easy | blocked, snippet only |
| S26 | dev.to, 116 product photos JPEG/WebP/AVIF | https://dev.to/sitecraftplaybook/i-encoded-116-product-photos-as-jpeg-webp-avif-and-jpeg-xl-and-scored-each-one-avif-was-51-195c | blocked, snippet only |
| S27 | Punch, data consumption (cable.co.uk figure) | https://punchng.com/how-to-reduce-your-data-consumption/ | blocked, snippet only |
| S28 | TheCondia, MTN price hike 2025 | https://thecondia.com/mtn-nigeria-data-price-hike-2025/ | blocked, snippet only |
| S29 | BBC Pidgin, NCC approves 50% tariff hike | https://www.bbc.com/pidgin/articles/ckg75pjpyy4o | blocked, snippet only |
| S30 | Nairametrics, affordable 4G phones (NCC network mix) | https://nairametrics.com/2025/11/01/top-10-most-affordable-4g-smartphones-in-nigeria-as-of-october-2025/ | blocked, snippet only |
| S31 | Opera help, Making websites work on Opera Mini | https://help.opera.com/en/making-sites-work-opera-mini/ | blocked, snippet only |
| S32 | Opera help, Opera Mini content authoring guidelines | https://help.opera.com/en/opera-mini-content-authoring-guidelines/ | blocked, snippet only |
| S33 | Opera press, Opera Mini saves Nigerians ₦5bn (2024) | https://press.opera.com/2024/04/08/opera-saves-users-5-billion-naira-in-nigeria/ | blocked, snippet only |
| S34 | Opera blog, Opera in Africa (2019) | https://blogs.opera.com/mobile/2019/08/opera-is-leading-the-digital-revolution-in-africa/ | blocked, snippet only |

## 2. Findings

### 2a. Measured in this repo (seen)

Measured with Python `gzip` level 9 and the `brotli` CLI at quality 11 on `design/shophere-prototype.html` (2,045 lines). Line ranges are from the file.

| Part | Lines | Raw | gzip -9 | brotli -11 |
|------|-------|-----|---------|------------|
| Whole file | 1-2045 | 143,673 B | 38,444 B | 32,823 B |
| Inline CSS (`<style>`) | 26-439 | 32,500 B | 6,980 B | 6,062 B |
| Body HTML (incl. 40-symbol SVG sprite, 5,365 B of SVG) | 440-883 | 29,157 B | 7,119 B | not measured |
| Inline JS (`<script>`) | 884-2045 | 80,670 B | 24,552 B | 21,269 B |

Fonts in `design/fonts/` (I parsed the WOFF2 headers and decompressed the table data with the `brotli` CLI, since fontTools could not be installed):

| File | Bytes | Glyphs (cmap code points) | Axis | Largest tables (uncompressed) |
|------|-------|---------------------------|------|-------------------------------|
| ojuju-latin.woff2 | 44,644 | 279 (227) | wght 200-800 | GPOS 32,602; gvar 21,832; glyf 20,091 |
| atkinson-hyperlegible-next-latin.woff2 | 33,996 | 247 (219) | wght 200-800 | gvar 33,232; GPOS 23,654; glyf 12,021 |
| atkinson-hyperlegible-next-latin-ext.woff2 | 19,092 | 173 (120) | wght 200-800 | gvar 19,516; GPOS 7,408 |
| atkinson-hyperlegible-mono-latin.woff2 | 17,752 | 237 (219) | wght 200-800 | glyf 11,861; gvar 11,298 |
| atkinson-hyperlegible-mono-latin-ext.woff2 | 10,740 | 167 (118) | wght 200-800 | glyf 7,079; gvar 6,640 |
| **Total** | **126,224** | | | |

- **F1. The naira sign is in none of the five font files.** I read every cmap: no file maps U+20A6. The CSS comment at lines 28-31 assumes ₦ lives in the latin-ext files. Their `unicode-range` includes `U+20A0-20AB` (lines 38-47), so any page with a price makes the browser download Next latin-ext (19,092 B) and Mono latin-ext (10,740 B), 29,832 B in total, and then draws ₦ from a system fallback anyway. That is 29.8 KB of downloads that buy nothing. Next latin-ext maps U+20B9 (rupee), not the naira.
- **F2. Fonts weigh 3.8 times the brotli page.** If all five load, fonts are 126,224 B against 32,823 B of HTML. The home screen loads all five: it has headings (Ojuju), body text (Next latin), prices in `.price` set in Mono (line 138), and ₦ in body text at line 549. First view is about 159 KB brotli (32.8 + 126.2). The spec's own targets are "total font weight under 90 KB" (trust-and-ux.md line 201) and "page weight under 150 KB before images" (line 430). The prototype misses both.
- **F3. Every font ships the full 200-800 weight axis**, but CSS uses only 700-800 for Ojuju (line 33), 400-800 for Next (line 36) and 400-700 for Mono (line 42). The `gvar` table (variation data) is the largest or second-largest table in every file.
- **F4. Atkinson Hyperlegible Next latin has `tnum` (tabular figures).** Its GSUB features are ccmp, frac, locl, pnum, tnum. So prices can line up in columns in the body face with `font-variant-numeric: tabular-nums`, and the Mono family (28,492 B for both files) is optional.
- **F5. No Nigerian-language letters in any file.** Yoruba ẹ ọ ṣ (U+1EB9, U+1ECD, U+1E63), Igbo ị ụ ṅ, and Hausa ɓ ɗ ƙ are missing from all five files. Only Ojuju has the combining dot below (U+0323). Whether the full upstream fonts contain these: not verified.
- **F6. With JS off, the app is blank below the header.** `.screen { display: none; }` (line 175) and no screen has `class="screen active"` in the markup; JS adds it. Basket, confirm and orders (lines 673-690) are empty `<div>`s filled by JS. There is no `<noscript>`.
- **F7. Nothing in the prototype reacts to data saver or network.** No `saveData`, `prefers-reduced-data`, service worker or `navigator.onLine` code. Offline is a demo state only (lines 1818, 1835-1836). State lives in memory; no localStorage or IndexedDB yet, although the spec says IndexedDB (line 101).
- **F8. Things that are already right.** No images, no data URIs, no `<link>` or third-party requests, one icon sprite, no `@keyframes`, a `prefers-reduced-motion` block, `font-display: swap` on every face. The offline alert already says prices "are from the last time you were online and may have changed" (line 1836).

### 2b. From sources (seen in snippets)

- **Budgets.** Russell's 2023 baseline for P75 devices and networks: about 150 KiB of HTML/CSS/fonts and 300-350 KiB of JS, gzipped (S2). His 2017 baseline was a ~$200 Android on a 400 Kbps link with 400 ms RTT, giving 130-170 KB of critical-path resources (S3). The 2026 post names the Samsung Galaxy A24 4G as the P75 test phone and says a quarter of users are worse off than that baseline (S1). A snippet from the same period gives three-second budgets of 1.5 MiB / 935 KiB once connection count is factored in (S4); which split is markup and which is JS: not verified.
- **Nigerian networks.** NCC figures for August 2025, quoted by Nairametrics: 4G 51.22% of mobile subscriptions, 2G 38.38%, 3G 7.13%, 5G 3.27% (S30).
- **Data prices.** cable.co.uk put Nigeria at an average $0.39 per GB, 31st cheapest worldwide (S27, reported January 2024). NCC approved up to a 50% tariff rise in January 2025 (S29). After it, MTN's 1.8 GB monthly plan costs ₦1,500, replacing 1.5 GB at ₦1,000, and 20 GB went from ₦5,500 to ₦7,500 (S28).
- **Opera Mini.** Opera said in 2019 that every second mobile internet user in Nigeria and Kenya uses its browsers (S34). In Extreme mode, pages are rendered on Opera's servers into OBML, which cuts bandwidth by up to 90%, and JS support is limited (S32). Opera's own advice is progressive enhancement: send real HTML (S31). Opera Mini users in Nigeria saved over 3.76 million GB in 2023 through free-data campaigns (S33).
- **Facebook Lite** targeted an APK under 1 MB, client-server exchanges designed to minimise data, and old Android support (S5). By 2020 it was about 2 MB against 51 MB for the main app (S6).
- **Twitter Lite** data saver shows a blurry preview of images and video, loading the full file only on tap, and claims up to 70% less data (S7, S8).
- **YouTube Go** redesigned its feed to show how much data each video will cost before you tap, for example 2 MB (S9).
- **Google Go** was just over 7 MB in 2019 and includes offline features for intermittent connections (S10).
- **Flipkart Lite** PWA: time on site 3.5 minutes against 70 seconds before, 70% more conversions, and less data than the previous mobile site (S11).
- **Jumia**: over 65% of web traffic was mobile browsers; it used push to recover abandoned carts (S13). Jumia Travel's PWA had 33% higher conversion than the old mobile site and 12 times the native app's traffic (S12). Jumia's current lite efforts: not verified.
- **Save-Data.** A request header the browser sends when the user turns on data saving; it is low-entropy and needs no `Accept-CH` opt-in (S14, S16). JS reads it as `navigator.connection.saveData` (S15).
- **prefers-reduced-data** exists in the spec (S17), but Polypane lists it as "no support" (S18). Treat it as a bonus, never the only switch.
- **Skeletons.** NN/g: skeleton screens are for full-page loads and reduce perceived wait (S19). Sprout's system: skeletons only for loads within 10 seconds; beyond that use a progress indicator and a way to cancel (S20).
- **Stale-while-revalidate** answers from cache at once, then updates the cache from the network (S21).
- **Fonts.** `preload` plus `font-display: optional` avoids layout shift; Chrome 83 changed rendering to make this work (S22). Without `font-display`, Chrome and Firefox hide text for up to 3 seconds (S23). `pyftsubset` subsets by characters and layout features and writes WOFF2 (S24); one author cut a font by 79% (S25).
- **Images.** On 96 real product photos at equal quality, AVIF was a median 51% smaller than JPEG; WebP saved a median 15% and was larger than JPEG on 19 of 96 (S26).

### 2c. Inferred (my calculations, not from a source)

- At MTN's ₦1,500 for 1.8 GB (S28), 1 MB costs about ₦0.81. A first view of 159 KB costs about ₦0.13. The money per page is small; the time is the problem.
- On Russell's 2017 link (400 Kbps, 400 ms RTT, S3), 159 KB takes about 3.2 s of transfer plus 3-4 round trips for DNS, TLS and request, roughly 4.5-5 s. Removing the 29.8 KB of useless latin-ext fonts (F1) saves about 0.6 s on that link.
- A results grid of 24 photos at 80 KB each is about 1.9 MB: about 38 s on 400 Kbps and ₦1.55 of data. With 38% of subscriptions still on 2G (S30), photos by default would make the results screen unusable for a large share of shoppers.
- The inline JS (21.3 KB brotli) is well under any of Russell's JS budgets. On a low-end phone the bigger JS cost is likely re-rendering whole lists through `innerHTML` (for example lines 1285, 1464, 1488), not parse time. Not measured on a device.

## 3. Patterns to copy

1. **Show the data cost before spending it** (YouTube Go, S9). Take: put "about 40 KB" on the "Show photos" toggle and on any photo tap. Leave: the video quality picker; ShopHere has one image size per slot.
2. **Placeholder first, full media on tap** (Twitter Lite data saver, S7, S8). Take: a flat illustration or a plain labelled tile until the shopper asks for the photo. Leave: blurred previews; blur effects break the brief's hard rule, and a blurred image tells a blind shopper nothing.
3. **Treat the app's own size as a product feature** (Facebook Lite under 1 MB, S5; Google Go about 7 MB, S10). Take: publish the page budget in the README and fail the build when it grows. Leave: native APK concerns; ShopHere is a static site.
4. **Send real HTML that works with JS off** (Opera, S31, S32). Take: home, shops and search results render as server-built HTML with links; JS adds voice and the agent round. Leave: OBML-specific hacks.
5. **Cache-first shell, network-updated prices** (stale-while-revalidate, S21; Flipkart Lite and Jumia PWAs, S11, S12). Take: the shell and the last price lists answer instantly from cache, and every price shows when it was fetched. Leave: push notifications for abandoned carts (S13); that is marketing, and it needs a server.
6. **Honour the browser's data-saver switch** (Save-Data, S14-S16). Take: if `navigator.connection.saveData` is true, start with photos off and fonts on `optional`. Leave: relying on `prefers-reduced-data` alone (S18).
7. **Skeletons for known layouts, a counted progress line for the shop round** (S19, S20). Take: static grey blocks for the home shelves; for "asking 6 shops" show "3 of 6 answered" because progress is countable. Leave: shimmer animation (it is a moving gradient, banned by the brief).
8. **Subset by characters and features** (pyftsubset, S24, S25). Take: one file per family containing exactly the characters ShopHere uses, including ₦. Leave: Google's generic latin/latin-ext split, which (F1) misses the one currency sign the app needs.

## 4. Mistakes to avoid

1. **Trusting a font's `unicode-range` without checking its cmap.** The prototype pays 29.8 KB per price page for a ₦ the files do not contain (F1).
2. **Three font families on a 2G-heavy audience.** 126 KB of fonts against a 33 KB page (F2). Each family adds a request and a visible swap.
3. **JS-only screens.** With JS off, or in Opera Mini Extreme, the prototype shows no screen at all (F6).
4. **Photos by default in a grocery grid.** About 38 s and ₦1.55 for 24 photos on a slow link (2c). Tomatoes do not need a photograph to be recognised.
5. **Spinners with no count on the shop round.** A shop can take up to 120 s (brief section 5). Beyond 10 s a progress indicator with a cancel is required (S20).
6. **Silent stale prices.** A cached price shown without its age reads as a live quote. That is a trust failure in a market where scam fear is high.
7. **Shimmer skeletons and animated loaders.** They are gradients or motion, they cost CPU on low-end phones, and screen readers get nothing from them.
8. **Feature-detecting `prefers-reduced-data` as the only switch.** Browser support is listed as none (S18).

## 5. Concrete recommendations for ShopHere screens

### Budgets (per page, brotli, first view, before images)

| Item | Now | Budget | How |
|------|-----|--------|-----|
| HTML | ~7 KB body | 10 KB | Server-built HTML per screen, not one file with 15 hidden screens |
| CSS | 6.1 KB | 8 KB | Keep inline; split per-screen rules only if over 8 KB |
| JS | 21.3 KB | 25 KB core, voice and agent loaded on first mic or "Ask shops" tap | Defer `<script type="module">` chunks |
| Fonts | 126.2 KB | 60 KB | See font plan below |
| **Total critical path** | **~159 KB** | **100 KB** | Tighter than Russell's 150 KiB (S2) because 38% of subscriptions are 2G (S30) |
| Images per screen | 0 | 0 by default; one illustration 4 KB max; photo 40 KB max, on tap only | |

### Font plan (tested only by header parsing; fontTools run still to do)

1. Drop the Mono family. Set `.price` in Atkinson Next with `font-variant-numeric: tabular-nums` (F4). Saves 28.5 KB.
2. Drop both latin-ext files and the `U+20A0-20AB` range. Saves 29.8 KB and removes the false naira download (F1).
3. Draw ₦ as an inline SVG glyph or rely on the system font, until a font with U+20A6 is found. Test the fallback ₦ on a Tecno or Infinix phone with TalkBack: it must read "naira".
4. Subset Ojuju to headings only, and limit its axis to 700-800. Commands to run where PyPI is reachable:
   ```
   pyftsubset ojuju.ttf --unicodes="U+0020-007E,U+2019,U+2014" --layout-features="kern" --flavor=woff2 --output-file=ojuju-sub.woff2
   fonttools varLib.instancer ojuju-sub.woff2 wght=700:800 -o ojuju-700-800.woff2
   fonttools varLib.instancer atkinson-next.woff2 wght=400:700 -o next-400-700.woff2
   pyftsubset next-400-700.woff2 --unicodes="U+0020-007E,U+00A0-00FF,U+2013-2014,U+2018-201D,U+2026,U+20A6,U+1EB8-1EB9,U+1ECC-1ECD,U+1E62-1E63,U+0300-0301,U+0323" --layout-features="kern,tnum,ccmp,mark,mkmk,locl" --flavor=woff2 --output-file=next-sub.woff2
   ```
   Resulting sizes: not verified. Target: Ojuju under 20 KB, Next under 30 KB.
5. Next: `font-display: swap` with `<link rel="preload">`. Ojuju: `font-display: optional` with preload, so slow first visits keep the fallback and never shift (S22). When Save-Data is on, skip Ojuju entirely.

### Screen by screen

- **Home, "Your usual" and category tiles.** Text tiles with an icon from the existing sprite, no photos. Static skeleton blocks (flat `--c-surface-2`, no shimmer) only for the "Shops near you" shelf, which needs data. The page must render with JS off (fix F6: give the home screen `class="screen active"` in the markup, or better, one HTML file per screen).
- **Header, data chip.** A small status badge: "Data saver on" (icon plus word) when `saveData` is true or the shopper picked it in Settings. Tap opens Settings, Reading and text.
- **Search results, item card.** Name, size, price, shop, age line. Image slot shows a flat illustration at most 4 KB, or nothing. A "Show photo, about 40 KB" text button loads one AVIF (WebP fallback, S26) at 160 px and 320 px widths with `srcset`, `loading="lazy"`, fixed `width`/`height`.
- **Results, comparison strip (`#strip`, `#answers-region`).** Replace any spinner with a counted line: "3 of 6 shops answered. Waiting for Oja Fresh, Mama Put Store, Iya Basira." After 10 s add "Stop waiting" (S20). After 120 s mark the shop "did not answer" (connection problem, per the brief). Keep `aria-busy` as now (line 1458) and announce only the count, politely.
- **Results and basket, price age line.** Every cached price carries "Price from 2 hours ago" in `--c-ink-2`, with an absolute time in the accessible name ("checked at 2:14 pm"). Older than 6 hours: warning badge "Old price, ask again". On the confirm screen no price older than 30 minutes is allowed; the button reads "Check prices again" instead of "Pay". The 30-minute and 6-hour thresholds are my proposal, to test with shoppers.
- **Offline alert (`#global-alerts`).** Keep the current copy (line 1836). Add the age of the newest cached price list ("Last prices: today 9:40 am"). Back online: polite "Back online. Prices may have changed." Real detection: a failed fetch, not only `navigator.onLine`.
- **Service worker.** Precache the shell (HTML, CSS, JS, fonts; about 100 KB on the budget above). Shop price lists: stale-while-revalidate (S21), each stored with a `fetchedAt` time that drives the age line. Never cache confirm or payment responses.
- **Settings, "Data and loading" group.** Three controls: "Show product photos" (off by default; on only if the shopper turns it on), "Fancy heading font" (on, off when Save-Data), and a line "This page used about 92 KB" from `performance.getEntriesByType("resource")` `transferSize`, following YouTube Go's open data cost (S9).
- **Listening screen.** Load the voice code only when the mic is pressed. Text input works before voice code arrives.
- **Shop partner sites.** Each site gets the same 100 KB budget; their "own look" should come from colour and layout, not extra font families. One display face per shop at most, subset as above.

### Checks to run

- `brotli -q 11` size per page in CI, failing over 100 KB critical path.
- Chrome DevTools "Slow 3G" plus 6x CPU throttle; Lighthouse mobile. Real device: a 2 GB RAM Android phone; model not chosen.
- Opera Mini in Extreme mode: home, results, basket and confirm must be readable and usable with links and forms.
- cmap check for U+20A6 in every shipped font (the parser used for F1 can become a test).

## 6. Could not verify

- Every external page: all fetches returned 403. All claims in 2b come from search snippets. Please open S1, S5, S9, S11, S12, S19 and S22 by hand before relying on them.
- Exact 2026 budget split in Russell's post (S1, S4).
- Current cable.co.uk figure for Nigeria after the 2025 tariff rise; the $0.39/GB is a pre-rise number (S27).
- Jumia's current lite app, PWA status, or data-saver features; Facebook Lite and Google Go current sizes.
- Whether the full (non-subset) Atkinson Hyperlegible Next or Ojuju fonts contain U+20A6 or the Yoruba, Igbo and Hausa letters. Check with `fonttools ttx -t cmap` on the upstream files.
- Font sizes after subsetting and axis limiting: fontTools could not be installed here (PyPI 403).
- Opera Mini's current share in Nigeria (the "every second user" figure is from 2019, S34).
- How the prototype performs on a real low-end phone: no device or Lighthouse run was possible in this sandbox.
- How Android TalkBack reads a fallback-font ₦: not tested.
