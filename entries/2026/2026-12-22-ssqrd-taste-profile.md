# Personalization (taste-1): a taste profile for every shopper

A taste profile for every shopper, built across five repos: the database and shared rules
(infra), a nightly job that builds each profile (engine), and the reranking on the website and
in the app. Everything was merged on 22 Dec with every switch off, then run on staging.

- **Date:** 2026-12-22 (work from 20 to 24 Dec 2026; approved 13 Dec)
- **Project:** ssqrd
- **Author:** Leo
- **Repos:** `ssqrd-infra`, `ssqrd-engine`, `ssqrd-web`, `ssqrd-app`, `ssqrd-ecosystem`, all from branch `for-sven`
- **Status:** merged, off everywhere; migrations applied and engine run on staging; not on production yet

## At a glance

| | |
|---|---|
| Pull requests | infra #55, engine #37, ecosystem #57, web #109, app #53, all merged 22 Dec, in that order |
| Size | infra +3,380 / -21 in 21 files. engine +1,905 / -16 in 11. web +4,250 / -31 in 24. app +5,334 / -88 in 46. ecosystem +12 / -7 in 1 |
| Tests | App: 1,193 tests including all 78 taste parity cases (web and app give the same order). CI green on every PR |
| Reviews | Sven reviewed all four code PRs on 21 Dec (no blockers, every fix done). Nabihah approved all five in person on 20 Dec. Merged without Sven's re-review, on my call; he's asked to still review the DB and engine |
| Staging | Migrations applied 23 Dec. Engine run 24 Dec: 26 users read, 25 profiles built, 0 failed, 7,312 activity rows, 3.5 s |
| Next step | Test on my phone against staging with one switch on, then push to production |

## The pull requests

| PR | What it did |
|---|---|
| infra #55 | The `user_taste_profile` table, `taste_surface_flags` (one switch per screen), `product_dismissals`, `reset_my_taste`, `engine_taste_activity()` (the engine reads only aggregates), the shared config and spec in `contracts/taste/`, and the parity fixture `taste_rerank.json` |
| engine #37 | The nightly `taste-profile` job: reads activity and saves, writes one profile per shopper |
| ecosystem #57 | The engine's entry in `components.yaml` |
| web #109 | The website reads the profile and reranks, signed-in shoppers only |
| app #53 | `utils/taste.ts` (a line-for-line port of the web's `taste.py`), guests' on-device profile (30 days), learning within the session, "Show me less like this", the Settings switch and reset, on-screen impressions |

## What changed

### The idea

**What changed**

- Each shopper has a profile: style identity, look (FashionCLIP groups), practical fit, what
  they already have, plus learning, confidence and reasons.
- Lists are reranked best match first, screen by screen, each behind its own switch.
- 10% of shoppers are a holdout and keep today's order, so we can measure the difference.

**Why**

To be useful to shoppers and able to compete with other apps. Nabihah approved the layer on
13 Dec.

### Partners

**Decisions**

- The taste layer never boosts partners: "I want the best recommendation matches rather than
  boost partner brands." Partners lead only where `partnerBoostOn(place)` says (the brand
  directory and its rails), plus the partner-only Brand of the day and Trending.

### In the app

**What changed**

- Screens with a switch: Home For You, Clothing, Shoes, Bags, Jewelry and Sale; Explore
  Following, Brands and Styles.
- Each new page is ordered on its own, so cards already on screen never move.
- "Show me less like this": an eye-slash in a card's "•••" menu, with a toast and Undo.
- Impressions fire when at least half a card is on screen, not when it mounts. The fatigue
  signal (don't keep showing what someone scrolls past) depends on it.
- Settings: turn personalisation off, or reset it.

**Key files**

`utils/taste.ts`, `utils/tasteOrder.ts`, `hooks/useTasteOrder.ts`, `services/guestTasteStore.ts`,
`components/account/settings/TasteSettings.tsx`, `constants/tasteConfig.json`

## Decisions made

- Guests learn on the device only and merge into their account at signup. Anonymous
  shoppers get no server profile.
- Search adopts the profile later, as its own step, keeping parity with the website. A brand
  name search is never reranked; the exact match stays first.
- Profiles update nightly to start with.
- Reset clears everything, dismissals included, and the confirm text says so.
- A guest's holdout group can change at sign-in; that's accepted.
- The privacy label ("Product Personalization") and the policy line ship with the store build
  that has the code, before any switch is turned on.
- On the website, personalisation is for signed-in shoppers only until the consent wording
  is settled.
- On-screen impressions have their own switch, off by default; partners are told before it
  goes on.

## Open questions

| # | Question | Context |
|---|---|---|
| 1 | Sven's re-review of the DB and engine | Merged without it; he's on vacation late Dec |
| 2 | Three earlier merged migrations aren't on staging | Left for Sven, noted on infra #52 |
| 3 | Which screen to turn on first | Each switch is separate; all are off now |

## Lessons learned

- Shared rules plus recorded parity cases (78) keep the web and the app ordering the same.
- Shipping with every switch off made it safe to merge five repos in one day.
- The Supabase CLI couldn't run multi-statement files over the pooler, so each migration
  ran in its own transaction from a small script, then was marked applied.

## What's next

- Phone test against staging with one switch on.
- Push the migrations to production and turn the engine on (each step needs my go).
- Deploy the website, then put the code in a store build with the privacy label updated.
- Turn screens on one at a time and watch the holdout.
