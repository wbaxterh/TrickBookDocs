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

## Before release

Local checks: TypeScript and the Home pilot tests passed. The public catalog uses `MTB` in Trickipedia, `mtb` in Spots and `surf` in Couch. Keep these mappings when updating sport filters.

- Run the mobile typecheck and Jest suite. Test a temporary focus, failed write, sign-out, second account, relaunch and unpin. Verify completed trick removal and the exact list item opened.
- On iOS and Android test setup skip, saving sports only, already-mounted tabs, a denied location request and offline retry. Check MTB in Trickipedia and surfing in Couch. Recheck Spots alongside [viewport work](https://github.com/wbaxterh/TrickBookFrontend/pull/31).
- Confirm the actual installed build and analytics coverage separately by OS. No new tracking is required for the pilot. Profile pictures and Homies acceptance have separate pending changes.
- Product owner: review weekly. In a five-rider pilot, aim for four to resume unaided within 15 seconds and explain how to change focus. Record mismatches, then check return practice on a second day. If the card misroutes people, revert the mobile change; there is no server migration.
