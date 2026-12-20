# ShopHere

ShopHere is a voice-first marketplace concept for everyday shoppers in Nigeria. It aims to combine the familiarity of a marketplace app with an agent that can ask independent shop agents about stock and prices. Voice is an optional way to shop—not a replacement for browsing or buttons—and the shopper remains in control of every purchase.

## Intended experience

- **Shop by browsing or voice.** Use familiar categories, deals, nearby shops, usual purchases, basket, and orders, or describe a shopping need in natural language.
- **Review and edit results.** Turn spoken requests into a visible, editable list; present shop responses and comparisons as understandable cards.
- **Keep confirmation explicit.** The agent must not pay or place an order without the shopper's clear confirmation. A complete shopping flow must remain possible without a microphone.
- **Design for the audience.** Prioritize clear language, large touch targets, naira prices, accessibility for blind and low-vision shoppers, and tolerance for slow data and unsupported microphones.
- **Make trust visible.** Use invented demo shops and data, show what the agent did and shared, and keep personal details away from shops until the shopper confirms.

## Agent and privacy principles

The brief describes a front agent that can ask a limited set of independent shop agents for product information, compare their answers, and report back. Shop replies are untrusted data, not instructions. The proposed design includes safeguards against unsafe shop responses, narrowly scoped shop requests, and a visible record of information shared. The shopper's name, phone number, address, and payment details must not be sent to shops as part of product enquiries.

These are project requirements, not claims that an agent network or its safeguards have been implemented.

## Prototype screens

[`Shop_by_Ear_screens_small.html`](Shop_by_Ear_screens_small.html) is a standalone screen showcase from the earlier “Shop by Ear” concept. It includes:

- Home, listening, and shop-consent screens
- Results, product details, and basket
- Shop checkout windows
- Orders and settings
- Microphone-not-supported and checkout-window-blocked states

The showcase is a design reference; it is not a production app or evidence that these flows are functional.

## Project files

- [`ShopHere - Claude Code project prompt.md`](ShopHere%20-%20Claude%20Code%20project%20prompt.md) — the full product brief, requirements, and proposed phased workflow.
- [`Shop_by_Ear_screens_small.html`](Shop_by_Ear_screens_small.html) — the standalone prototype screen showcase.
- [`docs/system/README.md`](docs/system/README.md): the integrated system design (architecture, the ten pillars, reconciled decisions, open decisions, phase plan).
- [`docs/system/agent-architecture.md`](docs/system/agent-architecture.md): agent, tools, injection guard and failure recovery.
- [`docs/system/platform.md`](docs/system/platform.md): deployment, key handling, catalogues, performance and security headers.
- [`docs/system/trust-and-ux.md`](docs/system/trust-and-ux.md): privacy and compliance, personalization, and the UI spec (Adire Blue direction).
- [`design/shophere-prototype.html`](design/shophere-prototype.html): the redesigned, clickable UI prototype (simulated data, no network calls), with self-hosted fonts in `design/fonts/` and screenshots in `design/screenshots/`.

## Status and next work

This repository currently contains the project brief and prototype artifact. The research, name clearance, design exploration, application, agent integration, accessibility testing, and deployment described in the prompt remain future work. The brief itself says its preliminary name searches are not official clearance; ShopHere should be treated as a working name, not a verified trademark or domain.

The proposed workflow proceeds in phases: name and product research; design directions and design system; a static marketplace shell; voice interactions and a no-microphone path; the agent network and safeguards; accessibility, mobile, performance, and offline work; then deployment and challenge conformance checks. The prompt requires Bun for project commands and Node 22+ for the challenge's own scripts.

There are no application setup or run instructions yet because this update does not implement the application.
