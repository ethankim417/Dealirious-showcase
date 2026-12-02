# Dealirious

**Official game deals for South Korea, in one place.**

I built Dealirious because finding a sale meant checking each storefront separately. Now I can browse official deals, see how a price compares with its recorded history, and save games until they hit a price worth paying.

**[Open the live demo](https://dealirious.ethankim.cc/)** · [See the walkthroughs](#in-action) · [Explore the architecture](#architecture)

[![Dealirious desktop dashboard with the PlayStation tab selected, featuring a sale and store navigation](assets/dashboard.png)](https://dealirious.ethankim.cc/)

## Objectives & outcomes

| Objective | What shipped |
| --- | --- |
| Check official sales without visiting every store | One Korea-focused dashboard with Steam, PlayStation, Epic, Ubisoft, Meta Quest, and GOG tabs. |
| Tell a worthwhile sale from a big percentage badge | Recorded price history, historical-low indicators where supported, and review scores where available. |
| Save a game rather than buy it at the wrong time | Google sign-in, a synced wishlist, per-game price or discount targets, and a weekly email digest for qualifying matches. |
| Keep the demo low-maintenance | Daily deal refreshes and a separate history import run through GitHub Actions; Vercel serves the app and its APIs. |

## In action

**Browse across storefronts** · Steam, PlayStation, and Epic in the same interface.

![Animated walkthrough switching from Steam to PlayStation to Epic](assets/store-browsing.gif)

**Check the price history** · Open a deal and switch the chart to a one-year view. A selectable range doesn't imply that every date has data.

![Animated walkthrough opening a Steam deal, scrolling to its recorded price history, and switching to the one-year range](assets/price-history.gif)

**On mobile** · The same regional storefronts and deal cards, adapted for a narrow screen.

<img src="assets/mobile.png" width="320" alt="Dealirious Steam dashboard on a mobile viewport">

## Architecture

The dashboard reads a validated snapshot so browsing doesn't depend on six stores responding on every page load. Vercel functions handle search, wishlist price checks, history queries, and alert delivery when needed.

![Runtime architecture: browser reads static deal data and calls Vercel functions, Firebase handles Google sign-in and wishlist state, and the functions check storefronts and send email through Resend](assets/runtime.svg)

![Refresh pipeline: GitHub Actions collects and validates storefront data, publishes the deal snapshot and history, and triggers a Vercel deployment](assets/pipeline.svg)

| Layer | Technology |
| --- | --- |
| Interface | React, TypeScript, Vite, Tailwind CSS, Recharts |
| Hosting and APIs | Vercel static hosting and Functions |
| Accounts and wishlist | Firebase Authentication (Google), Cloud Firestore |
| Data and delivery | Node.js collectors on GitHub Actions, storefront feeds, IsThereAnyDeal for supported PC history, Resend for email |
| Verification | Automated data validation and Playwright browser smoke tests |

## Technical challenges

- **Regional prices are not interchangeable.** A U.S. discount isn't evidence of a Korean discount. The collectors check storefront region and currency before accepting prices. GOG's USD listings are labeled rather than presented as official KRW prices.
- **Names are not product IDs.** Korean and English titles can refer to the same game, while a deluxe edition or upgrade can look nearly identical. The wishlist refresh checks the saved storefront ID directly and uses edition-aware matching for cross-store comparisons. Official localized names are used when available.
- **A short archive cannot prove an all-time low.** The history combines daily observations with verified older PC data when the storefront and currency match. Charts show observed periods, leave gaps visible, and don't imply that each title has the full selectable range.
- **A provider outage should not become a fresh sale.** The refresh validates the deal snapshot against the history it records before publishing. If a storefront can't confirm a current offer, the app can disclose an older snapshot or show an unavailable state. It does not promote unverified Quest offers as current discounts.

## Scope

Dealirious is designed for South Korea. Nintendo isn't included because I couldn't verify a suitable official feed, and Quest coverage depends on what Meta exposes. Prices in the captures reflect the capture date, not a current quote.

This is a public portfolio case study. The application source is kept in a separate private repository.

[Try Dealirious](https://dealirious.ethankim.cc/) · [Capture details](assets/CAPTURES.md)
