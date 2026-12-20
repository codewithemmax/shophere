# 04. Voice UI and conversational commerce

Scope: hold-to-talk vs tap-to-talk, live transcript, speech to editable list, correcting mis-heard words, voice confirm, spoken read-back, earcons and haptics, mic denied or unsupported, noisy markets. Written against `docs/system/trust-and-ux.md` and `design/shophere-prototype.html`.

**Method note, read first.** Every `web_fetch` from this sandbox returned HTTP 403 (proxy block), including MDN, arXiv, GitHub, WhatsApp FAQ, Google and Apple. `curl` failed the same way ("CONNECT tunnel failed, response 403"). Web search worked. So no page was fetched in full. Every finding below comes from the text of a search-result snippet for that URL. Status in the table is therefore "blocked" for every row, with "snippet seen" to show the evidence is a search excerpt. Treat anything beyond the snippet as not verified until someone opens the page. Quotes are kept short and paraphrased.

## 1. Sources

| # | Name | URL | Status |
|---|------|-----|--------|
| S1 | MDN, SpeechRecognition interface | https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition | blocked (403); snippet seen |
| S2 | MDN, SpeechRecognitionErrorEvent.error | https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognitionErrorEvent/error | blocked; snippet seen |
| S3 | MDN, SpeechRecognition.processLocally | https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition/processLocally | blocked; snippet seen |
| S4 | MDN, SpeechRecognition.available() | https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition/available_static | blocked; snippet seen |
| S5 | MDN, Using the Web Speech API | https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API/Using_the_Web_Speech_API | blocked (direct fetch 403); no snippet used |
| S6 | Chrome blog, New in Chrome 139 (on-device speech) | https://developer.chrome.com/blog/new-in-chrome-139 | blocked; snippet seen |
| S7 | W3C Web Speech API explainer, contextual biasing | https://github.com/WebAudio/web-speech-api/blob/main/explainers/contextual-biasing.md | blocked; snippet seen |
| S8 | Chromium issue 521896368 (on-device routing) | https://issues.chromium.org/issues/521896368 | blocked; snippet seen |
| S9 | Google issue 582928431 (interim results bug) | https://issuetracker.google.com/issues/582928431 | blocked; snippet seen |
| S10 | W3C Vibration API implementation report | https://w3c.github.io/vibration/reports/implementation.html | blocked; snippet seen |
| S11 | LambdaTest, Vibration API support | https://www.lambdatest.com/web-technologies/vibration-ie | blocked; snippet seen |
| S12 | Google conversation design, Confirmations | https://developers.google.com/assistant/conversation-design/confirmations | blocked (direct fetch 403); snippet seen |
| S13 | Google conversation design, Informational statements | https://developers.google.com/assistant/conversation-design/informational-statements | blocked; snippet seen |
| S14 | Google conversation design, Errors | https://developers.google.com/assistant/conversation-design/errors | blocked; snippet seen |
| S15 | Google, Dialogflow tips (no-input / no-match limit) | https://developers.google.com/assistant/df-asdk/dialogflow/tips | blocked; snippet seen |
| S16 | Google conversation design, Commands | https://developers.google.com/assistant/conversation-design/commands | blocked; snippet seen |
| S17 | Amazon Alexa design guide, What Alexa says | https://developer.amazon.com/fr/designing-for-voice/what-alexa-says | blocked; snippet seen |
| S18 | Amazon Alexa, Requirements for skills that allow purchases | https://developer.amazon.com/ja-JP/docs/alexa/custom-skills/requirements-for-skills-that-allow-purchases.html | blocked; snippet seen |
| S19 | Amazon help, voice code for purchases | https://www.amazon.com/gp/help/customer/display.html?nodeId=GAA2RYUEDNT5ZSNK | blocked; snippet seen |
| S20 | Alexa sample skill README (respond in the mode used) | https://github.com/alexa-labs/skill-sample-nodejs-space-explorer/blob/master/README.md | blocked; snippet seen |
| S21 | Apple HIG Siri (official) | https://developer.apple.com/design/human-interface-guidelines/siri | blocked (direct fetch 403); no snippet used |
| S22 | Apple iOS HIG Siri, unofficial mirror (older edition) | https://codershigh.github.io/guidelines/ios/human-interface-guidelines/features/siri/index.html | blocked; snippet seen |
| S23 | WhatsApp FAQ, send voice messages (Android) | https://faq.whatsapp.com/android/chats/how-to-send-voice-messages?lang=en | blocked (direct fetch 403); snippet seen |
| S24 | WhatsApp FAQ, preview a voice message | https://faq.whatsapp.com/android/chats/how-to-preview-a-voice-message/ | blocked; snippet seen |
| S25 | WhatsApp FAQ, voice message transcripts | https://faq.whatsapp.com/241617298315321?cms_platform=android | blocked; snippet seen |
| S26 | Meta, WhatsApp multi-product message templates | https://developers.facebook.com/documentation/business-messaging/whatsapp/catalogs/mpm-template-messages | blocked; snippet seen |
| S27 | WhatsApp FAQ, about shopping on WhatsApp | https://faq.whatsapp.com/general/chats/about-shopping-on-whatsapp?lang=tl | blocked; snippet seen |
| S28 | PCMag, Google Assistant orders Walmart groceries | https://www.pcmag.com/news/google-assistant-can-now-order-your-walmart-groceries | blocked; snippet seen |
| S29 | Progressive Grocer, Walmart Voice Order | https://www.progressivegrocer.com/walmart-debuts-voice-order-google-assistant | blocked; snippet seen |
| S30 | Engadget, Siri adds to Walmart order | https://www.engadget.com/2019/11/13/siri-walmart-grocery-order/ | blocked; snippet seen |
| S31 | Instacart help, Apple Intelligence shopping | https://kohls.instacart.com/help/section/2893565984/706871262 | blocked; snippet seen |
| S32 | Edinburgh International Accents of English Corpus (arXiv 2303.18110) | https://arxiv.org/html/2303.18110 | blocked (direct fetch 403); snippet seen |
| S33 | ASR for Nigerian-accented English (OpenReview) | https://openreview.net/forum?id=obP2Xxj7oy | blocked; snippet seen |
| S34 | ASR for Nigerian-accented English, Indaba poster | https://storage.googleapis.com/indaba-public/poster_Oreoluwa_Babatunde.pdf | blocked; snippet seen |
| S35 | End-to-end ASR for Nigerian Pidgin (PMLR) | https://proceedings.mlr.press/v302/rufai26a.html | blocked; snippet seen |
| S36 | VERSE: screen readers and voice assistants (Microsoft Research, ASSETS 2019) | https://www.microsoft.com/en-us/research/wp-content/uploads/2019/07/VERSE_ASSETS_CAMERA_READY_TAGGED.pdf | blocked; snippet seen |
| S37 | Revamp: online shopping for BLV users (CHI 2021) | https://arxiv.org/abs/2102.00576v1 | blocked; snippet seen |
| S38 | Voice-based computer-using agent for VI shoppers (CHI 2026 programme) | https://programs.sigchi.org/chi/2026/program/content/222205 | blocked (direct fetch 403); snippet seen |
| S39 | Listening rates of blind and sighted people (NSF PAR) | https://par.nsf.gov/servlets/purl/10063856 | blocked; snippet seen |
| S40 | Brewster, earcons in telephone interfaces (HCI 97) | https://www.dcs.gla.ac.uk/~stephen/papers/HCI97.PDF | blocked; snippet seen |
| S41 | Hoggan & Brewster, earcons to tactons (ICMI 07) | https://www.dcs.gla.ac.uk/~stephen/papers/ICMI07.pdf | blocked; snippet seen |
| S42 | BBC accessibility, TalkBack audio conflict | https://www.bbc.co.uk/accessibility/forproducts/guides/mobile/audio-conflict | blocked; snippet seen |
| S43 | W3C Understanding WCAG 2.5.7 Dragging Movements | https://www.w3.org/WAI/WCAG22/Understanding/dragging.html | blocked; snippet seen |
| S44 | CONVOIFILTER, cocktail-party ASR (arXiv 2308.11380) | https://arxiv.org/pdf/2308.11380v3 | blocked; snippet seen |

## 2. Findings

Each finding says **Seen** (in the snippet) and, where I go further, **Infer**.

### 2.1 Web Speech API on Android Chrome
- **Seen (S1):** `continuous` defaults to false (single result). `interimResults` returns results whose `isFinal` is false. `maxAlternatives` defaults to 1. A `phrases` property takes `SpeechRecognitionPhrase` objects "for contextual biasing". In some browsers audio is sent to a web service, so recognition fails offline unless `processLocally` forces on-device recognition.
- **Seen (S6):** Chrome 139 lets sites check on-device availability per language, prompt to install the language pack, and choose on-device or cloud.
- **Seen (S8):** once a language pack is installed, Chrome may still route to on-device even when `processLocally` is false.
- **Seen (S9):** a Chrome on-device bug returned interim results even with `interimResults = false`; a demo broke until it checked `isFinal` itself.
- **Seen (S7):** contextual biasing takes a phrase list plus boost values to raise accuracy on domain words.
- **Seen (S2, search summary):** error codes include `not-allowed`, `service-not-allowed`, `no-speech`, `audio-capture`, `network`, `aborted`.
- **Infer:** `phrases` is the right place for "garri", "ofada", "congo", "egusi", shop names. Support on Android Chrome is not verified (see section 6). Always read `isFinal`, never trust the flag alone. Offline means voice fails unless an on-device en pack is installed; `en-NG` on-device availability is not verified.

### 2.2 Nigerian accents and Pidgin
- **Seen (S32):** across models tested on the Edinburgh accents corpus, accuracy drops for Indian, Jamaican and Nigerian English speakers. The best model averaged 19.7% WER vs 2.7% on US English read speech.
- **Seen (S34):** a poster on Nigerian-accented English reports a baseline library at 44.2% WER on that test data. Which library is not visible in the snippet.
- **Seen (S33):** fine-tuned models on Nigerian-accented data reached 8.2% (QuartzNet) and 14.9% (XLS-R) WER.
- **Seen (S35):** best Nigerian Pidgin model reached 29.6% WER on test.
- **Infer:** the browser engine is not tuned for Nigerian speech, so expect roughly one word in five wrong, worse for Pidgin and market words. Editing must be a first-class step, not a recovery path. Pidgin voice confirm ("make you order am") should not be trusted until tested.

### 2.3 Hold-to-talk, lock, cancel (WhatsApp voice notes)
- **Seen (S23, S24):** WhatsApp: tap and hold the mic to record; slide up to lock hands-free recording; slide left to cancel. The preview FAQ describes stopping a locked recording to listen before sending.
- **Seen (S43):** WCAG 2.2 SC 2.5.7 (AA): anything done by dragging must also work with a single pointer without dragging.
- **Infer:** Nigerian shoppers already know hold, slide-up-to-lock and slide-left-to-cancel from WhatsApp. Copy the gesture, but each gesture needs a tap equivalent on screen (2.5.7, and 2.5.1 for path gestures). Holding is hard for screen reader users (TalkBack needs double-tap-and-hold) and for people with tremor; tap mode is required, not optional.

### 2.4 Transcripts as text people can read
- **Seen (S25):** WhatsApp voice message transcripts show voice notes as text; framed for deaf and hard-of-hearing users; must be enabled on the device. A third-party write-up (not in table) says processing is on-device.
- **Infer:** "what I heard" as visible text matches a pattern users already have. It is also the caption for spoken input.

### 2.5 Confirmation, read-back, brevity
- **Seen (S12):** Google separates implicit confirmation (restate and move on; user may correct, "no, 3 people") from explicit confirmation (needs yes/no), and uses explicit confirmation before a purchase.
- **Seen (S13):** spoken prompts lead with the implicit confirmation, then the new information, because spoken English puts the key point at the end (End-Focus Principle). Google also advises against vague intros like "Here's what I found" when list size or criteria can be stated.
- **Seen (S17):** Alexa: be concise; long responses are harder to follow and remember. Read successive ideas separately and pause between ideas, not inside them.
- **Seen (S16):** Google warns that making users memorise commands like "keep shopping" and "check out" is a burden.
- **Seen (S18, S19):** Alexa skills selling items of $100 or more must offer a four-digit voice code; Amazon lets users set a voice code to prevent accidental orders.
- **Seen (S22, older Siri HIG):** do not make people wait; when clarification is needed, offer focused choices that reduce further prompting.
- **Infer:** ShopHere's single phrase "place order" fits S12's explicit confirm but clashes with S16's warning. Mitigate by always showing the phrase on screen next to the button. Read-back should follow S13: "Three shops, five thousand eight hundred naira total" first, details after, with pauses between shops (S17).

### 2.6 Errors and reprompts
- **Seen (S14, S15):** Google names No Input and No Match errors; Dialogflow ends the conversation after three combined no-input/no-match attempts.
- **Infer:** after two misses, stop asking for speech and move focus to the typed list. Never loop a reprompt in a market.

### 2.7 Voice grocery products
- **Seen (S28):** Walmart via Google Assistant: "add (product) to my cart"; with several matches, the assistant suggests one with its price to accept or reject.
- **Seen (S29):** saying "milk" adds the milk the customer usually buys.
- **Seen (S30):** Siri "add to Walmart" builds the list over time; ordering happens later in the app.
- **Seen (S31):** Instacart via Siri adds items only from the top 25 "Buy It Again" items, and tells users to say the name clearly.
- **Infer:** big players restrict voice to adding known items and leave checkout to the screen. That supports ShopHere's "voice builds the list, screen finishes" model and the "Your usual" shortcut.

### 2.8 WhatsApp commerce
- **Seen (S26):** in multi-product messages users browse, add or remove items, then submit the cart; the business receives the order by webhook.
- **Seen (S27):** WhatsApp is removing order tools from the Business app from 15 November 2026; customers can still send carts and confirm details in chat.
- **Infer:** the familiar WhatsApp model is "send a cart, the seller confirms". ShopHere's per-shop basket and per-shop checkout match that mental model.

### 2.9 Blind and low-vision shoppers
- **Seen (S36):** survey of 53 legally blind people: voice assistants are convenient but cannot go deep into content or give an overview of alternatives; screen readers give fine control at the cost of convenience. VERSE added screen-reader-style navigation to a voice assistant and tested it with 12 blind users.
- **Seen (S37):** Revamp (8 BLV users) helped locate key information faster and used reviews to describe product appearance.
- **Seen (S38):** CHI 2026 Wizard-of-Oz study with 12 visually impaired participants shopping with a voice-based computer-using agent; snippet notes product details live in images with poor alt text.
- **Seen (S39):** blind and low-vision people generally have higher listening rates than sighted people; the paper calls for a wider range of speech rates.
- **Infer:** blind shoppers need both: a quick spoken summary and a page they can step through with TalkBack. The 0.8 to 1.2 speed range in the spec is too narrow for experienced screen reader users. Grocery items need text attributes (size, weight, ripeness) since photos are useless to them.

### 2.10 Earcons, haptics, audio conflicts
- **Seen (S40):** earcons recalled at 73% after redesign; still recalled a week later; personal training beat text-only training.
- **Seen (S41):** after training with earcons, participants recognised the same messages as vibration patterns (tactons) at 85% stationary and 79% (or 76%, two copies differ) when mobile.
- **Seen (S10, S11):** `navigator.vibrate` never shipped in Safari or any WebKit browser; Firefox dropped it in v129; Chrome on Android supports it.
- **Seen (S42):** on Android, TalkBack audio takes precedence over other audio by default.
- **Infer:** a small set of earcons (start, stop, item added, error) is learnable. Haptics work on Android Chrome only, which is ShopHere's main target; never rely on them. The prototype's start earcon (880 Hz, 90 ms, `earcon()` around line 1066) plays as recognition begins and may be captured as audio; start recognition after the tone ends (not verified on device).

### 2.11 Noise
- **Seen (S44):** with a close microphone in ideal conditions, ASR WER is usually below 5%; the paper studies overlapping speakers ("cocktail party") as the hard case.
- **Infer:** a market has overlapping voices, generators and hawkers. Hold-to-talk limits how much noise gets in and gives a clear end. Prompt "hold the phone close" on not-heard. Offer typed input before a second retry, not after a third.

## 3. Patterns to copy

1. **Hold, slide up to lock, slide left to cancel.** Source: WhatsApp (S23, S24). Take: the exact gesture Nigerians already use. Leave: gesture-only operation; add visible "Lock" and "Cancel" buttons (S43).
2. **Implicit confirm for list items, explicit confirm for payment.** Source: Google (S12). Take: items appear without a question; only ordering asks. Leave: yes/no phrasing for the final step ("yes" is too easy to hear by accident in a crowd).
3. **Summary first, detail after, pause between ideas.** Source: Google End-Focus (S13), Alexa (S17). Take: "Three shops, ₦5,800 total. Delivery by 4 pm." then per-shop lines. Leave: one long sentence containing every price.
4. **Say a generic word, get your usual brand.** Source: Walmart (S29), Instacart "Buy It Again" (S31). Take: "bread" maps to the loaf in "Your usual", shown as an editable row. Leave: silent substitution; the row must show which item was chosen and a "Change" button.
5. **One suggestion with price, accept or reject.** Source: Walmart on Google Assistant (S28). Take: for ambiguous items show the best match plus "Other options (3)". Leave: reading a list of all matches aloud.
6. **A guard on purchases by voice.** Source: Alexa voice code (S18, S19). Take: voice confirm is a setting, off for first-time shoppers, and checkout always opens a screen. Leave: a spoken PIN; saying a PIN aloud in a market leaks it.
7. **Transcript as visible text.** Source: WhatsApp transcripts (S25). Take: "What I heard" is always shown and editable. Leave: hiding it behind a tap.
8. **Bias the recogniser with your own vocabulary.** Source: Web Speech `phrases` (S1, S7). Take: send item names, units and shop names as phrases. Leave: assuming it works; feature-detect and fall back to correction memory.
9. **Short learnable earcon set mirrored by vibration.** Source: Brewster (S40, S41). Take: 3 to 4 distinct sounds, each paired with a vibration pattern on Android. Leave: musical flourishes or more than four sounds.

## 4. Mistakes to avoid

1. **Hold-only mic.** TalkBack users and people with tremor struggle to hold; WCAG 2.5.7 wants a single-pointer path (S43). The prototype does have tap mode (`wireMic`, around line 1226); make tap mode the default when the "I use a screen reader" setting is on.
2. **Reading interim words to a screen reader.** The spec already avoids this. Also never speak with `speechSynthesis` while TalkBack is talking; TalkBack wins on Android (S42) and the two voices overlap.
3. **Memorised command words.** Google warns against them (S16). Do not require "place order" without showing it; do not add more voice commands than "place order", "stop" and "start again".
4. **Endless reprompts.** Dialogflow caps at three (S15). In a market, two misses then the typed list.
5. **Trusting `isFinal` defaults or offline voice.** Chrome had an on-device bug (S9); cloud recognition fails offline (S1). The offline state must disable the mic with a reason, not show "not heard".
6. **Relying on vibration.** Not available on iPhone at all (S10, S11). Every haptic must duplicate a visible and audible cue.
7. **Too narrow a speech-rate range.** Blind users listen faster (S39); 1.2x max will feel slow to many.
8. **Spoken PIN or "yes" as payment confirm.** Overheard or misheard in crowds; Alexa accidental-order coverage (S19) shows the risk is real.
9. **Reading every option aloud.** Voice assistants cannot give an overview of alternatives (S36). Speak the best answer and the count; let the screen hold the rest.

## 5. Recommendations for ShopHere screens

**Persistent mic (all screens, component "Persistent mic").**
- Keep hold-to-talk. Add WhatsApp-style lock: while holding, a "Lock" chip appears 72 px above the mic; slide up or tap it to keep listening hands-free. A "Cancel" chip appears to the left; slide left or tap it to discard. Both chips 48 px minimum, icon plus word.
- When "I use a screen reader" is on, default to tap mode and label the button "Tap to talk".
- Start recognition only after the start earcon ends (about 100 ms).

**Listening sheet (component "What I heard" line and "List that builds itself").**
- Final chunks become item rows immediately (implicit confirm, S12). Each row: item, quantity stepper, matched product with price, "Change". Rows with low confidence (use `confidence` and `maxAlternatives` 3 if supported, not verified) get a "Check this" badge with icon plus word and offer the alternatives as chips.
- Correction memory as in the spec, plus feed corrected words into `phrases` next time if supported.
- After 8 s of silence: "I didn't hear anything." After the second miss in one session: move focus to "Type instead" and say "Typing may be easier here."

**Results / comparison (component "Answer card").**
- Spoken summary leads with count and best total (S13), then pauses. Do not read every card.

**Confirm card (component "Confirm card" and "Hear it").**
- Read-back order: total, number of shops, delivery time, then each shop with a pause between (S17). Repeat button: "Hear it again".
- Voice confirm phrase "place order" printed on the button area. Voice confirm is off until the shopper has finished one order by tap; Settings > Talking > "Confirm orders by voice".
- Any non-match shows "I heard 'X'. Nothing was ordered." (already in spec, keep it).

**Settings > Reading and text (component "Segmented control", voice speed).**
- Widen speed to 0.8, 1.0, 1.25, 1.5, 2.0. Keep "Normal" as default.

**Settings > Talking.**
- Add "Sounds" and "Vibration" switches (vibration hidden when `navigator.vibrate` is absent). Add a "Hear the sounds" sample row for each earcon: started, stopped, item added, problem.

**States (component "Alert" / status).**
- Map error codes: `not-allowed` and `service-not-allowed` -> Mic permission denied state; `audio-capture` -> "No microphone found"; `network` -> Offline state with mic disabled; `no-speech` -> Not heard. All keep the text box in the panel.
- Noisy-market tip on "Not heard": "Hold the phone close to your mouth and speak after the beep."

**Orders, "What the agent did" (component "Timeline").**
- Show the raw "What I heard" and the corrected text side by side for each order, so a shopper can see what was changed.

## 6. Could not verify

- No page was fetched; all evidence is from search snippets. The official Apple HIG Siri page and MDN "Using the Web Speech API" gave no usable snippet.
- Whether Android Chrome supports `SpeechRecognition.phrases`, `processLocally`, `available()` or `install()` today: not verified.
- Whether `en-NG` is accepted as a recognition language on Android Chrome, and whether an `en-NG` synthesis voice exists on common Android phones (the prototype sets `u.lang = "en-NG"`): not verified.
- Which "baseline library" scored 44.2% WER in S34: not verified.
- WhatsApp's exact on-screen behaviour of the lock and preview controls on current Android builds: not verified beyond the FAQ snippets.
- Whether the start earcon is captured by recognition on real devices: not verified; needs a device test.
- Instacart's own in-app voice search and Jumia/Konga voice features: no evidence found in searches.
- Study findings for S38 (CHI 2026) beyond method and motivation: not verified.
