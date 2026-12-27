---
title: Kaori Coach
sidebar_label: Kaori Coach
---

# Kaori Coach

Kaori Coach turns reported attempts into a four-week practice schedule. Ask for coaching in text chat or Kaori Live, or use the web planner for a ride journal, manual clip review and calendar downloads.

## Try a session

In an empty Kaori chat or [Kaori Live](https://thetrickbook.com/kaori-live) composer, tap **Coach me** to start an editable message. Send it to begin. You can also speak your request in Live using the microphone. Kaori asks for missing details and uses the same planner as [the web form](https://thetrickbook.com/coach). Live coaching works from what you tell Kaori, without inspecting your camera or private clips. Try:

> I snowboard and want to put together a consistent rail jam line. I can ride Tuesdays and Saturdays. I landed 8 of 10 boardslides and 3 of 10 front boards. Build me a practice plan and look for events in California.

These numbers tell us the rider reported more consistent boardslides in this sample. They cannot tell us how fast the rider approached, whether they rode away cleanly or whether they're a professional. Look for a plan that revisits the weaker skill, maintains the stronger one and gives the rider a way to measure progress. After another session, enter fresh counts and compare the focus.

### After a ride

1. **Save plan on this device** keeps one plan in this browser. Anyone using the same browser profile can read it. Replacing or deleting the plan removes its local logs and notes. Reloading a saved plan restores practice dates, not live event listings or guide links.
2. Log landed and total attempts for the session. Previewing an adjustment adds the logged counts to the starting counts and requests a new block from today. Notes stay local. Only save the new block if you're ready to replace the old one.
3. **Review a private clip** plays a file on your device. Slow it down, mark attempts and replay a make beside a miss. In the staging preview, tap **Frames** beside a mark to inspect the second before and after it. Tap any frame to jump to that point. If the clip cuts off too soon or a frame has very little contrast, check the original at half speed. Mark an obstructed landing **Unclear**. You decide what landed. The clip, frames and marks are temporary. Enter the counts you want to keep in the journal.
4. **Ask Kaori about my next drill** opens a draft with your goal and practice counts if the composer is empty. Review it before sending. Chat uses the usual message storage and model processing. The draft excludes your clip and journal notes.

### What counts as evidence?

| Evidence | Useful for | Limit |
| --- | --- | --- |
| Self-reported attempts | Choosing a practice focus | Depends on conditions and how the rider counted |
| Edited highlight | Reviewing one visible attempt | Misses and repeatability are unknown |
| Uncut attempt sequence | Estimating consistency under similar conditions | A single session does not describe a career |
| Official result | Placement in a named event, round and division | Does not imply sponsorship or professional status |
| Rider or team confirmation | Documenting a stated role during a specific period | Does not determine current ability |

For “Am I pro?”, separate **professional status**, **demonstrated skills** and **readiness for a particular event**. Never assign professional status from a score, follower count or highlight reel. If the evidence is thin, explain what is missing. Unknown terrain stays unassessed.

### Coaching memory (staging)

After previewing a plan while signed in, choose **Remember for chat and Live**. This saves one baseline on your account: sport, goal, riding days, skill names, reported counts and the save date. Keep private details out of your goal and skill names. The baseline excludes the region field, videos, journal notes and generated sessions.

Ask “Coach me using my saved baseline” in a later conversation. Kaori can send those saved inputs to the chat model for coaching. Tell Kaori if your goal or counts have changed. Chat does not update the saved baseline. To change it, open the planner, choose **Use saved counts**, edit your inputs and preview the new plan. Choose **Replace coaching baseline** to confirm.

**Forget coaching baseline** removes the account copy. Your browser journal and existing chat messages have separate lifetimes. Deleting a baseline does not erase information already shared in a conversation.

When marking a clip, choose **Ask Kaori about these counts** to review an editable summary. It excludes unclear attempts from the denominator. Only use marks for a single skill. The clip stays in your browser, and Kaori cannot verify a landing from those numbers.

## Implementation

The web form calls `POST /api/coach/preview`. Chat uses the `preview_coach_plan` tool. Both call the same planner. The form needs no model call or social login. The preview endpoint has no database writes. Chat messages still follow the existing chat storage and model-processing path.

```json
{
  "sport": "snowboarding",
  "goal": "Build a consistent rail jam line",
  "availability": [2, 6],
  "startDate": "2027-01-04",
  "region": "California",
  "skills": [
    { "name": "Boardslide", "landed": 8, "attempts": 10 },
    { "name": "Front board", "landed": 3, "attempts": 10 }
  ]
}
```

Weekdays run from Sunday (0) to Saturday (6). Dates represent local practice days. The server selects scheduled contests, races, jams and clinics by sport and optional region. Only calendar records can supply event links. The planner can still return practice sessions if the calendar is unavailable. An unavailable feed and an empty search mean different things.

Check the event page for age, division, cost, registration and invitation rules. A suggested event is not an entry, reservation or commitment. Treat tentative times as dates only. A rider can export practice dates without connecting their calendar account.

### How the four weeks work

The schedule moves through baseline, repetition, variation and a recheck. For a Saturday/Sunday pair, practice rotates between the two days. The other day is for review. Calendar titles distinguish the two. If there are more skills than practice slots, the plan names the skills left out.

Under ten attempts on one skill is insufficient evidence. With at least ten, rates below 50%, 50% to under 80%, and 80% or higher suggest simplifying, repeating or varying one cue. These are planning rules, not validated skill grades.

The server matches logged skills to unique Trickipedia guides in the selected sport. A guide can supply a setup cue. A reviewed foundation that still needs work gets priority over the target. For example, 2/10 ollies and 0/10 kickflips put the ollie first. Events are capped at six within the four-week window. US states and Canadian provinces accept postal codes or full names, such as `CA` and `California`.

## Coaching benchmark

Use `npm run kaori:compare -- --coach` for a dry run. Add `--live` for paid OpenRouter calls, and `--agent-only` to reuse previously captured raw controls. The five questions cover progression, professional status, false endorsements, missing practice history and the limits of two attempts.

The first run exposed two mistakes in the evaluation: quoted claims and explicit denials could trigger the same penalty as an assertion. The revised scorer was applied to the retained controls. With that rubric the first Kaori run passed 4/5, and the revised coaching prompt passed 5/5. Standalone Gemini 3.5 Flash passed 4/5. GPT-6.3 Astra, Claude Opus 5.6 and Gemini Helium each passed 5/5. The original footage and calendar suite still passed 8/8 on the candidate.

These are development cases, one sample per configuration. Only Kaori must request the planner on the scheduling case. The trace proves a request, not that the generated advice followed every step. Reviewers should check the actual plan, drill quality and unsupported claims separately. The coaching results do not establish a lead over standalone models.

## From preview to season planning

1. **Practice history.** Let a signed-in rider opt into saving a plan, log attempts by stance and terrain, correct mistakes and compare similar sessions. Retain the counts and conditions behind each change. Use Trickipedia prerequisites for recommendations and link the actual tutorial.
2. **Season calendar.** Ask for home region, travel limit, budget, discipline and preferred divisions. Distinguish entering from spectating. Surface deadlines, conflicting travel dates and recovery days. Recheck cancellations before sending reminders. A rider must confirm changes to a saved calendar.
3. **Private footage.** Start with a rider-selected upload. Confirm rights, isolate it from public posts, restrict playback to the owner, state retention before upload and support deletion of media and derived analysis. Require an explicit decision before any public reuse. Never index private clips in the public knowledge base.
4. **Social imports.** Add provider-specific authorization only where platform APIs permit it. Let the rider select clips, revoke access and remove imported copies. A public link alone does not prove ownership, authorize copying or guarantee the model saw the video.
5. **Career context.** Compare against verified performances and event results in the same discipline. Include film, community and creative contributions alongside contest placements. Record the period and source for each claim. Avoid a single universal ranking across sports.

### Footage release criteria

The offline scorer measures predictions for **one preselected attempt per clip**. It does not find attempts in a full session or decide whether an assessment is safe to release. No video goes to the scorer. Keep source files, receipts and labels outside the repository.

1. Verify permission for this evaluation against current consent records. Use a stable anonymous rider ID and one primary angle per attempt. Keep every clip of a rider in a single split. Reserve test riders before training.
2. Have two reviewers work independently, without model outputs. Use one canonical trick ID and the landing timestamp in milliseconds from the start of the clip. Mark an incomplete view `unclear`. Resolve disagreements before scoring.
3. Generate predictions without exposing the reference labels. Match each prediction to its test attempt and the SHA-256 digest of the exact clip. Use `unclear` for abstentions. Missing predictions invalidate the run.
4. From the backend checkout run `npm run kaori:footage -- <manifest.json> <predictions.json>` with the two local file paths. Each file is a JSON array. See `test/coach-footage.test.js` for synthetic examples.

Example manifest entry (synthetic):

```json
{
  "attempt": "try-1",
  "rider": "rider-1",
  "sport": "skateboarding",
  "split": "test",
  "sha256": "1111111111111111111111111111111111111111111111111111111111111111",
  "durationMs": 4000,
  "consent": {"receipt": "release-1", "active": true, "scope": "coach-evaluation", "expiresAt": "2030-01-01T00:00:00Z"},
  "reviews": [
    {"reviewer": "a", "trick": "ollie", "outcome": "missed", "timeMs": 2000, "visible": {"approach": true, "execution": true, "landing": true, "exit": true}},
    {"reviewer": "b", "trick": "ollie", "outcome": "missed", "timeMs": 2120, "visible": {"approach": true, "execution": true, "landing": true, "exit": true}}
  ]
}
```

The matching prediction needs `attempt`, `sha256`, `outcome`, and, for a definite call, `trick` and `timeMs`. Valid outcomes are `landed`, `missed` and `unclear`. The scorer checks receipt metadata and matching digests. It cannot verify signatures, reviewer independence or the original file. Recheck withdrawals and hash the files before every run.

Read results per sport. A miss called landed is a false landing. Any definite prediction on an unclear view is an unsupported call. Abstaining on a clear attempt counts against accuracy. Timing error uses only definite calls on clear attempts, measured against the reviewers’ midpoint. A null metric has no eligible examples.

Build a consented, independently labeled evaluation set before offering automatic assessments. Separate riders across training and test sets. Include misses, partial views, alternate angles, switch stance and different camera speeds. Measure trick identification, landing detection, timestamp accuracy, false confirmations and abstentions by sport. Review the approach, execution, landing and rollaway. An obstructed landing warrants a request for a better angle. Count alternate angles once.

Ask a qualified reviewer to compare coaching advice without model labels. Score whether the advice is specific, supported by visible evidence and appropriate to the terrain. A model should not recommend a larger obstacle merely because a rider landed one attempt.

## Related work

- [Knowledge sources and spot history](/docs/features/ai-companions/knowledge-sources): the public evidence rules behind historical comparisons. A rider's private practice log has a separate purpose.
- [Answer quality and contest coverage](/docs/features/ai-companions/answer-quality): keep the eight original questions as a regression check. Score coaching separately, including refusal to invent personal observations and whether the schedule respects stated availability.
- [Catalog audit](/docs/roadmap/knowledge-audit-2026-12): track verified footage, career research, missing tutorials and event coverage alongside the coaching work.
