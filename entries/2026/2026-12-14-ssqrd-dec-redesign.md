# December redesign and the second test round

The December redesign and the second test round: what changed in the app, why, what was
decided, and what is still open. Everything here goes into app version 1.4.6.

- **Date:** 2026-12-14
- **Project:** ssqrd
- **Author:** Leo
- **Repo:** `ssqrd-app-next`, branch `main` at `faf96b0`
- **Status:** merged; not in a store build yet (merging to main ships nothing; there is no over-the-air update)
- **Original:** [PDF](originals/2026-12-14-ssqrd-dev-journal.pdf)

## At a glance

| | |
|---|---|
| Pull requests | #36, #37, #38 and #39 (Sustainable-Sister/ssqrd-app), all merged on 14 December 2026 |
| Size | #36: +25,613 / -9,352 lines in 279 files. #37: +26,580 / -3,769 lines in 242 files. #38 and #39: small (one file each, plus the changelog) |
| Tests | 67 suites, 957 tests, all passing, including the parity suite (was 35 suites, 587 tests at #36) |
| Checks | `npm run check` (types and visibility gates), `npm run lint`, `npx jest --ci` and the `expo export` bundle all pass locally |
| Device testing | Tested on device throughout. Not yet device-tested: the newest pieces (Near me sides, Pieces to discover, rotation, Men's covers) |
| Backend steps | None needed. Everything fails soft where a server piece is missing (the partner list function, the guest cart table) |
| Next build | 1.4.6, from a release tag, then TestFlight |

## The pull requests

| PR | Branch | Title | What it did |
|---|---|---|---|
| #36 | `feat/dec-redesign` | December redesign after test-user feedback | The redesign as tested on device (`594f5ea`), merged onto main's Phase 17 structure. Features testers found too much were moved to `for-later`. |
| #37 | `fix/mens-filter` | Shop sides everywhere, partners-first rotation, and the 14 Dec test round | The shopper's side drives Atlas, Near me, Trending, storefronts, style pages and both For You feeds. Partners first everywhere, daily rotation, the 2-in-10 variety rule, tutorial removed. Also the two Search commits (8 brands, brands above recents). |
| #38 | `fix/you-empty-stat-cards` | You page: hide stat cards at 0 | Hid each of Saved, Following and Collections at 0. |
| #39 | `fix/you-stat-cards-all-three` | You page: stat cards only when all three are at least 1 | Changed #38 to all-or-none: the three show only when each is at least 1. |

## The big picture

Three threads ran through this round.

- **Calmer.** Testers found the first December redesign too much. Home became Brand of the
  day plus one plain grid; Explore became four tabs; the gift finder, reels, Occasions,
  Values, Colors and the busier sections were moved to the `for-later` branch, not deleted.
- **The shopper's side drives everything.** With "Shopping for: Men", the app still showed
  women's pieces, women on brand covers, and an empty Trending. Now Men, Women and Everyone
  each get their own lists, covers, filters and order, backed by a men's check that reads
  names and photos.
- **Partners first, but fresh and varied.** Partners lead almost every list, but lists turn
  over at the shopper's midnight, no brand takes more than 2 of any 10 pieces, and the feed
  after the partner pieces is drawn from about 150 brands a day instead of 2.

## What changed, area by area

Each area lists what changed, the feedback that triggered it, the key files and any
decisions. Quotes are the owner's or testers' words as recorded in `docs/patterns.md`.

### Home

**What changed**

- **For You** is now two things: a Brand of the day card (half as tall, full photo, an
  "Explore brand" button) and a plain two-column grid with Load more. The header slides away
  on scroll; the search bar takes typing in place.
- **Brand of the day** goes through the partner brands for the shopper's side, one per day,
  the same brand for everyone, never twice running, skipping empty brands and (for Men)
  brands without a cover checked clean of women. No partner fits: the newest brand. 46 of 56
  live partners had a photo on 14 Dec.
- **Clothing, Shoes, Bags, Jewelry tabs** open on a row of text pills (Sneakers, Loafers,
  Totes, Rings...) over one grid. Pills are multi-select ("Tops + Jeans", "3 categories"),
  with "Scroll for more →" above them and a sticky title row with the Price filter.
- **Each tab shows only its kind:** a name check plus a photo check drops earrings from
  Shoes, bags from Dresses.
- **Load more never moves a card:** each page is ranked on its own and appended.
- **Sale** pills run clothing first, then footwear, then bags, jewellery and hats. The Sale
  cover wall and carousels were cut.

**Why:** Tester rounds: "no images like that" (photo tiles became pills), "make it smaller"
(Trending). Owner: "earrings in Shoes"; "with the Men filter on Home I still see women's
products"; Load more pushed cards down.

**Key files:** `components/home/CategoryShop.tsx`, `components/home/StickyTitle.tsx`,
`components/shared/TypePills.tsx`, `components/shared/ScrollMoreRow.tsx`,
`services/homeCategoryService.ts`, `utils/categoryCheck.ts`, `constants/kindOutliers.ts`,
`utils/pageAppend.ts`, `services/shopService.ts` (`fetchBrandOfTheDay`).

**Decisions:** Never rank the pages already loaded as one list (it pulled page 2's partner
pieces above page 1). Search is not touched by the kind check (website parity).

### Trending

**What changed**

- A compact leaderboard: numbered top searches, trending brands and "Most loved from our
  partners".
- **Brands and pieces are partners only**, ranked by real interest (pieces: saves plus cart
  adds; brands: follows plus their pieces' interest), per side. Men: menswear only after the
  men's check. Everyone: both, 1 men's in 5.
- Daily order: a small daily factor and yesterday's top 5 nudged down, so close items swap
  and clear leaders keep their place.
- Brands that sell both now show for Men and Women (Once in a Blue). Mostly-untagged
  partners count as unisex unless their flags say one side.
- Top searches are unchanged (from the website). A Google Trends version was built and
  parked (see `for-later`).

**Why:** Owner: "Trending is broken for Men... it's our app, so we can do what we want". The
website's weekly lists were all women's pieces, so Men saw none. Owner: "Once in a Blue is
both genders, but it doesn't appear in Men's and Women's Trending".

**Key files:** `services/trendingPartnersService.ts`, `utils/trendingRank.ts`,
`components/home/TrendingWeekSection.tsx`.

**Decisions:** Men's signal is thin (64 partner menswear pieces with 2+ saves or carts), so
Men's list rotates less and leans on Motherland Pk and ECO SHADES. Measured: Men 0 of 30
failing the men's check.

### For You and "Pieces to discover"

**What changed**

- Shoppers the app cannot personalise yet (guests; signed in with no saves, follows or
  sign-up picks) see **partners' best pieces first**: most saved and added to cart for their
  side, chic photos first, 10 a brand, no brand more than 2 in any 10, reordered daily. Lists
  of 124 pieces for Men (18 brands), 236 for Women (45), 269 for Everyone (47).
- After the partner pieces, the feed continues into the **explore pool drawn across
  brands**: up to 150 brands a day, partners first, 5 pieces each, 2 in 10. Men's first page
  went from 2 brands (18 East and 3sixteen) to about 26.
- The mode (discover or personal) is decided before either list loads and held for the
  visit, so a first save mid-visit does not swap the list.
- "Picked for you" for personalised shoppers is unchanged, except partner pieces lead each
  page and the day turns at local midnight.

**Why:** Owner: "when users first load app and see pieces to discover by default I want it to
show the best products of partner brands... still following gender factor". Then the
variety rule after the partner pieces.

**Key files:** `components/home/ForYouFeed.tsx`, `hooks/useDiscoverFeed.ts`,
`services/partnersBestService.ts`, `utils/partnersBest.ts`, `services/exploreService.ts`
(`fetchSpreadPool`), `utils/spreadPool.ts`.

**Decisions:** App-only divergence from the website's `get_random_products_paginated`
(website to-do item 26).

### Explore

**What changed**

- One row of tabs: Following, Brands, Styles, Community. Brands is the full directory with a
  $ to $$$$ price filter. Guests have no Following tab.
- Styles: a photo tag per style with a one-line description; covers picked from the whole
  catalogue per side, a new one each day. Shopping for Men hides 18 styles that barely carry
  menswear (Guochao joined them).
- Community: editors' edits grouped by theme with bylines. For Men, SSQRD-built menswear
  edits replace the editors' collections (8 themes, 26 edits, daily).
- Following: the brand row shows from the first follow; suggestions are today's 6 of the 24
  newest brands, partners first.

**Why:** Testers: Explore was too much. Owner on Styles for Men: "these covers do not match
the title... chic, stylish, fashionable, on-trend, voguish, not just a plain boring grey
shirt... we have a big catalog so let's utilize it".

**Key files:** `components/explore/CommunityEditsTab.tsx`, `utils/mensEdits.ts`,
`services/mensEditsService.ts`, `app/mens-edit/[key].tsx`, `utils/styleCovers.ts`,
`constants/styleCovers.ts`, `scripts/gen-style-covers.py`,
`components/explore/FollowSuggestions.tsx`.

**Decisions:** Weakest style covers: Punk for Men, Guochao for Women, small niche styles.

### Search

**What changed**

- "Brands you may like" now sits right under Trending searches; recent searches come after
  it.
- "Brands you may like" always shows 8: topped up from the newest brands with the app-wide
  rules (no empty brands, partners for the side first, other side last, daily order, side
  covers).
- Search results themselves are unchanged: the Search tab is a line-by-line copy of the
  website's search.

**Why:** Owner requests.

**Key files:** `app/(tabs)/search.tsx`, `components/search/PreSearchBrands.tsx`.

**Decisions:** The men's check, kind check and colour photo check stay out of Search until
the website ships the same change.

### Atlas

**What changed**

- **Both sides, yours first:** partners selling your side, your side, both, then the other
  side under "Also from &lt;country&gt;: womenswear" (or menswear). Nothing hidden. Countries
  with no brands on your side (Turkey for Men) load normally.
- **City pages:** a city opens as its own page. **Square "By city" cards** with the name
  centred.
- A "Brand directory" card under the country name ("All 9 brands from Kuwait").
- **The endless spinner is fixed:** pages that added no new section stopped Load more.
  Replayed for 60 countries and 3 sides: 51 of 180 stalled before, 0 after.
- **Faster:** the requests go out together. UK Men 1.24 s to 0.81 s; India Men 0.97 s to
  0.49 s. The Atlas opens from the last visit's copy.
- Empty brands are hidden (Tarsah).

**Why:** Owner: "feature both genders even with preference... preferred choice with SSQRD
partners, then preferred choice, and then the other genders"; "some countries like Turkey
really have no male brands... just load normally"; Tarsah's "0 products" storefront: "do not
display brand to users at all".

**Key files:** `app/atlas/[country].tsx`, `app/atlas/city/`,
`app/atlas/brands/[country].tsx`, `utils/atlasTiers.ts`, `utils/coverPick.ts`
(`atlasSideTiers`), `hooks/useAtlasSides.ts`, `services/countryShopService.ts`,
`services/emptyBrandsService.ts`.

**Decisions:** City aliases ("New York", "New York City", "Brooklyn") are not merged; that is
a data and website change.

### Near me (Shop in person)

**What changed**

- Follows the side: tier first, then partners, then nearest; "Also near you: womenswear"
  before the tail. Covers follow the side.
- Always 5 miles (the 1 / 5 / 15 buttons are gone). The brand panel grows into a full-screen
  sheet as you scroll; the map slides away and comes back at the top.
- 20 best sellers per brand (was 10), your side's pieces first.

**Why:** Owner: "for the find stores near me... do all the gender logic to the brands we have
done throughout app into this as well".

**Key files:** `components/atlas/NearMeScreen.tsx`, `utils/nearMeSide.ts`,
`components/atlas/BrandStoreMap.tsx`.

**Decisions:** Squaïr (all untagged) counts for both sides through the untagged-partner rule.

### Style pages

**What changed**

- The Shop has one Price filter button with Category and Price, several of each. A kind
  shows for a side only with 12+ pieces in that style, so Men never see Dresses.
- Category pills are back under the title, like Home. Partners lead with the 2-in-10 rule
  (Boho and Roz no longer open with rows of one brand).
- Best sellers mix changes daily. Load more only appends.

**Why:** Owner: "for each style it is worth adding the categories...", then "too
overstimulating... a filter button... like in home page", "allow to click multiple filter
categories and price ranges", "make the title... and filters button sticky".

**Key files:** `app/style/[archetype].tsx`, `utils/styleKinds.ts`,
`services/styleShopService.ts`, `utils/styleAudience.ts`,
`components/home/CategoryFilters.tsx`.

**Decisions:** Known leak: Gorpcore Men Shoes lists a few tops and parts filed as shoes
(website classifier item).

### Storefronts (brand pages)

**What changed**

- A roomier top: a strip in the brand's colours, its name in the big serif, a one-line
  story, three large photos, Follow, Visit store, Save.
- In the default "Newest" order, your side's pieces come first. Everyone: women's with 1
  men's in 5.
- Price ranges (Under $100 to $500+, several at once) replace the price sort; category tabs
  toggle several.
- Lead pieces and similar brands change daily.

**Why:** Owner: "on their storefront, items with gender preference first... if it is everyone
then women with sprinkles of men".

**Key files:** `app/brand/[name].tsx`, `utils/storefrontSide.ts`,
`services/brandCatalogService.ts`, `utils/storefrontPrice.ts`.

**Decisions:** "Newest" is the order SSQRD added pieces (product id), not the shop's publish
date. Still an open question.

### Camera

**What changed**

- Opens like a lens over a drifting wall of real pieces; for Men, no women on the wall.
- Controls: Library, Take a photo, Paste link along the bottom; Recent as a small pill at the
  top right.
- **Paste link page:** "Found it somewhere big? Find it somewhere small.", counts of brands
  and countries, a big link box, a real small-brand piece as the example.
- **Recently found page:** every past scan as a photo print, Clear asks first.
- The library opens instantly with the app's own crop step.

**Why:** Owner requests: Paste link and Recent as their own pages, a clean lens screen, and a
paste page that sells shopping small.

**Key files:** `app/camera-paste.tsx`, `app/camera-recent.tsx`,
`components/visual/LensHero.tsx`.

**Decisions:** "Stores near you" on camera results still uses 25 miles while Near me is fixed
at 5 (open question).

### You page

**What changed**

- The Saved, Following and Collections cards show only when all three are at least 1;
  otherwise none shows (#38 hid each at 0; #39 made it all-or-none).
- Earlier in the round: a settings gear, a centred avatar with top styles, rounded pills.

**Why:** Owner: no empty cards on a profile.

**Key files:** `components/account/YouHero.tsx`.

### Filters and prices

**What changed**

- Price buckets start at **Under $100** ($100 to $200, $200 to $500, $500+), in the
  shopper's currency. A typed "under $50" still works.
- One "Price filter" button everywhere; the sheet is titled "Price filter" with Price first.
- Pick several categories and price ranges at once, across Explore, the directory,
  storefronts, Home and style pages.
- A filter change jumps back to the top (the storefront jumps to its grid). Long
  multi-category titles read "2 categories".
- Guests see "Prices are approximate. Create a free account to see them in your currency."
  under Price.

**Why:** Owner: "allow to click multiple filter categories and price ranges throughout app";
drop Under $50 and $50 to $100.

**Key files:** `services/homeCategoryService.ts` (`PRICE_BUCKETS`),
`components/home/CategoryFilters.tsx`, `hooks/useScrollTopOnFilterChange.ts`,
`utils/filterChange.ts`, `components/shared/GuestPriceNote.tsx`,
`utils/storefrontPrice.ts`.

**Decisions:** Explore's $200 to $500 chip still has no upper limit (open question).

### Covers and the men's check

**What changed**

- **Cover picker:** skips packshots, logos and thumbnails. On 99 sampled brands, weak covers
  went from about 37% to about 12%.
- **No body close-ups as covers** (SKINS showed a backside in compression tights): 34
  brands' covers changed.
- **Covers follow the side.** Everyone: a brand that sells both shows a women's photo.
- **No woman on a Men's cover, printed ones included.** Every Men's cover photo was checked
  by eye (32 with a woman, 14 unsure treated as a woman); 26 first covers changed, 17 brands
  now have no clean photo and show their name.
- **The men's check** on every men's list: women-only words in the name, photos reading as
  womenswear (about 360), a woman wearing it (5,874 pieces; on held-out photos it tells a
  woman wearing a piece from everything else with an AUC of 0.98, where 1.0 is perfect), and
  brands under 15% men's.
- **Product photos ranked by looks:** chic partner photos lead; weak ones drop below other
  brands. Home Bags weak photos in the first 12 went from 4 to 0.

**Why:** Owner screenshots shopping for Men: women models on the Brands banner, a woman in a
hijab on a card, Anya Hindmarch's red frame with a woman in its photo. "Not just a butt
cover." Testers: partner products looked ugly.

**Key files:** `utils/coverPick.ts`, `utils/genderCheck.ts`,
`services/womanModelService.ts`, `constants/brandAudience.ts`,
`constants/womanModelPhotos.ts`, `constants/genderOutliers.ts`,
`constants/coverQuality.ts`, `utils/photoRank.ts`, scripts `gen-brand-audience.py`,
`gen-woman-model-photos.py`, `gen-cover-quality.py`, `cover_crop.py`, labels in
`scripts/cover-woman-labels.json`.

**Decisions:** Generated tables are never edited by hand; re-run the generators monthly. A
plain piece on a woman ("The Casual Friday") can slip past the photo-direction check; the
brand-share rule catches By Dusk.

### Rotation and variety

**What changed**

- **One clock:** every app-side day seed is the shopper's local date; tab screens flip at
  midnight, paged screens keep their visit's day so nothing reorders mid-scroll.
- **Rotating:** For You, Following, style Shop and catalog, Atlas pieces and partner heads,
  storefront lead pieces and sister brands, Search's brand rows, the camera wall, the
  directory's partner head, map pins, partners' sales, follow suggestions, Brand of the day,
  every cover.
- **Variety:** no brand more than 2 in any 10 on partners-first lists, across page
  boundaries.
- **Everyone:** about 1 men's piece in 5 (the catalogue is about 17% menswear).

**Why:** Owner: "all products and brands always rotating... something fresh every day, while
still prioritising partners", then "make sure all products from all carousels and brands
rotate".

**Key files:** `utils/dailyRotate.ts` (`rotateDayOrder`, `rotateGroups`, `rotateLead`,
`dayCycle`), `utils/dailyMix.ts`, `hooks/useDayKey.ts`, `hooks/usePartnerBrands.ts`
(`useDailyPartnersFirst`), `utils/photoRank.ts` (`spreadBrands`), `utils/everyoneMens.ts`.

**Decisions:** Not rotated on purpose: Search and camera results, the storefront grid,
possession lists, curated collections, notifications, A to Z lists. Kept on UTC for website
parity: the For You brand rails and From our Editors.

### Tutorial removal

**What changed**

- No first-launch slideshow and no "Replay tutorial" button. The "Shopping for" card appears
  shortly after the splash instead of after the tour.
- Parked whole on `for-later` (`docs/PARKED_TUTORIAL.md`,
  `docs/parked/tutorial-removal.patch`) so it can come back.

**Why:** Owner request.

**Key files:** `app/_layout.tsx` (LaunchGate), `context/TutorialContext.tsx` and
`components/tutorial/` (removed here, kept on `for-later`).

## Parked on the for-later branch

`for-later` starts at `90187fe` (the full December redesign before the tester cuts) and adds
two parking commits. Nothing on it is shipped, pushed to production or written to any
database.

| What | Details |
|---|---|
| Cut December features (`90187fe`) | Gift finder, SSQRD Picks, Browse by style, Shop by country, Just landed, the brand reels and style atlas, Explore's Occasions, Values and Colors tabs, shoppers' collections on Community, sale tags, the Sale cover wall, and the busier Home and Atlas sections. |
| Interactive tutorial (`96d945c`) | The full-screen slideshow, its trigger and its screenshots, as a patch plus notes. |
| Top searches from Google Trends (`1b4a1aa`) | Trending's searches board showing what people search Google for in fashion this week, per country (US, GB, CA, AU). A daily website job read Google Trends through pytrends, filtered out retailers, brands SSQRD does not carry, celebrities and news, and kept a term only if SSQRD search found 20+ in-stock pieces. Patches for the app, the website and ssqrd-infra are in `parked/google-trending-searches/`; the web and infra work is also on local branches `feat/trending-searches` in the worktrees. |

> **Before reviving Google Trends:** Google refused requests after about 40 calls and kept
> refusing for 45+ minutes. The website runs on Heroku (AWS addresses), so a daily job may be
> refused often. pytrends is unofficial and unmaintained; the Google Trends API alpha or
> DataForSEO (already used by the website) would be sturdier. Deploy order: infra migration
> (staging, then production), website deploy with `JOB_SECRET`, one test run, then turn on
> the schedule.

## Decisions made this round

- Partners first almost everywhere, but possession lists (favourites, follows, cart,
  collections, recently viewed) are never reordered.
- Search stays a line-by-line copy of the website; Search-side changes ship together with the
  website.
- Brand flags are not trusted for covers or order; per-brand counts from the catalogue are.
- Men's covers: no woman anywhere in the photo, checked by eye, rather than a stricter model
  that would have cost 65 to 200 fine photos.
- Everyone is women's with about 1 men's piece in 5, not 50/50.
- Days turn at the shopper's local midnight; a list being scrolled never reorders.
- Brands with nothing to buy are hidden from discovery, but their page still opens from a
  link.
- Signed-out shoppers start on Women, and their pick is saved.
- Near me is always 5 miles.
- Tutorial and Google Trends searches are parked, not deleted.

## Open questions

Still unanswered as of 14 Dec 2026.

| # | Question | Context |
|---|---|---|
| 1 | For You partner strength | Partner pieces now lead every page of For You and Following. How strongly should partners lead in a personalised feed? |
| 2 | Beauty and jewellery partners on Men's Trending | Theia Ocea and Zayat Beauty (lip gloss, makeup) and Babaloo Jewelry (earrings) now show on Men's Trending: their packshots pass the men's check, and beauty and jewellery count as men's categories elsewhere. Keep? |
| 3 | Boundless Threads on Women | Moved from Everyone only to Men, Women and Everyone through the untagged-partner rule. Is Women right? |
| 4 | "Newest" means product id | Storefront "Newest" is the order SSQRD added pieces, not the shop's `store_published_at`, which often runs the other way (Zavi, Serai). |
| 5 | Odd country hero photos | Bangladesh, Hungary and Latvia. |
| 6 | City alias merges | "New York", "New York City" and "Brooklyn" are three cities. Merging is a data and website change. |
| 7 | SKINS Men cover | Now a man in a long-sleeve top, then a man in shorts. Good enough? |
| 8 | Boho for Men is thin | Boho is hidden from Men in Styles, but a link opens it: its Men's Shop has 9 brands (Bottoms 10 pieces, T-shirts 14). |
| 9 | Explore $200 to $500 has no $500 cap | The chip still has no upper limit, as before. Add one? |
| 10 | Prefill sign-up gender from the guest pick | A guest's saved Women / Men / Everyone could fill the sign-up gender. |
| 11 | "Price filter" naming | Some sheets also hold other filters (category, In Stock) below Price. Keep the name? |
| 12 | Camera "stores near you" radius | Still 25 miles; Near me is now fixed at 5. |
| 13 | Tibi Official tagged men's | Treat as a data fix? |
| 14 | The UAE dirham format | How dirham prices should be written. |

## Lessons learned

- **FashionCLIP could not see printed women.** The "a woman is wearing it" model missed women
  in picture frames, posters, prints on products, women beside men, and women in hijabs or
  blazers: by eye, 16 of 680 men's cover photos showed a woman and the model caught none.
  Stricter cuts and other models cost 65 to 200 fine photos. Labelling every Men's cover by
  eye was faster and exact.
- **Google Trends rate-limited the IP** after about 40 calls, for 45+ minutes. An unofficial
  scraper is not a base for a daily job.
- **The product table is stored brand by brand,** so "the first 800 rows" was 2 brands for
  Men. No reordering can fix a narrow pool; the pool itself has to be drawn across brands.
- **Most of the gender problems are data problems.** 87,772 untagged in-stock pieces, women's
  pieces tagged men's or unisex, and brand flags that disagree with the catalogue. The app's
  workarounds are generated tables that should shrink once the website's tagger is fixed.
- **Never rank loaded pages as one list.** It moved cards already on screen. Rank each page,
  then append.
- **A list that adds nothing stops paging.** The Atlas spinner: a page with no new section
  meant `onEndReached` never fired again.
- **One Typesense multi-search runs its searches one after another** (about 65 to 90 ms
  each). Split big batches into parallel requests.
- **Check by eye.** Contact sheets before and after caught what the numbers missed (the Anya
  Hindmarch frame, SKINS).

## What's next

- **Device-test the newest pieces** in a dev build: Near me sides, Pieces to discover,
  rotation at midnight, Men's covers. Use `docs/testflight-smoke-checklist.md`.
- **1.4.6 TestFlight build** from a release tag (`v1.4.6`), then App Store review. Leo runs
  builds and submissions.
- **Answer the open questions** above.
- **Website items:** send the Website To-Do to Nabihah; items 19 to 26 are this round's. The
  app-links change (item 4) waits until the new build is live.
- **Data jobs:** the 88,000 untagged pieces, gender tags, brand flags and categories in the
  ETHOS pipeline, then a Typesense resync; then re-run the app's generators.
- **ssqrd-infra:** install `get_live_partner_brands()` (the app falls back to `is_partner`
  until then) and the guest cart migration.
- **Monthly:** re-run the generators (covers, brand sides, woman-model photos, gender and
  kind outliers, style covers).
