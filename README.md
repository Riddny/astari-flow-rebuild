# Growth Audit — Astari

**Live:** https://riddny.github.io/astari-flow-rebuild/
Open straight on the prototype: https://riddny.github.io/astari-flow-rebuild/?open=proto

Five ideas to unlock more revenue from the traffic Astari already has, plus a clickable prototype of the onboarding and paywall rebuilt in Astari's own design. Only the order of screens and a few lines of copy change; the art direction is untouched.

## The five ideas

| # | Idea | What is there today | Potential outcome |
|:--|:--|:--|:--|
| 01 | Ask for permissions after the paywall | Apple's tracking prompt opens over the splash screen before Welcome; notifications are asked fourth | CR +10–15% |
| 02 | Show the time you said you would estimate | The notes question promises an estimate of time saved that no later screen shows | CR +10–20% |
| 03 | Put their hours and role in the paywall headline | "Get Unlimited Access" reads the same for every role | CR +15–20% |
| 04 | Make your proof numbers agree | Welcome says 180,000+ and 4.8, the paywall says 1M+ and 4.9, the US App Store shows 4.6 from 704 ratings | CR +10–15% |
| 05 | Sell lifetime against your own Yearly price | The ₪499.90 lifetime deal is anchored on "₪6,199.99 over 5 years" and a three-minute timer | ARPU +10–15% |

Run together: up to **+25% CR to purchase** and **+30% revenue**.

## Grounding

Every price, rating, quote and feature line comes from Astari's own App Store listing and in-app screens. Prices are shown as the Israeli storefront displays them in the app. The hours shown on the journey screen and the paywall are arithmetic on the user's own answer (hours a week × 52), not a claim.

Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps — not measured lift for Astari.

## Run locally

```bash
python3 -m http.server 8921
```

Then open http://localhost:8921/.
