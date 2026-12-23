---
title: Action sports knowledge audit
sidebar_label: Knowledge audit and backlog
---

# Action sports knowledge audit

**December 15, 2026.** A rider should be able to find a trick, see who does it, find somewhere to practice, save it, and get a sensible next step after landing it. This page tracks the work from the public catalog audit. Check off work after production verification.

## El Toro release: December 22, 2026

The [public 20-stair API](https://api.thetrickbook.com/api/performances/spot/69a75fdb39cad265ad8082a1?include=landings) returns four performances: Nick Merlino's switch ollie, Justin Gautreau's tailwhip and Clive Dixon's two noseblunt sessions. One transaction added three edits, three rider credits, four performance records and BMX with a DIG citation on the 20-stair. Replay proposed zero changes.

All 16 rider, trick, edit and spot lookups matched staging. Mobile Chrome showed the expected timestamp and source links on ten production pages. Stevie Churchill's 360 still needs an authorized cut. Seven markers remain for review. The public performance API and Kaori's vector index are separate: timestamp retrieval still needs its own indexing and withdrawal checks.

### El Toro staging check: December 18, 2026

Staging now includes Nick Merlino's switch ollie and Justin Gautreau's BMX tailwhip. Each has a short edit, rider credit and timestamped record. The candidate API returned both performances through their rider, spot, trick and edit lookups. Replaying the batch proposed zero changes. The mobile check used staging videos and captured candidate API responses.

The deployed staging API passed all eight checks. Mobile Chrome showed the correct timestamp links on the two rider pages, two trick pages, two edits and shared spot page. Both edits use video metadata and link to their publishers.

Thrasher's *El Toro Relapse* shows Clive Dixon's two sessions. After the rehearsal, staging received nollie entry support and both dated records. See the [evidence table](/docs/features/ai-companions/knowledge-sources#compare-an-interview-with-the-footage) for timestamps and date cards.

## Source coverage: December 17, 2026

Only eight indexed documents mentioned El Toro at the initial check. The [spot history pilot](/docs/features/ai-companions/knowledge-sources) checks two Dern Brothers uploads against two public obstacles. After nine initial chapter leads, a BMX marker brought the total to ten.

The public directory reached **650 riders**. [Nick Merlino](https://thetrickbook.com/riders/nick-merlino-skateboarding) links to *True Blue* and *Souvenir*. [Stevie Churchill](https://thetrickbook.com/riders/stevie-churchill-bmx) links to *DOMINO* and *Midnight Creatures*. [Justin Gautreau](https://thetrickbook.com/riders/justin-gautreau-bmx) also appears under the alias Lil Juice. His Cult Crew video is a source, not a catalog credit.

The staging and production checks confirmed all three pages and four two-way credits. Kaori indexed the three profiles. Replaying the batch found zero additional riders. The [evidence report](/docs/features/ai-companions/knowledge-sources#compare-an-interview-with-the-footage) matched rider and base trick IDs for all five notes. All five remain on hold for footage and catalog review.

## Production update: December 16, 2026

The rider directory grew from 558 to **641 profiles**, including 30 BMX and 28 scooter riders. The first 33 additions included 25 surfers, five BMX riders and three scooter riders. [Garrett Reynolds](https://thetrickbook.com/riders/garrett-reynolds-bmx), for example, rode and filmed on *District of Cinema*. The next 50 riders each have two verified credits across a set of 16 films. All 83 additions are indexed in Kaori. Replaying the imports found no additional inserts.

Two batches of seven and ten “Try next” links brought beginner coverage from 53 to **70 of 72 tricks (97.2%)**. For example, BMX riders can now follow Manual → Bunny Hop → 180 → 360. All ten new paths opened the intended trick in mobile-sized Chrome on staging and production. The graph check found no violations.

The two remaining beginner gaps are Scooter Barspin and Bertslide. Look for a sourced progression within the same sport before linking either one. Across all levels, 198 of 389 tricks have no next step.

All **72 beginner tricks** now have an active tutorial. Six newly featured lessons cover Pop Up, Bottom Turn, BMX Bunny Hop, Manual, 180 and the longboard Coleman Slide. Chrome played all six on staging and production and confirmed their runtimes. The other 66 already had active catalog entries and were not retested in this batch. [Bottom Turn](https://thetrickbook.com/trickipedia/surfing/bottom-turn) now features Tom Whitaker's Surfline lesson in place of an unavailable video. [BMX Manual](https://thetrickbook.com/trickipedia/bmx/manual) starts with Billy Perry's balance lesson before the hop manual variation.

### The Couch: playback and repairs

Chrome opened all 1,904 film pages. Before repairs, 1,644 primary videos and 30 excerpts started. Another 49 primary options failed or reported that the video was unavailable. The remaining 181 checks were restricted, inconclusive or flagged for runtime review. A successful start means the player decoded frames and advanced, not that someone watched the whole film. The player and the outbound link are separate checks: 1,274 direct YouTube watch requests redirected to Google and could not verify the destination.

| December 16 change | Titles | Verification |
| --- | ---: | --- |
| Replacement full film | 1 | [Ride Your F#%king Bike](https://thetrickbook.com/media/couch/ride-your-fking-bike-2017) started in Chrome on staging and production. The player duration matched the 43-minute film. |
| Official previews | 19 | Players started and matched the expected clip durations. [Momentum](https://thetrickbook.com/media/couch/momentum-1992) now plays Kelly Slater’s 3:41 section. These films still need full-length sources. |
| External full-film listings | 3 | Fandango at Home requires US sign-in for *Sipping Jetstreams* and *Drive Thru New Zealand*. Nalu TV offers *Many Classic Moments* for rent or purchase. We checked the listings, not playback behind the account or payment step. |
| Broken backup links removed | 2 | *NOW DAYS* and *The Source* kept their working primary players. These two were outside the 49 primary failures. |

Rechecking the other 26 primary failures found 12 missing Red Bull watch pages and players, nine private YouTube videos, two removals and one rights block. These 24 films need authorized replacements. Preserve their credits and check the exact edition, publisher, runtime and access terms before restoring playback. *Shaka* responded again, but playback remains unconfirmed. The Vimeo page for *Transgression* responded while its embedded player returned 404.

### Verified performances: two landings in CANNONBALL

[Chloe Covell](https://thetrickbook.com/riders/chloe-covell-skateboarding) lands a [kickflip](https://thetrickbook.com/trickipedia/skateboarding/kickflip) down [Wallenberg 4](https://thetrickbook.com/spots/ca/wallenberg-4?id=69c009017e2c70ccfa119a3a) in San Francisco. [Watch from 4:56](https://www.youtube.com/watch?v=Qehgf8ZMiDY&t=296s) in Thrasher's full upload of [CANNONBALL](https://thetrickbook.com/media/couch/cannonball-2026). The first angle shows the rollaway at 4:59. The second starts at 5:00 and shows the board flipping under her feet. [Red Bull's report](https://www.redbull.com/us-en/cannonball-red-bull-thrasher-video) confirms the rider, trick, film and location.

[Yuto Horigome](https://thetrickbook.com/riders/yuto-horigome-skateboarding) lands a **switch tailslide** down the [Staples Center Hubba](https://thetrickbook.com/spots/ca/staples-center-hubba-18-stair?id=69a758ee39cad265ad807dfb) in Los Angeles. [Watch from 28:16](https://www.youtube.com/watch?v=Qehgf8ZMiDY&t=1696s). The front view at 28:27 shows the same central ledge and parallel handrails as the [spot photo](https://findskatespots.com/spots/los-angeles-ca/chick-hearn-court-staples-center-hubba18-stair). [Thrasher](https://www.facebook.com/ThrasherMagazine/videos/1953276732302828/) and Red Bull identify the rider and stance. The card links to [Tailslide](https://thetrickbook.com/trickipedia/skateboarding/tailslide). Switch describes how Horigome performed it.

[Backend #99](https://github.com/wbaxterh/TB-Backend/pull/99) and [website #171](https://github.com/wbaxterh/TrickBookWebsite/pull/171) are live. Both records passed all eight production API and mobile Chrome checks. At 390px, [CANNONBALL](https://thetrickbook.com/media/couch/cannonball-2026) showed two cards. Each rider, trick and spot page showed one. The links reached the correct records and the timestamps matched the reviewed upload.

**Review rule:** Keep one record per performance. Link the four catalog IDs, exact upload, start time, evidence URL, review status and verification date. Watch the approach, trick and landing. Count a replay from another angle once. Leave the performance date and contest unset unless a source identifies them. A film release date is not a filming date.

**Release check:** From each of the four pages, follow the other three links and play the timestamp. Hide the card when a spot becomes private, a credit is withdrawn or the authorized upload changes. Keep community submissions separate. One week after release, Wes should check rider referrals from trick pages and reports of incorrect timestamps.

### Scooter: the Lyon 25 landing

[Kristian Albrecht](https://thetrickbook.com/riders/kristian-albrecht-scooter) cleared the Lyon 25 on June 23, 2024. [Watch from 14:22](https://www.youtube.com/watch?v=L8WbYfC6p6w&t=862s) in *The 7 Year LYON 25 Battle*. [OHLAY dates the landing](https://www.youtube.com/watch?v=GN4DdVNEg4A) and [Prime Scootering confirms the rider](https://www.youtube.com/watch?v=-TUoj6BMmpY). The film shows the approach, jump and rollaway. The whip to lipslide mentioned later is a separate performance.

The production directory reached **647 profiles** after adding Albrecht, Jared Adelson and Eden Gagliano. Adelson supplied archive footage and an interview. Gagliano gave an interview. Neither receives credit for Albrecht's landing.

The staging record links the rider, film and spot without assigning a Trickipedia trick. The proposed API requires an explicit stair gap and a matching sport. Older clients receive only records with tricks. Local mobile Chrome checks passed using the proposed API responses from staging data. After deploying the gap schema and client, verify all three staging pages, repeat the production dry run and check for duplicates before publishing. Review the spot's city field, which contains the street address.

### Rider careers: results, footage and missing sources

The first pass found 259 of 647 profiles with neither results nor highlights. Another 188 had contest history but no notable results, so the website showed no placements for those riders. These are coverage gaps. Some riders build careers through film parts, street skating or exploration without entering contests.

The December 17 UTC pilot added **37 sourced results**. [Yuto Horigome](https://thetrickbook.com/riders/yuto-horigome-skateboarding) has 17, including the Rome world title and both Olympic street golds. [Chloe Covell](https://thetrickbook.com/riders/chloe-covell-skateboarding) has 20, including her Street League wins in Tokyo and Sydney. Five highlights per rider are visible on the existing site. The full history and trick descriptions passed local mobile checks against staging data. A repeat production read proposed no additions. **257 profiles** still lack recorded results.

Use individual rows from the [Horigome](https://www.xgames.com/athletes/yuto-horigome/) and [Covell](https://www.xgames.com/athletes/chloe-covell/) X Games histories. Headline totals and old biographies can disagree. Hold the two Horigome rows without explicit sport labels. [World Skate](https://www.worldskate.org/skateboarding/news-skateboarding/3362-first-ever-olympic-street-finalist-contest-recap.html), [NBC Olympics](https://www.nbcolympics.com/news/japans-horigome-defends-skateboard-street-gold-usas-huston-jagger-win-silver-bronze) and the [Australian Olympic Committee](https://www.olympics.com.au/olympians/chloe-covell/) supply context for specific results and tricks. Keep Tokyo 2020 as the edition and 2021 as the year it took place.

#### Repeat the career review

From the website checkout with dependencies and Chrome installed, run:

```powershell
node scripts/rider-careers.cjs --audit | Set-Content -Encoding UTF8 career-queue.json
node scripts/rider-careers.cjs scripts/careers/street.json | Set-Content -Encoding UTF8 review.json
node --test scripts/careers/research.test.cjs
```

1. Start with `career-queue.json`. Review the rider's name, sport, aliases, existing links and credits. A missing field is a research lead, never a reason to invent a result. Route claimed profiles and conflicting identities to manual review.
2. Copy the street example into a new batch with a unique ID and at most 15 riders. Use the X Games athlete handle only after confirming the athlete page. The audit found 12 linked handles across skateboarding and snowboarding. The script reads those tables when supplied a handle. Other sources require editorial review and explicit `sources` and `events` entries. Omit `xgames` when it does not apply.
3. Check each organizer's final results by year, stop, division and discipline. Include the discipline in the contest name. Keep qualifying rounds, individual trick scores, season standings and finals separate. Mark `medal: true` on a non-X Games highlight only when the source awards medals. Check spelling variants against existing events before accepting additions.
4. Review filmographies, team catalogs, interviews and original footage as a separate pass. Record who rode, filmed or gave an interview. A reported trick can support a highlight. Only a reviewed landing with the correct upload, timestamp, rider and public spot belongs in verified performances. Check noncompetitive riders for contributions and influential parts instead of ranking them by missing podiums.
5. Inspect `review` for held rows. Compare proposed additions to both existing arrays, resolve conflicts and remove unsupported entries. Pass only the reviewed `batchId` and `riders` to the backend `scripts/enrich-editorial-riders.js`. Require matching staging preview and apply, API and mobile checks, production preview and apply, then a replay with zero changes. Preserve bios, claimed accounts and existing credits.

**Next sources:** prioritize official Street League finals and World Skate results, then UCI for BMX and mountain biking, FIS for snow sports, WSL and ISA for surfing, World Skate and FISE for scooter and inline, and IWWF for wakeboarding. Track missing series and corrections separately from the number of records added.

#### Preparing a Dot review

Run `npm run --silent riders:review | Set-Content -Encoding UTF8 review.json` in the website checkout with Chrome installed. The job reads public profiles and follows existing X Games athlete links. It writes no database records. If the exit code is nonzero or the report says `incomplete`, check the failures before handing off the batch.

On December 17 the job checked 158 rows for 12 linked riders. It found 97 duplicates, seven possible matches, 38 held rows and **16 candidates**. The prior 92-candidate file missed duplicates when years, sponsors and abbreviations changed. Use the new report. Ask Dot to compare the candidates with organizer results and existing profile highlights. A candidate still needs review. Check for missing host cities and distinguish qualifying positions from final results. Keep ambiguous disciplines and 99th-place labels on hold.

The first two highlights came from existing results: [Iris Pham's Aspen Street Style gold](https://www.xgames.com/events/aspen-2025/) and [Shaun White's perfect SuperPipe victory lap](https://www.usskiandsnowboard.org/news/white-nails-perfect-gold-superpipe-run). The `scripts/careers/aspen.json` example uses the existing event names to keep both highlights tied to their original results.

### BMX: two El Toro clips under review

| Rider | Footage | Evidence |
| --- | --- | --- |
| Justin Gautreau (Lil Juice) | [Cult Crew, 3:00](https://www.youtube.com/watch?v=hpOFOVA-eaQ&t=180s) | [DIG BMX](https://digbmx.com/videos/cult-lil-juice-battles-el-torro) identifies the tailwhip. The replay at 3:04 and front view at 3:10 show the same landing. |
| Stevie Churchill | [ONSOMESHIT, 0:46](https://www.youtube.com/watch?v=0BvbedBPxo4&t=46s) | The publisher credits a 360. The earlier stairs are a different set. The truckdriver was an attempt. Confirm permission for the Demolition promo before listing it. |

Both timestamp links played in Chrome. Gautreau's tailwhip is live. Churchill's 360 remains on hold. The 20-stair record lists BMX alongside skateboarding and scooter based on the Cult Crew footage and DIG report. Leave the landing dates blank.

**Next reviews:** Identify the exact spot and footage for Gavin Bottger's boardslide and Yuto Horigome's drop-in. Tom Schaar's 1080 at Woodward West needs a matching public venue and the correct Red Bull footage before linking it to a film.

### Search discovery

[Website #168](https://github.com/wbaxterh/TrickBookWebsite/pull/168) is live. In mobile Chrome, the Scooter filter returned 24 riders on page one and four more on page two, with no duplicates. *Particle* displayed the unavailable-film message.

The live sitemap listed 2,753 URLs, including 100 film details and no rider, shop or spot details. The proposed sitemap index produced **13,456 distinct URLs** in a local run using public catalog data from December 16. Sitemap inclusion makes a page discoverable. Search engines decide whether to index it.

| Sitemap | URLs in the test | Contents |
| --- | ---: | --- |
| Core | 2,653 | Homepage, media directory, events and Trickipedia |
| Riders | 642 | Directory and 641 published profiles |
| Films | 1,904 | Published film pages, including historical credits |
| Shops | 372 | Directory and 371 published shops |
| Spots | 7,885 | Directory and 7,884 approved public spots |

On December 22, [backend #109](https://github.com/wbaxterh/TB-Backend/pull/109) and [website #176](https://github.com/wbaxterh/TrickBookWebsite/pull/176) shipped the sitemap changes. All five public sitemaps parsed with **13,530 distinct URLs**: 2,694 core pages, 650 riders, 371 shops, 1,904 films, 7,908 spots and three directory pages. Catalog counts matched the API. Kevin Bækkel and Mons Røisland both returned HTTP 200 with the correct profile titles. Track crawl errors, indexed URLs and first referrals to credited riders.

### Next checks

- Review the remaining 26 tricks without active tutorials: 13 skateboarding, five surfing, three BMX, three longboarding and two inline. Prioritize BMX 360 and the inline grinds. The same bottom-to-top turn video appears on Aerial, Snap and Tube Ride. Verify trick-specific instruction before featuring it. Keep historical footage separate from lessons.
- Review the remaining 87 BMX and 346 scooter name matches across multiple films with verified starts. Confirm identity and role separately for each credit.

## Baseline

The public APIs returned 12,482 distinct records across six catalogs. Stats counted 8,211 total spots versus 8,125 approved results. The 2,120 personal trick records, 533 lists and 411 accounts are separate from the encyclopedia.

| Catalog | Records | Created / updated, Nov 16 to Dec 15 UTC | Coverage |
| --- | ---: | ---: | --- |
| Spots | 8,125 | 141 / 209 | 2,050 have terrain, skill level and access notes; 2,326 have operating status |
| Films | 1,904 | 58 / 81 | 1,875 have rider names; 1,901 list an official watch option |
| Events | 1,135 | 33 / 105 | 700 current or upcoming and 435 archived; all 461 populated spot references resolve |
| Editorial riders | 558 | 0 / 0 | 516 with film credits; 1 with signature tricks; all marked unclaimed |
| Trickipedia | 389 | 17 / 67 | 357 with active tutorials; 174 with reviewed or published next steps |
| Shops | 371 | Unknown / 35 | 274 with hours; 33 with team riders |

Creation and update counts overlap. Shops omit creation dates; some spot timestamps are missing. These are visible records, not job throughput. Active and official are catalog labels, not playback tests.

### Sport coverage

| Sport | Tricks | Active tutorial | Next step | Films | Profiles | Spots | Current events | Shops |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Skateboarding | 280 | 267 | 97 | 498 | 385 | 7,056 | 21 | 365 |
| Snowboarding | 74 | 74 | 74 | 239 | 173 | 1,044 | 323 | 61 |
| Scooter | 16 | 16 | 3 | 192 | 0 | 7,001 | 1 | 2 |
| Surfing | 7 | 0 | 0 | 599 | 0 | 1 | 38 | 69 |
| BMX | 6 | 0 | 0 | 46 | 0 | 836 | 48 | 5 |
| Inline skating | 2 | 0 | 0 | 123 | 0 | 928 | 19 | 10 |
| Longboarding | 4 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| Wakeboarding | 0 | 0 | 0 | 34 | 0 | 0 | 17 | 8 |
| MTB | 0 | 0 | 0 | 158 | 0 | 2 | 27 | 5 |
| Skiing | 0 | 0 | 0 | 19 | 0 | 1,047 | 505 | 15 |

Count each record once per applicable sport. Group surf/surfing, inline/rollerblading, scooter and MTB spelling variants. Other event disciplines are outside this comparison.

## Release checklist

### P0: trust and progression

- [ ] Reconcile conflicting spot publication signals with owner intent. Apply one public policy across discovery, detail, media and companion projections. Verify private, pending, withdrawn and ambiguous fixtures stay out. Check owner access separately. Rebuild derived data and verify removals before expanding imports.
- [ ] Keep unpublished riders out of discovery. Use canonical identity, biography, sport, location, event timing and venue in Kaori. Test known queries and check destination links after refreshing the index.
- [ ] Normalize completion across web, mobile, Mongo recommendations and graph projections. Prefer `trickipediaId`; never guess between sports. Test completion and undo for Method Grab in skate and snow. Reconcile historical records before measuring impact.
- [ ] Use the same edge review rules in the network API, graph and invariant checker. Verify references, same-sport links and an acyclic prerequisite graph before publishing.
- [ ] Review 63 possible next-step links across 33 tricks already referenced as prerequisites. Of 215 tricks without next steps, 19 are beginner tricks and four of those have candidates. A prerequisite does not automatically make the reverse direction good advice.

The baseline had 1,196 reviewed and 690 published links, all with evidence entries. No self-links, missing targets, cross-category links or prerequisite cycles. Seven slugs occur in both skate and snow; all category plus slug pairs were unique.

### P1: discovery and rider recognition

- [ ] Restore `/trickipedia`, preserve `/tricklist`, list all populated categories, and serve canonical trick content in initial HTML. Verify mobile can browse beyond the default 100 rows.
- [ ] Add paged public trick, rider, shop, film and spot URLs to sitemaps. Baseline: homepage, 2,254 event-path URLs and 101 media-path URLs. Check a sample of detail links per sport.
- [x] Pilot 25 surf profiles and verify the first BMX and scooter credits.
- [ ] Include local and emerging riders through organizer and shop nominations. Attribute member clips only with consent, independent of editorial identity.
- [ ] Add sport-specific instruction, techniques and drills, obstacle requirements and suitable practice locations. Start with Pop Up, Bottom Turn, Bunny Hop and beginner scooter gaps.
- [ ] Model performances with rider, trick, spot, film, timestamp, event, date, evidence and review state. Distinguish a mention from a documented performance. Add structured placements, runs, divisions and scores.

Of 21,655 nonempty film credits, 2,210 matched an editorial name or alias after normalization (10.2%). The 13,251 distinct normalized names are research leads, not verified people. All 1,230 explicit rider-to-film references resolved. The initial queue shortlisted 225 unmatched names, up to 25 per sport with at least two films. Kelly Slater appeared in 54 surf films.

### P1: repeatable ingestion

- [ ] Capture source ID, external ID, observation time, hash, URL and permitted use. Normalize sport IDs while preserving source labels. Store evidence and review state per claim.
- [ ] Reuse the editorial rider importer's dry-run and batch evidence pattern. Require zero inserts on replay. Preserve prior revisions for rollback, retry failed items only and refresh derived indexes after successful publication.
- [ ] Record per-source cursors, parser version, failure reason, age and added/changed/unchanged/rejected totals. Separate failed and empty fetches. Preserve event identity on reschedule.
- [ ] Reconcile public fields with storage contracts. Film, spot and event responses contain 265, 228 and 115 additional top-level fields respectively. Keep computed fields distinct from storage. Consolidate film roles and apply the same rights rules to both film importers. Review three films without an official watch option.
- [ ] Expand to brands, teams, equipment, milestones, terminology, organizations, publications, training programs and creators. Use verified credits to generate leads, not automatic identity merges.

## Weekly review

Measure unique readers who save a trick and log progress within seven days, and distinct credited riders receiving a first referral. Segment by sport, excluding staff and bots. Track reviewed links per editor-hour, import failures, source age, unmatched credits and beginner next-step coverage (70 of 72 on December 16, up from 53). Behavioral baselines require private analytics.

Proposed 90-day targets: 1,000 tricks, 2,500 editorial profiles, 3,000 films, 12,000 approved spots, 1,000 shops, ten sports with profiles, 40% credit matching and 95% beginner next-step coverage. Review quality and actual rider use before raising volume.

## Reproduce the baseline

The first implementation batch adds `node scripts/knowledge-review.js` in the backend. With `ATLAS_URI` and `MONGODB_DATABASE` configured for the intended environment, capture stdout as JSON. It reads the catalog, counts ambiguous spots without listing them, and regenerates the two editorial queues. Review each candidate against its sources. A new result is a lead, not a published claim. Run again after edits to confirm the gap closed.

Page through `/api/trickipedia` (skip, 250), `/api/riders/editorial` (page, 48), `/api/couch/films` (page, 100), `/api/spots` (page, 200), `/api/shops` (cursor, 60) and `/api/events` (cursor, 20, default and archive). Deduplicate IDs, reconcile totals and check event groups for overlap. Normalize credits with Unicode decomposition, mark removal, case folding and punctuation collapse.

Source snapshots: backend `11163cb`, web `209c972`, mobile v2 `26dd110`, docs `bfd93eb`. The audit compared 54 declared collection shapes with public responses and two derived structures. It did not inspect private databases, running jobs or installed builds.
