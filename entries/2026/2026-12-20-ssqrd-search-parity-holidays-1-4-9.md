# Search parity, partner rules, the Holidays tab and Brand of the day (app 1.4.8 and 1.4.9)

Four days of test feedback turned into two store releases. Search now matches the website,
partner boosting is limited to the brand directory, Explore got a seasonal Holidays tab,
and Home's Brand of the day went through about a dozen redesigns before landing on a
rounded card of four photos.

- **Date:** 2026-12-20 (work from 16 to 20 Dec 2026)
- **Project:** ssqrd
- **Author:** Leo
- **Repo:** `ssqrd-app-next` (Sustainable-Sister/ssqrd-app), `main` at `33cf295`, tag `v1.4.9`
- **Status:** shipped in 1.4.8 (App Store review) and 1.4.9 (built and uploaded, Android AAB ready)

## At a glance

| | |
|---|---|
| Pull requests | #47 to #52 (merged 17 Dec), #54 and #55 (merged 20 Dec, evening) |
| Size | #47 +3,989 / -2,166 in 39 files. #48 +1,798 / -557 in 74. #49 +422 / -149 in 12. #50 +8 / -1. #51 +870 / -98 in 19. #54 +4,021 / -191 in 31 |
| Tests | 1,226 tests, all passing, including the parity suite |
| Checks | `npm run check` (types and visibility gates), `npm run lint`, `npx jest --ci`, the rpc check and the `expo export` bundle all pass; `ci` green on every PR |
| Releases | 1.4.8: iOS build 46 to App Store Connect ("Waiting for Review"), Android versionCode 13. 1.4.9: iOS build 47 to App Store Connect, Android versionCode 14 |
| Device testing | Brand of the day checked on my iPhone dev build at each step. Holidays tab not device-tested yet |
| Next step | Pick which version goes to Apple review (1.4.8 or 1.4.9), upload the 1.4.9 AAB to the Play Console |

## The pull requests

| PR | Branch | What it did |
|---|---|---|
| #47 | `fix/search-web-parity` | Search returns exactly the website's results, with no partner prioritising. Fixed the camera results header at large text sizes. Home's category tabs (Clothing, Shoes, Bags, Jewelry) ranked to the shopper's taste, for signed-in users only |
| #48 | `fix/partners-directory-only` | Partners boosted only in the brand directory, behind one switch (`PARTNER_BOOST_PLACES` in `constants/partners.ts`). Home is personal, with about 1 in 5 new arrivals. Delete account moved to the bottom of Settings |
| #49 | `fix/home-columns-partner-trending` | Home's two-column grids drop dead photos before pairing rows, so a row is never one card. Brand of the day and Trending are partner-only again |
| #50 | `fix/you-tabs-full-labels` | You tab pills show full labels ("Analysis" was cut off with "...") |
| #51 | `fix/styles-clothing-first` | Styles show clothing first. Brand of the day never repeats on back-to-back days. Featured is the directory default for everyone and rotates daily, partners first |
| #52 | `release/1.4.8` | Version bump and changelog, tag `v1.4.8` |
| #54 | `feature/holidays` | Explore › Holidays tab, the Brand of the day photo rule and the Brand of the day redesign |
| #55 | `release/1.4.9` | Version bump and changelog, tag `v1.4.9` |

## What changed

### Search

**What changed**

- The app's search sends the same query to Typesense as the website and shows the same
  results in the same order. All partner prioritising in search is gone.

**Why**

"Search is still bad, get rid of all the prioritizing partner brands on the search and match
the exact same results from website search." My boss had also seen the odd camera results
layout, so I tested that screen at several text sizes.

### Partners: one switch for where they're boosted

**What changed**

- `constants/partners.ts` has `PARTNER_BOOST_PLACES`, now `['brand-directory',
  'directory-rails']`. Every list asks `partnerBoostOn(place)` before putting partners first.
- Brand of the day and Trending are still partner-only (they are partner showcases, not
  boosted lists).

**Decisions**

- Partners lead only in the brand directory. Home, search and the category tabs rank for the
  shopper.

### Home

**What changed**

- Signed-in shoppers get "Picked for you", built from their saves, likes and follows, with
  new arrivals mixed in at about 1 in 5. Guests get "Pieces to discover".
- Rows are always even: dead photos drop out before rows are paired (`useShowable`).
- Category tabs are personalised for signed-in shoppers only.

### Styles and the brand directory

**What changed**

- Styles (Old Money and the rest): the first four pieces are clothing, and no more than 3 in
  any 10 are accessories while the style has clothing to show.
- The directory's default sort is Featured for everyone: partners first, then a fresh mix
  each day.
- Everything still rotates daily, keeps the men's and women's sides apart and allows no more
  than 2 per brand in any 10.

### Explore › Holidays

**What changed**

- A seasonal tab, shown from 15 Nov to 6 Jan by the shopper's own date, last after Community.
- Sections: Party season, Holiday red, Cozy at home, Gifts under $100, Gifts for him and
  Gifts for her, Gift-worthy accessories, Holiday sale, Brands to gift.
- Holiday red checks that the clothing really is red with a "red" direction on the
  FashionCLIP photo vectors (`constants/holidayRed.ts`, made by `scripts/gen-holiday-red.py`).
- Gifts for him shows for Women and Everyone, Gifts for her for Men and Everyone, ranked by
  the day's best, not by taste.
- The hero matches the other Explore tabs (`DriftHero`).

**Why**

"Create a new tab called holidays for holiday shopping for users, I think this would be good
since it is Christmas." Gifts under $50, Gifts under $200 and the gift-guide band were cut
because the price filters overlapped.

**Key files**

`utils/holidays.ts`, `services/holidayService.ts`, `hooks/useHolidayBoard.ts`,
`components/explore/HolidaysTab.tsx`, `app/holidays/[section].tsx`, `constants/holidays.ts`

**Decisions**

- A Holiday appearance mode (a Christmas theme next to Light and Dark, then a white theme with
  snow) was built and then removed: "get rid of theme entirely, I do not like it."

### Brand of the day: the photo rule

**What changed**

- A partner can be Brand of the day only when it has at least 6 pieces for the shopper's side
  with a photo score of 60 or more (0.6 editorial + 0.4 aesthetic, both from FashionCLIP
  directions).
- If the search fails, the app uses the cached list. If nobody qualifies, the card is hidden.
  It never falls back to a non-partner.
- Counts on 20 Dec: Women 23 partners, Everyone 25, Men 3.

**Why**

"Show partner brands but only display ones that have very aesthetic images to be recommended
in rotation, can you make that into a rule and make tests for it so that this never fails."

**Key files**

`utils/botdEligibility.ts`, `services/botdEligibilityService.ts`,
`__tests__/botdEligibility.test.ts`

### Brand of the day: the redesign

**What changed**

From a title and a rail to the final card, in this order:

1. A row of five of the brand's best-looking photos, sized so the whole block shows above the
   tab bar (and above the "Shopping for" pill when signed out).
2. One card with the photo and pieces inside, then shorter, then rejected.
3. From an inspiration screenshot: the brand name large, a row of tall photos only.
4. The ↗ arrow became a "Shop" pill, then a filled black one.
5. A banner of four photos in one row, then edge to edge, taller, with no gaps between photos.
6. Final: "Brand of the day" as its own section title above the card (like "Pieces to
   discover"), a rounded card at the page padding, four photos with no gaps, the brand name
   and its country in the bottom left on a dark fade, and a black "Shop now →" button in the
   bottom right.

**Key files**

`components/home/ForYouFeed.tsx` (`BrandOfTheDay`), `utils/botdFit.ts` (sizes to the first
screen), `__tests__/botdFit.test.ts` (iPhone SE to 17 Pro Max, signed in and out)

## Decisions made

- Search matches the website exactly; partners are boosted only in the brand directory.
- Brand of the day and Trending stay partner-only; Brand of the day needs strong photos.
- Featured is the directory default for everyone.
- No Holiday appearance mode.
- Store builds come from a release tag on `main`, even when the work started on a local
  branch: push, PR, green `ci`, merge, release PR, tag, then build.

## Open questions

| # | Question | Context |
|---|---|---|
| 1 | Send 1.4.8 or 1.4.9 to Apple review? | 1.4.8 was waiting for review when 1.4.9 build 47 was uploaded |
| 2 | Build an in-app "update available" prompt? | Auto-updates depend on each phone's setting; offered, not built |
| 3 | 1 per brand for the camera's popular pieces? | Offered, not decided |
| 4 | Only 3 partners qualify for Men's Brand of the day | Serai Collective, With N. and Zavi; more strong men's photos would widen the rotation |

## Lessons learned

- Design by screenshot works best: the inspiration screenshot settled in one step what several
  free-form designs couldn't.
- When the layout changes, the sizing tests need a rewrite, not a tweak.
- Rounding four photo widths down left a 2 pt white strip on the right edge; the last photo now
  takes the leftover.
- Merging to `main` ships nothing; only a tagged store build reaches shoppers.

## What's next

- Upload the 1.4.9 AAB to the Play Console.
- Choose the version for Apple review and set Version Release / Phased Release.
- Test the Holidays tab on a device before 6 Jan.
