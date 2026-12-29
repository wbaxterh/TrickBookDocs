---
title: Knowledge sources and spot history
sidebar_label: Knowledge sources
---

# Knowledge sources and spot history

**December 17, 2026.** When someone asks “Who has landed tricks at El Toro?”, Kaori should be able to point to the exact footage, identify the obstacle and explain which claims still need evidence. A chapter titled “Famous attempts and tricks” is a place to look. It does not establish a landing.

## El Toro research queue

Of the 20 [TransWorld leads](https://skateboarding.com/news/abdarchives-el-toro), two match an existing official free cut in [A Happy Medium 2](https://thetrickbook.com/media/couch/a-happy-medium-2-2011). Start review at [Derek Tracy, 30:16](https://www.youtube.com/watch?v=7V21_DGAjQg&t=1816s) and [Aaron Homoki, 44:16](https://www.youtube.com/watch?v=7V21_DGAjQg&t=2656s). Both names appear in the film's rider list. Neither cue has been verified as a complete landing.

Sixteen distinct names lacked an exact public skateboarding profile match in the December 22 review. Eight of those names appear in 22 film or edit credits, including eight for Homoki and three for Tracy. Check aliases, claimed accounts and primary sources before creating or linking profiles. A name match alone is not an identity check.

The [Kaori answer quality and contest coverage report](/docs/features/ai-companions/answer-quality) compares the current assistant with a proposed retrieval change and four models accessed through OpenRouter.

**December 22 review:** [DIG BMX's El Toro documentary](https://digbmx.com/videos/hallowed-ground-episode-2-el-toro) identifies a [Stevie Churchill chapter at 8:33](https://www.youtube.com/watch?v=tVOsnyo5ZUM&t=513s). This is a navigation cue. The repost reports a 360 and an unsuccessful truckdriver. Neither gets a new performance credit without continuous footage establishing the outcome and an authorized cut. The historical review also surfaced 20 TransWorld claims. Fifteen references returned video metadata; none of those checks establishes a landing.

## What is live

The production Atlas index `kaori_vector_index` was queryable and returned a vector match during the December 17 check. `kaori_knowledge_chunks` uses 384-dimensional `Xenova/all-MiniLM-L6-v2` embeddings. The backend combines keyword and vector matches, removes duplicates and checks current source visibility before returning results.

| Indexed source | Documents |
| --- | ---: |
| Spots | 7,884 |
| Films | 1,904 |
| Events | 1,147 |
| Riders | 647 |
| External articles | 460 |
| Tricks | 389 |
| **Total** | **12,431** |

Pinkbike accounted for 274 of the 460 articles. The rest came from Stab (93), Free Skate Magazine (41), Be-Mag (20), Parkour Earth (20) and Alliance Wake (12). Only eight documents mentioned El Toro in the title or content. Neither Dern Brothers episode appeared by upload ID. More diverse sources are the first priority. Keep Atlas while we measure retrieval quality.

## How evidence moves through the system

```mermaid
flowchart TD
    A[Publisher registry] --> B[Check source and capture metadata]
    B --> C[Timestamped research leads]
    C --> D[Resolve rider, trick and obstacle]
    D --> E{Editorial review}
    E -->|Unclear or conflicting| F[Hold with reason]
    E -->|Approved context| G[Citable search document]
    E -->|Verified landing| H[Canonical performance]
    G --> I[Atlas keyword and vector retrieval]
    H --> J[Rider, trick, film and spot pages]
    H --> I
    I --> K[Recheck visibility and cite evidence]
```

The pilot now matches selected research notes against public catalogs and reports what still needs review. The publication and indexing steps remain planned. Existing public results and verified performances use their own publication paths.

## Run the El Toro pilot

From the [backend](https://github.com/wbaxterh/TB-Backend) checkout containing the pilot, run:

```sh
npm run --silent knowledge:video-review > video-review.json
```

The command reads `knowledge/video-sources.json`, checks YouTube oEmbed for the expected channel and title, and checks each spot's ID, name, approval and public visibility through the public API. No database credentials are needed. Editors supply chapter offsets; oEmbed cannot verify the chapter text, footage or playback rights.

The first run produced **nine leads** from selected chapters of [Spot History](https://www.youtube.com/playlist?list=PLfYbJqbZjm0PTphF2foiPpdb5gtlPpRLH). Eight point to the 20-stair for review and one to the 22-stair rail. These are candidate matches.

**December 29 review:** the expanded queue checked 13 markers across four uploads. All passed the title, publisher and public spot checks. Seven markers still need individual research. Four previously published landings matched the catalog. Three other claims remain on hold:

| Claim | Review cue | Why it is held |
|---|---|---|
| Stevie Churchill, reported 360 | [DIG BMX 8:33](https://www.youtube.com/watch?v=tVOsnyo5ZUM&t=513s) | Alternate source for one existing claim. The repost lacks an eligible catalog cut. Check continuous playback and keep the truckdriver attempt separate. |
| Derek Tracy, reported early grab | [A Happy Medium 2 at 30:16](https://www.youtube.com/watch?v=7V21_DGAjQg&t=1816s) | The official upload matches. Resolve the rider identity, link the credit and review the full sequence. |
| Aaron Homoki, reported tuck knee | [A Happy Medium 2 at 44:16](https://www.youtube.com/watch?v=7V21_DGAjQg&t=2656s) | The official upload matches. Resolve identity, trick and rider credit, then check the full sequence. |

The [TransWorld archive](https://skateboarding.com/news/abdarchives-el-toro) points into the same film. A link into a film is not independent footage. Neither the 2011 film release nor the 2012 upload establishes when a trick was landed.

| Source and chapter | Review question |
| --- | --- |
| [Episode 1, 1:23](https://www.youtube.com/watch?v=eJn8v6YdFvw&t=83s) | Which clips show attempts and which show a rollaway? The chapter label is auto-generated. |
| [Episode 32, 1:21](https://www.youtube.com/watch?v=HkQeMZ08Rzs&t=81s) | Does the historical footage show the gap, a handrail or a different obstacle? |
| [Clive Dixon, 6:29](https://www.youtube.com/watch?v=HkQeMZ08Rzs&t=389s) | What does the rider describe, and where is the original footage? |
| [Nick Merlino, 13:22](https://www.youtube.com/watch?v=HkQeMZ08Rzs&t=802s) | Can we match the interview to an authorized cut and timestamp? |
| [More 22 Stair History, 50:26](https://www.youtube.com/watch?v=HkQeMZ08Rzs&t=3026s) | Keep the Tennis Courts 22 Stair Rail separate from the High School 20 Stair and nearby park ledge. |

`needs_review` means all metadata checks passed. `incomplete` and a nonzero exit mean at least one source or spot check failed. Inspect `held` before retrying. Each lead has a stable `youtube:videoId:seconds` ID and a content hash. Compare by ID and hash to find corrections. A moved timestamp creates a new ID; retire the old lead after review.

## Compare an interview with the footage

Run `npm run --silent knowledge:evidence > evidence.json` in the backend checkout containing the evidence pilot. The command reads editor-written notes in `knowledge/video-evidence.json`, rechecks the source registry and compares each note with current public records. It does not download transcripts, publish performances or index notes in Atlas.

The second pass added an editorial marker at [38:22](https://www.youtube.com/watch?v=HkQeMZ08Rzs&t=2302s) for BMX inside a skateboarding episode. Three of the ten markers now have notes. Seven still need review. Four of the five leads went live on [El Toro High School 20 Stair](https://thetrickbook.com/spots/ca/el-toro-high-school-20-stair?id=69a75fdb39cad265ad8082a1) on December 22.

| Rider | Interview or commentary | What to check next |
| --- | --- | --- |
| Clive Dixon | [Noseblunt, 8:04](https://www.youtube.com/watch?v=HkQeMZ08Rzs&t=484s) | Thrasher opens *El Toro Relapse* with the [August 16, 2017 date card](https://www.youtube.com/watch?v=nswICjA4ZYg&t=14s) and [noseblunt at 0:17](https://www.youtube.com/watch?v=nswICjA4ZYg&t=17s). |
| Clive Dixon | [Nollie entry, 8:38](https://www.youtube.com/watch?v=HkQeMZ08Rzs&t=518s) | The [March 18, 2018 date card](https://www.youtube.com/watch?v=nswICjA4ZYg&t=36s) introduces the return. Use the [nollie noseblunt at 3:19](https://www.youtube.com/watch?v=nswICjA4ZYg&t=199s). The angle at 3:30 repeats the make. |
| Nick Merlino | [Interview, 14:02](https://www.youtube.com/watch?v=HkQeMZ08Rzs&t=842s) | Published: [Thrasher, 0:55](https://www.youtube.com/watch?v=dUEjtGv2jz0&t=55s) shows the switch ollie. Count repeated angles once. |
| Stevie Churchill | [360, 38:22](https://www.youtube.com/watch?v=HkQeMZ08Rzs&t=2302s) | Verify rights for the Demolition promo or locate the original. |
| Justin Gautreau | [Tailwhip, 38:38](https://www.youtube.com/watch?v=HkQeMZ08Rzs&t=2318s) | Published: [Cult Crew, 3:00](https://www.youtube.com/watch?v=hpOFOVA-eaQ&t=180s). [DIG BMX](https://digbmx.com/videos/cult-lil-juice-battles-el-torro) corroborates the rider and trick. |

All five notes match public rider and trick IDs. The release added BMX to the High School 20 Stair only. The Tennis Courts 22 Stair Rail and park ledge are different obstacles.

**Two sessions in one edit:** Dixon's sessions share one rider credit, [one edit](https://thetrickbook.com/media/couch/clive-dixon-el-toro-relapse) and the same Noseblunt Slide ID. The return has `entry: nollie`. Keep a separate `clip.dateCard` citation for each reported date. The [publisher's description](https://www.thrashermagazine.com/articles/videos/clive-dixon-s-el-toro-relapse-video) distinguishes the visits. Neither date comes from the upload date.

**Short edits:** Keep complete publisher edits in `couch_videos` as `type: edit`, separate from the full-film catalog. The evidence checker reads both catalogs. An edit requires a public slug, available status, matching spot sport, rider credit, and an official free watch option for that exact upload. A trailer, repost without confirmed rights or interview timestamp cannot stand in for a reviewed cut. The video release year is not the landing date.

**Adding a note:** give the claim a unique ID, copy the lead ID and `contentHash` into `lead` and `revision`, and record the discussion time in seconds. Keep any supporting upload, publisher and clip time under `clip`. Use the base trick and preserve stance or entry separately. Write a short question identifying the missing evidence.

**Reading the report:** `failures` means the source, revision, citation boundary or catalog check failed. A row with `hold` lists missing or ambiguous matches. A row with `needs_editorial_review` has catalog matches only. `remaining` lists markers without successfully processed notes. A run can complete with every row on hold.

## Review rules

1. **Register the source.** Record publisher, channel, series, sport, permitted use and original URL. Use public metadata for this pilot. Only process transcripts when permission covers that use. Keep original reporting distinct from commentary that repeats it.
2. **Resolve identities.** Match the rider, sport, aliases, trick, film and public obstacle to canonical IDs. Hold ambiguous matches. A credit alone cannot establish a performance.
3. **Check the claim.** Distinguish interview recollections, attempts, contest placements and filmed landings. For a landing, inspect approach, execution, landing and rollaway in the authorized upload. Record the precise time, stance and verification date. Count alternate angles once. Leave the landing date unknown unless independently established.
4. **Publish or hold.** Keep conflicting claims with their sources and reasons. Require separate evidence for a first or record. Say “earliest documented in TrickBook” when the archive cannot establish a worldwide first.
5. **Recheck availability.** Before serving approved context, verify that the source and linked entities are still public and the reviewed revision is current. Withdraw stale citations and queue corrections for review.

## Next releases and acceptance checks

- **Evidence review:** persist reviewer decisions against the exact note revision, detect duplicate footage across uploads and reopen changed claims. Keep these out of the contest-only rider importer.
- **Search integration:** index approved context with timestamp links and live visibility checks. Test the 20-stair against the 22-stair, attempted versus landed, duplicate angles and withdrawn uploads. Require zero private or unreviewed results.
- **Retrieval evaluation:** compare exact names, semantic results and graph links on the same questions. Track correct citations in the top five results, wrong-obstacle matches and unsupported answers. Use that baseline before considering a database change.
- **Coverage:** review the remaining playlist, then add original film releases, rider interviews, specialist publications and organizer standings across sports. Track verified additions and corrections per publisher, not just document count.

See the [catalog audit and backlog](/docs/roadmap/knowledge-audit-2026-12) and [companion retrieval history](/docs/features/ai-companions/rag-and-tools).
