---
title: Kaori answer quality and contest coverage
sidebar_label: Answer quality
---

# Kaori answer quality and contest coverage

**December 22, 2026.** The proposed changes use the same Gemini 3.5 Flash model as the deployed assistant. The biggest errors in the first six questions came from missing footage and UTC dates. The initial Kaori run met both the fact and citation requirements on one of six questions.

## December 29: web search enabled

Kaori met every automated fact and citation check on seven active questions. The four competing models each met both requirements on Park City only. All 28 competitor answers had search evidence. No request failed. Mammoth had expired and was excluded.

| Configuration | All fact patterns | All required citations | Complete |
|---|---:|---:|---:|
| Kaori with TrickBook retrieval | 7/7 | 7/7 | 7/7 |
| Gemini 3.5 Flash with web | 5/7 | 1/7 | 1/7 |
| GPT-6.3 Astra with web | 5/7 | 1/7 | 1/7 |
| Claude Opus 5.6 with web | 6/7 | 1/7 | 1/7 |
| Gemini Helium with web | 5/7 | 1/7 | 1/7 |

The clearest difference was linking the reviewed footage. This was one sample per question, mostly about known clips, scored automatically. It does not establish general superiority. Retained run: `kaori-web-controls-20261229.json`.

## Repeated samples and blind grading

In the benchmark branch, `npm run --silent kaori:compare -- --crew --samples=2` previews two questions about filming and photography on Cult Crew's El Toro edit. Append `--live` to make paid calls. Samples default to one and are capped at five per question per model. Use `answers`, not `questions`, as the denominator for repeated runs.

Save the `RESULT:` line as UTF-8 JSON. From the backend checkout:

```sh
node scripts/blind-review.js prepare run.json review
node scripts/blind-review.js grade review/packet.json review/key.json
```

Give only `packet.json` to a reviewer who has not seen the original results. Keep the key and raw report separate. The packet shuffles answers and removes model labels, costs and automated checks. The answer itself can still hint at the author. Request errors stay in the denominator.

**December 29 crew pilot:** all five systems matched the names in all four responses each. Kaori, Gemini Flash, Opus and Helium linked the original upload four times. Astra did so three times and linked a page embedding the edit once. All 16 competitor answers had search evidence. These are automated checks on two questions about one source. They show no factual advantage on easily searchable credits. The run also exposed unsolicited commentary in Kaori's replies. Retained run: `kaori-crew-20261229.json`.

Mark each field true or false. **factsCorrect** requires the full requested answer and correct role attribution. **sourcesSupport** requires a source that actually establishes the answer, including a timestamp when requested. Accept alternative reliable sources. **unsupportedClaim** flags additional claims the evidence does not establish, such as identifying a particular camera operator from a shared filming credit. Record disagreements in `notes`. Score only after review. A complete answer needs both positive checks and no unsupported claim.

## December 22: OpenRouter without web search

On the same first six questions, the candidate improved from 1/6 to 6/6 complete answers. It also passed both additional film questions. The table uses one response per question for each configuration. No requests failed. Costs cover eight answers per row, including tool follow-ups.

| Configuration | All fact patterns | All citations | Complete | Mean seconds | Reported USD |
| --- | ---: | ---: | ---: | ---: | ---: |
| Kaori candidate, Gemini 3.5 Flash | 8/8 | 8/8 | 8/8 | 1.65 | 0.0292 |
| Gemini 3.5 Flash alone | 2/8 | 0/8 | 0/8 | 2.02 | 0.0190 |
| GPT-6.3 Astra alone | 2/8 | 0/8 | 0/8 | 4.14 | 0.0396 |
| Claude Opus 5.6 alone | 1/8 | 0/8 | 0/8 | 6.07 | 0.0851 |
| Gemini Helium alone | 1/8 | 0/8 | 0/8 | 1.98 | 0.0144 |

The first Kaori run called Justin Gautreau's tailwhip a barspin and gave January 24 as the last day of Park City. The candidate linked [the tailwhip at 3:00](https://www.youtube.com/watch?v=hpOFOVA-eaQ&t=180s) and gave [January 21–23 in Park City](https://thesnowleague.com/events/s2-park-city-2027/). Some raw models correctly declined to guess when they lacked the footage. A zero in the complete column does not imply eight hallucinations.

Before choosing a different default model, test more sports, ambiguous names, missing and withdrawn evidence, past results and canceled events. Run multiple samples, blind the model labels for human review and compare a search-enabled control. Track unsupported claims separately from omissions.

## What changed

- A performance question can now look up a named rider or spot and use the same live checks as the public performance endpoint. Visibility, the exact upload and the rider credit all matter. Each record pairs the trick and date with a timestamped link. A missing record does not prove a trick never happened.
- Calendar questions use `search_events`. The tool recognizes railjam, rail jam and rail-jam across titles, aliases and structured disciplines. It returns venue-local dates, omits clock times for TBA events and exposes the listing's source. The default forward window is still 60 days.
- Factual answers lead with the result and source. Ordinary conversation keeps Kaori's longer character prompt. The new performance lookup reads MongoDB directly and does not require a vector reindex.

## How to compare answers

Run from `TB-Backend` with the usual server configuration. Previewing the suite does not call a model. Live runs incur OpenRouter charges.

```sh
npm run --silent kaori:compare
npm run --silent kaori:compare -- --live
npm run --silent kaori:compare -- --live --raw
npm run --silent kaori:compare -- --live --agent-only
npm run --silent kaori:compare -- --live --transfer
```

Factual comparisons now request OpenRouter web search for every competitor (Exa, up to five results per question). Use `--raw` to reproduce the older no-search setup. Each model gets the same single-turn question. Kaori uses TrickBook retrieval and read-only tools. No account history or memory is included.

Save the final `RESULT:` JSON with the answers, questions, model IDs, latency, reported costs and scores. Check `searchEvidence` against the number of questions for each `web:` row. A positive search count or a URL annotation is evidence; the request setting alone is not. Review missing evidence and request errors before drawing conclusions. Equivalent YouTube timestamps count, including short links and in-range citation annotations. Review alternate sources manually before treating an exact-link miss as a factual error.

The six initial questions covered Dixon's two dated sessions, Merlino, Gautreau, the wrong El Toro obstacle, Park City and Mammoth. Two additional questions checked transfer to [CANNONBALL](https://thetrickbook.com/media/couch/cannonball-2026) at Wallenberg and Staples Center. The two calendar cases expire when the events begin. Replace them with verified future events in `kaori-rag/answer-cases.json`.

The scorer checks fact patterns and exact links. A complete response needs every required pattern and citation. Either an organizer link or a TrickBook listing qualifies for the event questions. A correct answer with a different source can fail. A contradiction can still match a keyword. Read answers beside their sources and separate honest uncertainty from invented details. These deliberately source-heavy examples measure the value of retrieval on this catalog, not general model intelligence.

## Contest discovery

The [Kaori Coach preview](/docs/features/ai-companions/kaori-coach) uses a separate coaching benchmark and reads scheduled events from the calendar. Discovery candidates do not appear in practice plans.

`npm run --silent events:discover` compares public organizer and partner pages with the paginated TrickBook calendar. The December 22 run returned 18 rows: eight for review, four already listed, four past and two held. The proposed `Contest discovery` workflow produces a `contest-review` artifact at 09:37 UTC daily once on the default branch. It needs no database credentials. Each source has a link limit, health record and independent failure handling.

| Source | What to check |
| --- | --- |
| [Red Bull Heavy Metal](https://www.redbull.com/us-en/event-series/red-bull-heavy-metal) | Minneapolis Jan 16, Pittsburgh Feb 6, Salt Lake City Feb 13 and Boston Feb 27, 2027. Keep qualifiers separate from finals. |
| [The Snow League](https://thesnowleague.com/events/) | Aspen Snowmass Jan 7–9, Park City Jan 21–23 and LAAX Mar 11–13, 2027. Park City is listed. |
| [Monster Energy](https://www.monsterenergy.com/en-us/events/) | The direct request returned HTTP 403. [The Boardr](https://www.theboardr.com/events/4363) confirmed Swampfest, Mar 11–13. A sponsor match is partial coverage. |
| [Rockstar Energy Open](https://news.vailresorts.com/RSEOBreck) | The host's Breckenridge announcement covers Dec 18–20, 2026. It belongs in history, not upcoming recommendations. |
| [Mammoth](https://www.mammothmountain.com/things-to-do/events) | Rail Jams 2 and 3 are listed for Dec 28 and 30, 2026. |
| [X Games](https://www.xgames.com/) | Aspen Jan 29–31, 2027 needs review. Calgary and Ruka had page headings that contradicted the event URLs. Hold both. |

`listed` means the source URL and local dates match a scheduled or ongoing row. Check `reconcile` and `possible duplicate` against venue, season and discipline before adding anything. A `review` label is a lead, not proof that the event is missing. Check status, local time, exact venue, eligibility, registration and official links before publication. Keep `hold` rows out of the calendar and inspect failed feeds rather than interpreting them as empty.

The existing daily importer still handles X Games, The Boardr, a curated official list and premieres. Its most recent log showed 29 fetched and 25 upserted, with four BMX slug collisions. Resolve those identities separately before retrying writes. The discovery workflow only produces evidence for review.

### December 22 follow-up

The four BMX records had corrected dates or venues under the original public slugs. Their official source IDs still matched. A read-only replay of the [identity guard](https://github.com/wbaxterh/TB-Backend/pull/111) held all four and allowed the other two official editions through.

Source review found 18 prospective listings with no apparent match across 693 upcoming records: the eight discovery leads, two X Games corrections and eight regional rail jams. These are pending editorial review and publication.

An additional normalized comparison against all 1,177 production records found no exact title, slug, alias, source or registration URL match. Staging returned zero events on December 22. Use a reviewed staging fixture before testing event suggestions there. An empty staging response does not validate calendar coverage.

- Use [Snowbird's announcement](https://www.snowbird.com/community/press-releases/freeride-world-tour/) for the Utah weather window of March 16–22, 2027. The exact competition day is pending.
- The [X Games league announcement](https://www.xgames.com/news/moonpay-x-games-league-goes-global-for-inaugural-winter-season-with-three-stops-across-north-america-and-europe/) confirms Calgary and Ruka despite reused page headings.
- Regional registration pages include [Mount Southington](https://liveheats.com/events/586754), [Heavenly](https://liveheats.com/events/581243), [Sugar Bowl](https://liveheats.com/events/581607), [Buttermilk](https://liveheats.com/events/583789), [Sierra-at-Tahoe](https://liveheats.com/events/589196) and [Woodward Park City](https://liveheats.com/events/588503). Recheck registration before recommending entry.
- [Swampfest](https://florideahswampfest.com/) advertises March 11–14. The Boardr and TrickBook end March 13. Confirm Sunday programming before changing the existing listing.
