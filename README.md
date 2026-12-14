# Growth Audit — Ling

**Live:** https://bterzic123.github.io/ling-flow-rebuild/  ·  Prototype: https://bterzic123.github.io/ling-flow-rebuild/?view=proto

Five ranked ideas, plus a clickable prototype of Ling's onboarding and paywall rebuilt in Ling's own design. It shows three phones side by side, one for each way people arrive: the "Tired of Duolingo's AI?" Meta ad, the "Learn basic Thai" Meta ad, and a plain App Store install.

| # | Idea | Screen | Expected impact |
| :-- | :-- | :-- | :-- |
| 1 | Name their language in the paywall headline | Paywall | CR +15–20% |
| 2 | Let them hear a first word before you ask | First word | CR +10–20% |
| 3 | Show their path before the price | Path | CR +10–20% |
| 4 | Make "Preparing Lessons" read their answers back | Loader | CR +10–15% |
| 5 | Put 4.7 stars from 18K ratings next to the plans | Paywall | CR +5–10% |

The paywall's X closes straight into the app. It never opens a second paywall or an offer.

## Where the facts come from

- **The Ling iOS app**, recorded 14 December 2026 on an EU storefront: screens, copy, illustrations, the three reviews, and the prices (EUR 79.99 a year with a 7-day free trial, EUR 14.99 a month, EUR 249.99 lifetime on the Pro tab).
- **The US App Store listing**, version 9.3.0: 4.7 from 18K ratings, 80 languages, the Apps We Love feature, and "annual plans include a 7-day free trial".
- **The Meta Ad Library**, Ling's page: the ads.

Dark mode is an approximation.

*Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps — not measured lift for Ling.*

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.
