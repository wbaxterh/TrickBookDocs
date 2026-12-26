---
title: Mobile Home — next session
---

# Mobile Home: next session

**December 2026 · Pilot branch, not released.** [Mobile branch](https://github.com/wbaxterh/TrickBookFrontend/tree/feat/rider-next-session) starts from `v2-rebuild` at `4fec2e7`, including onboarding and campaign attribution. The docs baseline is `c9e91f2`. Use this handoff alongside the [signup audit](./signup-onboarding-audit.md). The current mobile work is independent of the web Coach preview and its private coaching memory.

## What a rider sees

After setup, a BMX rider who chose Events can return to Home and open BMX events again. A skater learning a manual can jump straight into the trick’s detail sheet. The main tabs stay put. Saving a sport without a goal no longer opens Spots automatically.

Home uses the first available signal:

1. A temporary **Change focus** choice, until undone or Home unmounts.
2. A focus pinned for that account on this device. **Remove pinned focus** restores the account default.
3. The confirmed goal from `GET /user/me` or `PUT /user/me/onboarding`. The first sport guides discovery.
4. An unfinished trick, prioritizing Learning and then recency. Lists have no reliable sport tag, so the card names the source list. Completed and mastered items are excluded. A failed list request shows a retry.
5. A chooser for tricks, spots, events or films.

Pins store only the focus key in account-scoped device storage. They do not change the server’s one-time onboarding record. Coordinate a versioned preferences contract with web before syncing pins across devices. Keep Coach notes, clips and drafts private.

## Discovery on Home

Learn tricks uses the rider's own public uploads, preferring a matching tag or caption and then their selected sport. Find events uses event artwork, Watch videos uses Couch covers, and Find spots uses a local photo or featured park. The card stays readable without artwork. Riders without a goal or unfinished trick see a focus picker.

**Spots near you** replaces the lower companion and goals sections. Ask Kaori stays at the top. When prompted by the rider, Home requests foreground location. With permission, it queries a rounded public map viewport, computes distances on device and shows up to six distinct photos within 25 miles, ranked by sport, park category, rating and distance. Tap a card for details or Open map for more. Monitor spot opens and saves from Home and feedback about irrelevant results.

From the Couch replaces crew clips and Homie Activity. Home ranks published films of at least 20 minutes with a supported source. The pilot weighs chosen sports, producer and viewing signals, with a 30-day half-life for learned interests. Opens count less than playback and completions. Completed and manually watched films leave recommendations. Each account has separate on-device history. Use the poster menu to mark watched, the film page to undo and the history icon to reset. YouTube and HLS report playback; Drive requires manual marking. No cross-device history yet.

Mobile `f5a51d1` keeps discovery in this order below Next Session: Spots near you → From the Couch → Events coming up → Explore tricks. Sections without eligible content may be hidden.

Events coming up ranks in-person venues within roughly 100 miles first using the existing Spots permission and on-device distance calculation. Candidates come from the first page for each of up to three selected sports and up to three recent saves, within 90 days. Without a nearby match or location, saved events, sport and date guide the choice. Distances are straight-line estimates.

Explore tricks opens Trickipedia details directly. Edit Profile → Trick level sets difficulty per sport. Auto uses the level of tricks being learned or completed, starting at Beginner without history. Suggestions rotate daily, favor landed prerequisites and exclude saved tricks. Test with two different sports, a new list addition and denied location. Track tutorial opens that turn into saved tricks and repeat practice.

## Ask Kaori pilot

The Home composer opens a dedicated Kaori chat. The magnifying glass still opens search. Tap Kaori’s portrait to see your conversations. The prompt passes through a single-use in-memory handoff scoped to the signed-in rider and bot. Only an opaque turn ID travels in the route.

Deploy the [API branch](https://github.com/wbaxterh/TB-Backend/tree/feat/kaori-chats) before testing separate saved chats. An older server with no thread endpoint still offers the original single transcript. The new API keeps `kaori_threads` separate from that archive, DMs and live voice. Six previous turns from the selected chat supply context alongside the existing companion profile. Deleting a thread removes that transcript, not profile memories.

Free riders can keep five saved chats and continue any of them. To start a sixth, choose which to delete first. Plus has no five-chat cap. The shared text allowance resets at midnight UTC (20 Free, 250 Plus); the app displays the server balance and local reset time. Opening history does not spend a question. Check prompt-to-reply success, duplicate turns, and repeat use of a saved conversation without collecting prompt text.

## Before release

Local checks: TypeScript and the Home pilot tests passed. The public catalog uses `MTB` in Trickipedia, `mtb` in Spots and `surf` in Couch. Keep these mappings when updating sport filters.

- Run the mobile typecheck and Jest suite. Test a temporary focus, failed write, sign-out, second account, relaunch and unpin. Verify completed trick removal and the exact list item opened.
- On iOS and Android test setup skip, saving sports only, already-mounted tabs, a denied location request and offline retry. Check MTB in Trickipedia and surfing in Couch. Recheck Spots alongside [viewport work](https://github.com/wbaxterh/TrickBookFrontend/pull/31).
- Confirm the actual installed build and analytics coverage separately by OS. No new tracking is required for the pilot. Profile pictures and Homies acceptance have separate pending changes.
- Product owner: review weekly. In a five-rider pilot, aim for four to resume unaided within 15 seconds and explain how to change focus. Record mismatches, then check return practice on a second day. If the card misroutes people, revert the mobile change; there is no server migration.
