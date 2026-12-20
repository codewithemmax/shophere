# 08. Type and colour

Status: research note, phase 1. Bound by the brief's hard rules: no green, teal or purple; no gradients, glass or blur; no emoji in the UI; text 4.5:1; large text and controls 3:1; 48 px targets; 360 px Android first.

## How this was researched, and its limits

- **No network from the sandbox.** `curl` and `pip install fonttools` fail with `CONNECT tunnel failed, response 403`. `web_fetch` returned HTTP 403 for every URL tried (Google Fonts CSS API, GitHub, raw.githubusercontent.com, m3.material.io, radix-ui.com, fontsource.org). The Playwright browser fails with `net::ERR_TUNNEL_CONNECTION_FAILED` and blocks `file:`.
- So I could not download any candidate font, and fontTools was not available. I inspected the five vendored files in `design/fonts/*.woff2` with a small Node script that brotli-decodes WOFF2 (`node:zlib`) and reads the `cmap`, `hmtx`, `name`, `GSUB` and `GPOS` tables. That is the same data fontTools reads.
- Every web claim below comes from a search-result snippet, not a page I read. Treat those claims as leads.
- All numbers marked "measured" come from code run in this session: WCAG 2.x relative luminance, OKLab/OKLCH (Ottosson), CIELAB L*, and Machado 2009 CVD matrices at severity 1.0 applied in linear RGB.

## 1. Sources

"blocked" = I tried to fetch the page and got HTTP 403. "snippet" = search result only, no fetch tried. None was fetched OK.

| # | Name | URL | Status |
|---|---|---|---|
| 1 | Google Fonts CSS API (text=₦ probe) | https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible+Next&text=%E2%82%A6 | blocked |
| 2 | Atkinson Hyperlegible Next repo | https://github.com/googlefonts/atkinson-hyperlegible-next | blocked |
| 3 | Material 3: how the colour system works | https://m3.material.io/styles/color/system/how-the-system-works | blocked |
| 4 | Radix Colors: understanding the scale | https://www.radix-ui.com/colors/docs/palette-composition/understanding-the-scale | blocked (snippet from the /docs/colors/ variant) |
| 5 | Fontsource: Ojuju | https://fontsource.org/fonts/ojuju/about | blocked |
| 6 | google/fonts METADATA for Ojuju | https://raw.githubusercontent.com/google/fonts/main/ofl/ojuju/METADATA.pb | blocked |
| 7 | material-color-utilities `hct.ts` | https://github.com/material-foundation/material-color-utilities/blob/main/typescript/hct/hct.ts | snippet |
| 8 | Machado, Oliveira, Fernandes 2009, CVD simulation (PDF) | https://inf.ufrgs.br/~oliveira/pubs_files/CVD_Simulation/Machado_Oliveira_Fernandes_CVD_Vis2009_final.pdf | snippet |
| 9 | colorspace (R): CVD emulation using Machado 2009 | https://colorspace.r-forge.r-project.org/articles/color_vision_deficiency.html | snippet |
| 10 | Adobe Fonts: Atkinson Hyperlegible Next | https://fonts.adobe.com/fonts/atkinson-hyperlegible-next | snippet |
| 11 | PR Newswire: Braille Institute launches Next | https://www.prnewswire.com/news-releases/braille-institute-launches-enhanced-atkinson-hyperlegible-font-to-make-reading-easier-302371657.html | snippet |
| 12 | Behind the Ship: lessons designing Ojuju | https://behindtheship.substack.com/p/bts-with-chisaokwu-joboson-lessons-on-designing-ojuju | snippet |
| 13 | Pimp my Type: Ojuju | https://pimpmytype.com/font/ojuju/ | snippet |
| 14 | everythingfonts: Ojuju metrics | https://everythingfonts.com/font/ojuju | snippet |
| 15 | everythingfonts: Atkinson Hyperlegible Next metrics | https://everythingfonts.com/font/atkinson-hyperlegible-next | snippet |
| 16 | Afrotype/danfo repo | https://github.com/afrotype/danfo | snippet |
| 17 | Creatives Note: Seyi Olusanya / Afrotype (Tac One) | https://thecreativesnote.substack.com/p/seyi-olusanya-of-afrotype-on-getting-into-type | snippet |
| 18 | google/fonts issue #11706 "Add Eleko" | https://github.com/google/fonts/issues/11706 | snippet |
| 19 | Bricolage Grotesque project page | https://ateliertriay.github.io/bricolage/ | snippet |
| 20 | fsymbols: naira sign (kobo usage) | https://fsymbols.com/emoji/naira-sign/?lang=fr | snippet |
| 21 | Pimp my Type: button contrast 3:1 | https://pimpmytype.com/color-contrast/ | snippet |

Content from snippets is paraphrased.

## 2. Findings

### 2.1 Why prices render as "₦2 , 200" (seen in `design/screenshots/basket-360.png`)

What I saw: on the Basket screen, `.price`, `dl.desc dd` and `.grand` show a wide gap around each comma, and the ₦ looks heavier and taller than the digits.

What I measured in the vendored files (default instance, units per em = 1000):

| Face | comma advance | digit "2" advance | comma ÷ digit | "2,200" width |
|---|---|---|---|---|
| Atkinson Hyperlegible Mono | 632 | 632 | 1.00 | 3160 |
| Atkinson Hyperlegible Next | 210 | 548 | 0.38 | 2602 |
| Ojuju | 238 | 524 | 0.45 | 2458 |

There are two causes:
1. **Monospace comma.** In Mono every glyph, including the comma, gets a 632-unit cell. At 36 px (`.grand`, `--fs-2xl`) the comma box is 22.8 px wide, against 7.6 px in Next. The comma sits in the middle of that cell, which produces the "2 , 200" look. This is how monospace fonts are designed; the font is not broken.
2. **No font in the stack has ₦.** None of the five WOFF2 files maps U+20A6 (section 2.2). Chrome falls back to the system font. On the sandbox that is Noto Sans (`fc-match monospace` → Noto Sans). On Android it is likely Roboto (not verified). So the ₦ comes from a different design than the digits next to it.

The fix, measured: set prices in **Atkinson Hyperlegible Next with `font-variant-numeric: tabular-nums`**. Next's `GSUB` lists a `tnum` feature (measured). Digits then line up in columns while the comma keeps its narrow 210-unit width. I did not measure the `tnum` digit widths because that needs GSUB lookup parsing.

### 2.2 Does each face contain ₦ (U+20A6)?

| Face (file) | ₦ | Notes, measured from cmap |
|---|---|---|
| Atkinson Next latin-ext | **no** | Contains ₹ U+20B9 and † U+2020. The file's `unicode-range` covers U+20A0–20AB, so a ₦ in the full font would have been included. Inference: Next v2.001 has no ₦. |
| Atkinson Mono latin-ext | **no** | Same range, same result. Also no ₹. |
| Atkinson Next / Mono latin | **no** | The latin subset does not cover U+20A6. |
| Ojuju latin | **no** | Only a latin subset is vendored. Whether the full Ojuju has ₦ is **not verified**. |

Related finding: the comment in `design/shophere-prototype.html` lines 29–31 says the latin-ext file covers ₦. The measurement above shows that comment is wrong.

Yoruba letters: Atkinson Next latin-ext lacks ṣ U+1E63 even though its range covers it (inference: the full font lacks it). ẹ and ọ (U+1EB9, U+1ECD) belong to Google's vietnamese subset, which is not vendored. Ojuju latin has combining dot below U+0323, but NFC-normalised text uses the precomposed letters, so those letters would fall back too.

Display candidates. I could not download any of them, so ₦ coverage is **not verified** for all:

| Face | Licence and origin (snippet) | Fit | ₦ |
|---|---|---|---|
| Ojuju (Ụdị Foundry, Chisaokwu Joboson) | OFL, Google Fonts; reverse-contrast variable font based on masquerades; claims 874 languages [12][13] | Strongly local. everythingfonts gives stroke contrast 43% and x-height 0.48 em [14]. Use only at 30 px and up. | not verified |
| Danfo (Afrotype) | OFL; Tuscan display face based on Lagos bus lettering; ELSH axis; snippet says it covers "Google SSA" [16] | Too ornate for a UI and loud at small sizes. Could work for one wordmark. | not verified |
| Tac One (Afrotype) | Google Fonts, single bold weight [17] | Single weight limits headings. | not verified |
| Eleko | Proposed in google/fonts #11706: weight 300–800, brush strokes, named after adire eleko, 505 glyphs, GF Latin Core plus African [18] | Good story for Adire blue. Not yet released, as far as I could tell. | not verified |
| Bricolage Grotesque (Atelier Triay) | OFL [19] | Neutral, not local. | not verified |
| Atkinson Next 800 as display | already vendored | The safest choice for legibility. | no (measured) |

### 2.3 Colour audit of the current tokens (measured)

Hue rule used here (OKLCH hue, applied when chroma ≥ 0.03): banned 115–225° (yellow-green, green, teal, cyan) and 272–345° (violet, purple, magenta). Allowed: 345–115° (crimson, red, orange, brown, gold) and 225–272° (blue). No current token falls in a banned band.

| Pair | Ratio | Pair | Ratio |
|---|---|---|---|
| ink #14213D on paper #F6F3EC | 14.41 | white on primary #1B3A6B | 11.27 |
| ink on surface #FFFFFF | 15.97 | white on mic #B23A0E | 5.99 |
| ink on surface-2 #EFEAE0 | 13.32 | ink on highlight #FFC72C | 10.24 |
| ink-2 #4B5468 on paper | 6.85 | primary on info-bg #E6EDF7 | 9.56 |
| ink-2 on surface-2 | 6.33 | warn-fg #6B4A00 on warn-bg #FFF4D1 | 7.34 |
| primary on paper | 10.17 | error-fg #A1261D on error-bg #FBE9E6 | 6.37 |
| mic on paper | 5.41 | white on error-fg | 7.47 |
| line #C9C2B4 on paper | 1.60 (decorative only, as the prototype says) | highlight on primary (focus halo in header) | 7.22 |
| ink on primary (focus ring inner part in header) | 1.42 | Alhaji Musa #8A5A00 on paper | 5.35 (lowest shop colour) |

All text pairs pass 4.5:1. The focus ring is ink 3 px plus a yellow 4 px halo. On paper the ink ring carries it (14.41) and on the blue header the yellow carries it (7.22). Keep both parts.

### 2.4 Colour-vision deficiency (Machado 2009, severity 1.0, measured)

I measured distinctness as OKLab ΔE. Below about 0.05 I treat two swatches as hard to tell apart. This threshold is my assumption, not a standard.

- **Mic vs error:** ΔE 0.056 with normal vision and 0.043 under tritan. The mic hue is "reserved", but the error red sits next to it.
- **Mic vs Oja Fresh #9A3412:** ΔE 0.052 with normal vision. A shop swatch reuses the mic hue.
- **Shop swatches:** Mama Ngozi vs Oja Fresh drops to 0.011 under protan. Iya Basira vs Emeka drops to 0.022 under protan. Error vs Oja Fresh is 0.006 at worst.
- **Ceiling:** a random search over 4,000 sets of 7 colours (allowed hues, white text ≥ 4.6:1, plus fixed primary, mic and ink) found a best worst-pair ΔE of only 0.047. Inference: with blue and red-to-gold hues only, 6 shop colours cannot be told apart reliably under CVD. Shop identity must come from the name and a monogram.
- The important pairs still hold under CVD: white on mic stays at 7.82 (protan), 5.21 (deutan) and 6.05 (tritan). White on primary stays ≥ 10.50.

### 2.5 Material 3 and Radix scale rules, checked

- M3 HCT says a tone difference of 50 guarantees 4.5:1 and 40 guarantees 3:1 [7]. My measured worst case on CIELAB L* is **4.484** at tones 50/100 and **3.170** at 60/100. WCAG does not allow rounding up, so use a tone gap of 51 or more for body text.
- Radix: 12 steps. Steps 1–2 are backgrounds, 3–5 component fills, 6–8 borders, 9–10 solid fills, 11–12 text. Radix guarantees steps 11 and 12 reach APCA Lc 60 and Lc 90 on step 2 [4]. That is APCA, not WCAG 2, so re-measure. In my Radix-structured OKLCH scales, **step 8 measures only 2.67–2.80:1 on white**. It fails 3:1 as a control edge [21]. A 3:1 step 8 for blue is #7496CD, and that drops to 2.71 on paper.

### 2.6 Naira formatting (measured, Node ICU 78.3; Bun 1.2.14 gives the same result)

| Call | Output |
|---|---|
| `en-NG`, `{style:'currency', currency:'NGN'}`, 2200 | `₦2,200.00` |
| same, 1234567.5 | `₦1,234,567.50` |
| same + `maximumFractionDigits: 0` | `₦2,200` |
| same + `trailingZeroDisplay: 'stripIfInteger'`, 2200 / 2200.5 | `₦2,200` / `₦2,200.50` |
| `currencyDisplay: 'name'` | `2,200 Nigerian nairas` |
| `en-US` or `en-GB` locale | `NGN 2,200.00` (with U+00A0) |
| `currencySign: 'accounting'`, −200 | `(₦200.00)` |

`formatToParts` returns currency `₦`, integer, group `,`, integer, decimal, fraction. There is no space after ₦. The snippet in [20] says kobo coins are rare in daily trade (not verified elsewhere).

## 3. Patterns to copy

1. **Proportional face with tabular figures for prices.** Use Next, whose `tnum` feature is measured in its GSUB, instead of a monospace font. Source: measurement in 2.1.
2. **A one-glyph ₦ face via `unicode-range: U+20A6`**, listed first in the price stack. This copies Google's own per-range `@font-face` pattern already in the prototype (lines 33–47). Source: the prototype CSS.
3. **Tone gap of 51 or more for text, 40 or more for controls.** Source: M3 HCT [7], corrected by the measurement in 2.5.
4. **12-step role scale** (backgrounds, fills, borders, solids, text). Re-check every step with WCAG 2, not APCA. Source: Radix [4].
5. **Machado 2009 matrices at severity 1.0 in linear RGB** for CVD checks in CI. Source: [8][9].
6. **Pin the locale to `en-NG`** and store money as integer kobo. Source: measurement in 2.6.
7. **A Nigerian-designed display face at large sizes only.** Ojuju (Ụdị) or Danfo (Afrotype) carry local identity [12][16]. Leave out their use in body text and prices.
8. **Show the ring in two colours** (ink plus yellow) so focus shows on both paper and blue. Source: measurement in 2.3.

What to take and leave from each reference:
- M3 [7]. Take: tone arithmetic. Leave: dynamic colour from wallpaper, which can produce banned hues.
- Radix [4]. Take: step roles. Leave: their APCA guarantee as proof of WCAG AA, and their teal, green and purple scales.
- Machado [8]. Take: severity-1.0 matrices. Leave: treating simulation as user testing.
- Ojuju [12][13]. Take: the wordmark and h1 voice. Leave: h2 and below, and prices.
- Danfo [16]. Take: the Lagos bus-lettering reference for a shop site. Leave: Danfo for the main app UI.
- Eleko [18]. Take: the adire story to watch for. Leave: depending on an unreleased font.

## 4. Mistakes to avoid

1. Monospace for currency. The comma gets a full digit cell, so "₦2 , 200" (measured 1.00 comma-to-digit ratio).
2. Trusting "150 languages" marketing [10][11] for ₦ or Yoruba. Check the cmap. Next has ₹ but no ₦ (measured).
3. Letting `navigator.language` choose the locale. `en-US` and `en-GB` give `NGN 2,200.00`.
4. Using `currencyDisplay:'name'` for speech. It says "Nigerian nairas".
5. Reusing the mic hue for shops or errors. Measured ΔE was 0.052 and 0.056.
6. Using step 8 of a scale as an input border. It measures 2.67:1.
7. Rounding 4.484 up to 4.5.
8. Vendoring only the latin subset of a display face and assuming accented shop names will render.

## 5. Recommendations for ShopHere screens

### Type scale (root 16 px; the Text size setting multiplies by 1.2 or 1.4)

| Token | Size / line-height | Face, weight | Used on |
|---|---|---|---|
| `--fs-sm` | 16 / 1.4 | Next 700 | Nav labels, badges, hints |
| `--fs-base` | 18 / 1.5 | Next 400 | Body. At 360 px this gives 41 characters per line in 328 px (measured), and 29 at 140% text. Mono would give 21. |
| `--fs-md` | 20 / 1.3 | Next 700 | h3, line-item prices |
| `--fs-lg` | 24 / 1.2 | **Next 800** (was Ojuju) | h2 ("Summary", shop card names), answer card `.pay` |
| `--fs-xl` | 30 / 1.15 | Ojuju 800 | h1 per screen, wordmark |
| `--fs-2xl` | 36 / 1.1 | Next 800, tnum | `.grand` total on Basket and Confirm |

Price CSS for all screens:

```css
@font-face { font-family: "ShopHere Naira"; src: url("fonts/naira.woff2") format("woff2"); unicode-range: U+20A6; font-weight: 400 800; }
.price, .grand, .answer .pay, dl.desc dd, td.mono {
  font-family: "ShopHere Naira", var(--font-body);
  font-variant-numeric: tabular-nums; font-weight: var(--fw-bold); }
```

Build `naira.woff2` from an OFL ₦ glyph with a matching stem weight. Noto Sans (OFL) has one; it is in the sandbox and draws the current fallback. Use it with its licence, or have the ₦ drawn to match Atkinson. Keep Mono only for order IDs and times in the agent log, if at all.

Money code: `const NGN = new Intl.NumberFormat('en-NG', {style:'currency', currency:'NGN', trailingZeroDisplay:'stripIfInteger'})`. Store integer kobo and format `kobo / 100`. **Recommendation: no kobo in the UI** for grocery prices. Whole naira gives `₦2,200`. Kobo appears only if a real amount has it. Say amounts with the existing `words()` plus "naira", never with `currencyDisplay:'name'`.

### Palette (measured ratios)

| Token | Hex | Key ratio |
|---|---|---|
| paper | #F6F3EC | ink 14.41 |
| surface / surface-2 | #FFFFFF / #EFEAE0 | ink 15.97 / 13.32 |
| ink / ink-2 | #14213D / #4B5468 | ink-2 on paper 6.85 (also the control border colour) |
| primary (Adire blue, step 9) | #1B3A6B | white 11.27 |
| primary step 11 (links on paper) | #2E599D | on paper 6.25, white on it 6.93 |
| mic (persimmon, mic only) | #B23A0E | white 5.99; deutan-simulated 5.21 |
| highlight (deals, best price, focus halo) | #FFC72C | ink 10.24; on primary 7.22 |
| warn fg / bg | #6B4A00 / #FFF4D1 | 7.34 |
| **error fg (changed)** | **#7F1D1D** (was #A1261D) | on error-bg #FBE9E6 8.54; white 10.02; ΔE vs mic ≥ 0.120 under every CVD type |
| info fg / bg | #1B3A6B / #E6EDF7 | 9.56 |

Per screen:
- **Basket** (`basket-360.png`): set `.price`, `dl.desc dd` and `.grand` with the CSS above. Change the "Summary" h2 to Next 800. Draw the shop card's colour as a 6 px left edge, next to a 40 px monogram tile (ink on surface-2, 13.32:1). The name stays in ink.
- **Results comparison strip / table**: prices right-aligned with tabular nums. The "Best price" tag is ink on #FFC72C (10.24) with an icon and the word.
- **Mic button (all screens)**: #B23A0E with white icon and label. Move Oja Fresh off #9A3412 to any non-persimmon colour. The monogram, not the colour, tells shops apart.
- **Error states** ("shop answer blocked as unsafe", "payment window blocked", `.btn-danger`): use #7F1D1D on #FBE9E6 or white on #7F1D1D, always with an icon and a word.
- **Inputs (Settings, checkout)**: 2 px border in ink-2 #4B5468 (6.85 on paper). Never use a light step 8.
- **Header wordmark and h1**: Ojuju 800 at 30 px or more, white on primary (11.27). Remove the comment in the prototype at lines 29–31 that says ₦ is covered.

## 6. Could not verify

- Whether the full (unsubset) Ojuju, Danfo, Tac One, Eleko or Bricolage Grotesque contain ₦. To check by hand: `python3 -c "from fontTools.ttLib import TTFont; print(0x20A6 in TTFont('Font.ttf').getBestCmap())"` on each family's TTF from github.com/google/fonts.
- Whether the full Atkinson Hyperlegible Next lacks ₦ and ṣ. This is a strong inference from the subset ranges, not read from the full TTF.
- The width of `tnum` digits in Next, and widths at weight 700. I measured the default instance only. HVAR may change advances.
- Which font draws ₦ on real Android phones (Roboto is assumed), and how TalkBack and NVDA read `₦2,200`.
- Eleko's release status, and the Ojuju attribution beyond the snippets (Ụdị Foundry, Chisaokwu Joboson, Mirko Velimirović).
- Exact Radix and M3 published hex values. I built Radix-structured scales myself and did not copy theirs.
- Whether kobo coins are rare in daily trade. The only source is one snippet [20].
- No rendered screenshot of the fix. The local browser blocks `file:` URLs.
