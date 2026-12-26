---
title: TrickBook 3.3 — physical device walkthrough
---

# Wes’s TrickBook 3.3 walkthrough

**iPhone: Sunday, December 27, 2026. Android: Monday or Tuesday, December 28–29.** Allow 15 minutes for the first ride and another 30–45 minutes for the detailed checks. Copy the checklist into Notes for each device. Mark each ID **Pass / Fail / Blocked**. A blocked check needs another run.

## Before opening the app

- [ ] **0. Build.** Record phone, OS, build number from TestFlight or Play testing, network and time. Use mobile `da50400` or a confirmed successor. iOS 3.3.0 build **1.0.29 is too old**. A newer number alone does not prove the fixes are included. If only the old build is available, collect baseline impressions only.
- [ ] **0a. Setup.** Use a disposable free rider A and a second consenting test rider B. Confirm the API environment: backend `4709efc` or later is needed for privacy, blocking, reports and account requests. Release builds default to production. Without confirmed test infrastructure, skip real reports, public posts, destructive requests and checkout. Use an ordinary public park, not a home address.

## First ride · 15 minutes

Try the task first without reading the hints: **“I have half an hour to ride. Find one trick, somewhere to practice and one useful tip. Can I pick up where I left off?”** Note the first place you hesitate and the time to your first useful result.

- [ ] **1. Start fresh.** Open from a closed state. Try a wrong password once, then sign in. Check the keyboard, Forgot password and Other sign-in options. On a new account choose a sport and goal. Expect one clear next action, no forced subscription and no repeated setup prompt over other screens.
- [ ] **2. Home.** Choose Learn tricks in Next Session. Change focus to spots, events and videos; follow each action and return. Check the sport matches, tabs stay stable, and there are no duplicate cards or empty headings.
- [ ] **3. TrickBook.** Search for a trick, filter by sport, open the detail and add it to a list. Log progress. Change tabs and reopen the list. Expect one saved entry with the right status.
- [ ] **4. Spots.** Open + before using location. No new OS prompt should interrupt you. Search or drop a pin, then move it quickly twice. Check the latest address wins. Tap the location arrow and deny access; map search and manual placement should still work. Exit without publishing. Save an existing park to a list and reopen it.
- [ ] **5. Ask Kaori.** Ask “What should I practice before a boardslide?” Decline AI sharing first. Expect the draft to remain with no reply. Allow on retry; expect one useful answer. Open history and return to the thread. Check the report flag and cancel.
- [ ] **6. Come back.** Lock the phone, return, force-close and reopen. Confirm sign-in, progress, spot list and chat survive. Tomorrow, reopen without instructions. Did Home give you a reason to ride again?

## Detailed review · 30–45 minutes

- [ ] **7. Discovery.** Open Events, Shops and Pros. Change sport, date and search; open a detail, save an event if offered and return. Check filters, dates and back navigation. Search gibberish for a genuine empty state.
- [ ] **8. Media.** Open The Couch → All Videos, search, play, pause, seek, rotate, interrupt playback and return. Check audio stops when expected. Open Feed, a post, comments and My Posts. Cancel a photo/video pick. In staging only, upload a short owned clip, edit it and remove it. Expect one post and no duplicate audio.
- [ ] **9. Profile.** Settings → Account → Edit Profile. Cancel the picker, then save a photo, long display name and sports. Check layout, relaunch and verify from B. Confirm Settings and Help show the installed version; open terms, privacy and contact links.
- [ ] **10. Trust.** Settings → Privacy. Turn off discovery and recent activity. Reopen after relaunch. From B, verify absence from Find Riders and hidden recent activity via an existing profile link. Public posts can remain visible. Restore the switches. Check notification settings persist; no invented inbox activity.
- [ ] **11. Homies.** Use A and B to request, accept and exchange one message. Check Requests, unread state, new chat and notification opening. Block B via the flag. Try both directions, including the existing conversation. Expect no new messages or requests. Unblock in Privacy. In staging only, submit a test report and verify it reached the reviewer.
- [ ] **12. Offline.** Enable airplane mode with Wi-Fi off. Open an uncached search in Trickipedia, All Videos, Events and Shops. Refresh Homies and Messages. Expect a useful error rather than an empty account. Restore network and retry without restarting. A failed save must never announce success.
- [ ] **13. Readability.** Switch light/dark/system and increase OS text size. Check Language selection, auth links, profile, Account and chat with keyboard open. Use VoiceOver or TalkBack to read back controls, selected options and flags. Check bottom controls, safe areas, one-handed taps and outdoor readability.
- [ ] **14. Kaori voice and 3D.** Deny microphone, then enable it in phone settings. Open the stage, speak once, interrupt and background the app. Expect text fallback, one reply, no crash, stuck microphone or overlapping speech. Check the flag on a reply.
- [ ] **15. Account.** With a disposable email account, test a wrong current password, then a valid change. Sign out; old password should fail and new one work. Sign into B: A’s chats, drafts and lists must not appear. Open deletion confirmation and cancel. Only on staging, request export and deletion last and verify fulfillment separately. A receipt means pending, not deleted.
- [ ] **16. Plus.** Account should show benefits without high-pressure prompts elsewhere. Without billing configuration, expect unavailable and mark purchase blocked. Only with isolated billing API/database and confirmed sandbox or Play license tester: check localized monthly price, renewal copy, terms, privacy, cancel sheet, test purchase, relaunch, restore and switch accounts. Expect Plus on A only and no second checkout for existing Stripe subscribers. Stop if a real charge is possible.

## Platform checks

- [ ] **iPhone, Dec 27.** Cancel and retry Apple and Google sign-in. Check swipe-back, notch, limited photo access, location permission, silent mode and audio interruption. Try opening a test push with the app closed. Capture the exact screen if a gesture strands you.
- [ ] **Android, Dec 28 or 29.** Run 1–16 again from Play internal testing. Cold-launch three times, recording time to a usable Home. Check system Back with keyboard, sheet and map; approximate location; photo picker; notification permission; and resume after switching through several apps. Record any freeze or “isn’t responding” message. Compare A’s saved progress with iPhone on the same backend.

## Send back results

One line per issue is enough. Crop private information from screenshots and avoid recording passwords or purchase details.

```text
Phone / OS / build / network / time:
Passed IDs:        Blocked IDs and why:
Failed ID → steps → expected → actual → repeats out of 3:
Screenshot or short recording:
First confusing moment:
What would bring me back for another ride?
What, if anything, felt worth paying for?
```

Stop the affected test and flag immediately for data loss, cross-account visibility, an unexpected charge, a false success, failed blocking or a repeatable crash. See the [release audit](./mobile-release-audit.md) for engineering follow-up.
