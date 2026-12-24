# The SSQRD app: everything built so far (March to December 2026)

The whole app story in one place, from the first Expo setup on 13 Mar 2026 to 1.4.9 on
20 Dec. I built the app end to end: screens, search, personalisation, camera, notifications,
releases, CI and the move to the new repo. The per-session entries go deeper:
[14 Dec](2026-12-14-ssqrd-dec-redesign.md), [20 Dec](2026-12-20-ssqrd-search-parity-holidays-1-4-9.md),
[22 Dec](2026-12-22-ssqrd-taste-profile.md).

- **Date:** 2026-12-23 (covers 13 Mar to 23 Dec 2026)
- **Project:** ssqrd
- **Author:** Leo
- **Repo:** `ssqrd-app` (was `ssqrd-app-next`; before 1.4.5, the frozen `SSQRD-app`)
- **Status:** live on the App Store and Google Play; 1.4.9 built and uploaded

## At a glance

| | |
|---|---|
| Timeline | First commit 13 Mar 2026. First merged PR 11 Jun. 1.0.1 on 18 Jun. 1.4.9 on 20 Dec |
| Commits | 207 in this repo: 2 in March, about 5 a month through the summer, 16 in October, 50 in November, 107 in December |
| Releases | Store versions from 1.0.1 to 1.4.9. Tags `v1.4.5` to `v1.4.9` (earlier versions weren't tagged) |
| Code | About 107,500 lines of TypeScript in the app's own folders, 39 screen files |
| Tests | 91 test files, 1,339 tests, including the parity suite that checks the app against the website |
| Stack | Expo SDK 54, React Native 0.81, Expo Router v6, TanStack Query, Supabase, Typesense, EAS Build and Submit |
| Platforms | iOS (`com.ssqrd.app`), Android, iPad layout |

## What the app is

A discovery app for global, often ethically focused fashion brands. Shoppers browse a
country-grouped atlas of brands, get a personalised feed, search in plain language, scan a
photo for similar pieces, save favourites and build collections. It shares its database,
search index and brand taxonomy (41 archetypes in 7 clusters) with the website.

## Timeline

| When | Version | What happened |
|---|---|---|
| 13 to 15 Mar | | Expo set up; first port of the website to React Native (login didn't work on mobile yet) |
| Apr to May | | Building out the screens, about one commit a week |
| 11 Jun | | First merged PR (#1) |
| 18 to 23 Jun | 1.0.1, 1.0.3 | First store versions |
| Jul to Aug | | Updates through the summer; on 1 Aug a version that fixed lag (image loading through Cloudinary) |
| 5 Sep | 1.2.6 | The web-parity mega-sweep, Explore V3, and the camera prototype pinned on the `camera` branch |
| 6 to 8 Sep | 1.2.7 | Push notifications Phase 1 (tokens, preferences, deep links), the in-app notification centre, and the platform's visibility gates enforced in the app |
| 1 to 4 Oct | 1.2.8, 1.2.9 | Notifications rebuilt in Postgres; newest-first storefronts; new splash and launch screen; Android adaptive icon |
| 25 Oct | 1.3.0 | Explore rebuilt: Discover brand reels and Following masonry; "Brands like X" rails rotate daily |
| 30 Oct | 1.3.1 | Search matches the website (41 of 41 live queries); SSQRD Picks tab |
| 3 Nov | 1.4.0 | Neumorphic, immersive redesign; sale prices; Sale tab; magazine issues |
| 9 Nov | 1.4.1 | Auth hardening, sale tag, Trending redesign, Atlas parity, performance; partner opt-out for cheaper alternatives |
| 13 to 17 Nov | 1.4.2 | Camera search for real: the service only embeds, the app matches with the Similar styles engine; filters, 250 matches, rate limits. Atlas "Shop in person" (stores near you). App-icon badge follows unread |
| 22 Nov | 1.4.3 | Black Friday brand sales; Home and Explore redesign; analytics parity |
| 25 Nov | 1.4.4 | Explore Sale tab, daily mix, new layouts, Collections. Last build from the old repo |
| 26 to 29 Nov | | Engineering foundations: `npm run check`, ESLint, Jest, CI with gitleaks and Dependabot, the parity suite against `ssqrd-infra` fixtures, the repo flattened, README, CODEOWNERS, PR template, CHANGELOG |
| 1 Dec | 1.4.5 | First App Store build from the new repo; Expo project moved to the `ssqrd` organisation |
| 2 Dec | | Big cleanup: CLAUDE.md split into `docs/`, ESLint at error level, the five largest files split (for example `app/brands.tsx` from 2,134 to 1,247 lines) |
| 7 to 8 Dec | | CI minutes cut; Semgrep guard rules |
| 10 to 14 Dec | 1.4.6 | The December redesign and the test round: calmer Home, the shopper's side (Men, Women, Everyone) everywhere, partners first with daily rotation, the tutorial removed |
| 15 to 16 Dec | 1.4.7 | Filter audit and tester fixes: sorts apply, sheets fit, prices in dollars, camera header, Trending ranks |
| 16 to 17 Dec | 1.4.8 | Search matches the website again with no partner boost; partners boosted only in the brand directory; Home personal; styles clothing first. First build sent to App Store review from this repo |
| 18 to 20 Dec | 1.4.9 | Explore › Holidays tab; Brand of the day photo rule and redesign |
| 20 to 24 Dec | | Personalisation (taste-1) across five repos, merged off, run on staging |

## What's in the app

### Home

- For You: Brand of the day (a partner with strong photos, a new one each day) over "Picked
  for you" (signed in, from saves, likes and follows, with about 1 in 5 new arrivals) or
  "Pieces to discover" (guests).
- Tabs: Trending (partner-only), Sale, Clothing, Shoes, Bags, Jewelry, ranked to taste when
  signed in.
- The cart, the notification bell and the search bar in the header.

### Explore

- Following, Brands (Featured by default, partners first, rotating daily), Styles (clothing
  first), Community and, in season, Holidays.

### Atlas

- Brands grouped by country across 7 regions, city pages, and "Shop in person" (stores
  within 5 miles).

### Search

- Natural-language search in 15 languages ("black-owned modest tops under $200", "vestido
  rojo") parsed into Typesense filters. A port of the website's parser that returns the same
  results.

### Camera

- Scan or pick a photo and get similar pieces (FashionCLIP vectors), with filters, stores
  near you, Paste a link and Recent scans.

### You

- Saved, Following, Collections (shareable `ssqrd.co/c/` links), Style DNA (archetypes,
  silhouette, era, geography) and Settings (appearance, country and currency, notifications,
  delete account).

### Under everything

- Prices in the shopper's own currency from live exchange rates.
- The V3 recommendation engine (9 signals, led by FashionCLIP visual similarity).
- Sign in with email, Google or Apple; sessions in SecureStore.
- Push and in-app notifications (back in stock, on sale, new arrivals, new brands).
- Visibility gates on every shopper-facing query (`db/carried.ts`).
- Rules on every list: no brand more than 2 in any 10, a daily rotation at local midnight, and
  the men's and women's sides kept apart (including no women on Men's covers).

## How it ships

- Branch, PR, green `ci`, merge. Merging ships nothing: there is no over-the-air update.
- A release is a version bump and a changelog section, a tag `v<version>`, then EAS
  production builds: iOS with auto-submit to App Store Connect, Android as an AAB for the
  Play Console.
- Database changes go in `ssqrd-infra` first; the rpc check enforces it.

## Decisions that shaped it

- Keep parity with the website: the search parser, vibes, visibility gates, recommendations
  and Style DNA are TypeScript ports checked against shared fixtures.
- Search matches the website exactly; partners lead only in the brand directory (17 Dec).
- Personalisation is best match first and never boosts partners (20 Dec).
- Calmer beats more: features testers found too much went to the `for-later` branch, not the
  bin.
- Every app build comes from the new repo from 1.4.5 on.

## Lessons learned

- Test feedback rounds drove most of the good changes; quoting testers in the changelog kept
  the reasons.
- The engineering foundations of late November (CI, lint, tests, parity) made the fast
  December pace safe.
- Splitting files over 1,000 lines and the docs over 200 KB made every later change easier.

## What's next

- Apple review for 1.4.8 or 1.4.9, and the 1.4.9 AAB on the Play Console.
- Personalisation: phone test on staging, production, then screens on one at a time.
