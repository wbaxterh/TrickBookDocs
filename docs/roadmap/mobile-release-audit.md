---
title: Mobile release audit — December 2026
---

# TrickBook mobile QA · 26 December 2026

## iOS TestFlight 3.4.0 (1.0.31) · `e791114` · December 28

Apple confirmed **Complete** and assigned the build to the internal Testers group (one invite). This is not public App Review approval. The signed IPA reports Xcode 27.1 and iOS SDK 27.1. Mobile validation passed 63 tests and the production-readiness scan. Verify the install on device and test purchases and restoration before public submission.

Apple rejected 3.3.0 (1.0.30) during processing with 90186 and 90062 because 3.3.0 was already approved. EAS upload success alone does not establish TestFlight availability. Check Apple Build Uploads after each submission. Keep `IOS_LAST_APPROVED_VERSION` or the floor in `scripts/ios-release-check.cjs` current when a version is approved. The EAS pre-install check requires a higher marketing version and SDK 27 or newer.

## Android and previous iOS candidate 3.3.0 · `d07ebce`

**December 27 production handoff:** EC2 `master` at `64f96ed` (PR 120); Amplify main `c648deb` (PR 185, job 377 succeeded). Verified live health, reviewer logins, privacy save/read/restore, notifications, messages and billing sync. Both reviewer accounts remained free. RevenueCat production-only webhook enabled: dashboard test HTTP 200, unauthenticated probe 401. No actual store transaction exercised. Check failed webhook deliveries, subscription mismatches and overdue account requests after rollout.

EAS has both production public RevenueCat SDK keys. [Android 20 internal draft](https://expo.dev/accounts/wbaxterh/projects/TrickBook/submissions/67514f6a-7dcb-4ffe-9c56-603193f5b99b) uploaded. No production rollout. Separate reviewer accounts created and login verified. Use store-only credential fields.

Play location declaration saved to Publishing overview; send for review after final checks. New store description saved as draft. Existing IARC questionnaire completed May 8. Reassess interaction and purchase disclosures. Data safety currently includes both location types and points to Settings for deletion. Confirm purchase history handling and switch to `/delete-account` only once live.

The [deletion request page](https://thetrickbook.com/delete-account) and updated privacy policy are live. Android 20 uploaded to internal testing as a draft. AAB signing metadata and billing permission present; all 68 checked 64-bit libraries passed ELF alignment. Still verify 16 KB installation and runtime, Google product setup, production and sandbox isolation, reviewer access to Plus, restoration and renewals before store submission.

### What's New · draft for both stores

Plan your next session from Home. Find nearby spots, watch full-length films and see upcoming events. Explore tricks based on the sports you ride and your TrickLists, or set a different level for each sport in Edit Profile. We’ve also improved profile photos, sign-in options and how you recover when a connection drops.

### Reviewer instructions · verify on the signed candidate

Select “I already have an account” and enter the supplied store-specific email and password. Open TrickBook → Trickipedia for tutorials. Use Spots to search or place a pin manually without location permission. The flag on a rider profile opens reporting and blocking. From Home, open the settings gear → Account for deletion requests, TrickBook Plus and Restore purchases. Plus is optional; test with the store sandbox. Confirm the localized monthly price and renewal text are visible before taking the subscription review screenshot.

**Physical review:** [December 27–29 device walkthrough](./physical-device-walkthrough.md). Mobile `da50400` supersedes `be04f94` below. Add Spot now asks for location on demand and keeps manual pin placement available. Follow-up fixes cover stale pin addresses, retry states, selected-setting contrast, registration, back-button labels and the Xcode pod deployment floor. Verify on signed devices before closing the findings.

## Fix sweep — release still on hold

Support, deletion, export and moderation use `admin@thetrickbook.com`. Review alerts default to this inbox when mail credentials are configured. Check any `RIDER_REVIEW_EMAIL` override before deployment. Verify Google Workspace delivery from the old support alias separately. Monitor undelivered alerts and the oldest unhandled request.

Pull `feat/plus-store-billing` in each repo: mobile `be04f94`, backend `4709efc`, website `d411dc5`. These changes are on feature branches. The audit below describes the earlier candidate.

- Password changes now verify the current password, invalidate pending reset links and wait for a confirmed write. Existing sessions are not automatically revoked. Profile edits include the photo and Homies fixes. Discovery and profile activity switches persist on the server. Removed nonfunctional spot and list toggles; existing public posts and direct links remain visible.
- Riders can block contacts, unblock in Privacy, and report profiles, messages, posts, comments and AI responses. Contact controls cover homie requests, DM routes and socket membership/typing. Retest public feed interactions, existing groups, and blocked contacts on two signed-in devices. Verify content filtering and staff response before release.
- Account deletion and export initiate manual review. Configure server-only `RIDER_REVIEW_EMAIL` and the existing mail transport. Assign a reviewer for `account_requests` and `safety_reports` even if email fails. Confirm mailbox delivery, verify identity, fulfill and record outcomes. Use a disposable account to verify erasure across media, databases, credentials and providers. Do not treat the legacy delete route alone as complete erasure. Publish and check `/delete-account` and the revised privacy policy before updating Play.
- AI chat sends prompt for session permission. Confirm all audio and third-party processing paths before release. Upload prompts for community rules. Login routes to provider options, the mock inbox redirects to notification settings, Home hides empty rails and the sport invitation stays on Home. Profile, safe area, support links, app versions, contrast and several offline states were revised.
- Checks: mobile validation passed (60 tests); backend 367 passed, six existing Homies TODO cases; iOS and Android Metro exports and Next production build passed. Expo web export encountered native map imports; use the separate Next website. No post-fix physical device, store sandbox or production verification yet. Repeat the matrix below in staging. Monitor privacy save failures, oldest unhandled report, blocked contact attempts, ANRs and restoration failures.

## Original audit

**Hold submission.** The yellow brand, restrained navigation and clear welcome actions feel like TrickBook. The weak point is trust: several polished controls give the impression that a change has been saved when nothing has happened on the server.

Candidate: `feat/plus-store-billing` at `38e44c2` (configured 3.3.0). This does not include the separate profile photo / Homies worktree. Debug clients: iPhone 16 Pro simulator (18.5), Pixel 4 emulator (API 33, ARM64). No production account or purchase was used for this sweep. The test harness invoked the app's login action against local synthetic identity/profile responses, then injected HTTP 503 for other local API calls. Expo Router navigation with synthetic detail IDs exercises rendering and failure states, not tap-by-tap reachability, real data or mutations. Timing-sensitive captures are inconclusive when a previous screen or system prompt remains visible.

## Release blockers

| Severity | Reproduction and evidence | Required retest |
|---|---|---|
| Critical | Settings → Account → Change Password. `app/profile/change-password.tsx:42–48` uses a one-second timer and announces success without calling an API. | Require reauthentication and server confirmation. Test wrong current password, offline, old credential rejected, new credential accepted. |
| Critical | Settings → Account → Delete Account. The final handler at `app/profile/account.tsx:32–34` is empty. `Download My Data` at line 102 is a placeholder. | Complete deletion with a disposable account, verify associated data removal, token revocation and subscription guidance. Confirm the Play deletion URL works outside the app. `/delete-account` returned 404; this was a candidate URL, not a verified Play declaration. Provide a working export path consistent with the policy. |
| Critical | Settings → Privacy. Four switches start enabled in local state (`app/profile/privacy.tsx:19–23`); no server persistence. Blocked Users at line 90 does nothing. | Turn off discovery, activity, spots and lists; verify from a second account, direct links and after reinstall. Roll back failed saves visibly. |
| Critical | Social safety: no wired block action located for people/DMs. `src/lib/api/feed.ts:476` defines reportPost but no mobile use found. Spot photo reporting is separate. | Provide report and block from content, profiles and conversations. Verify abuse filtering, accepted rules before posting, moderation queue, timely response, support contact and blocking across accounts. |
| High | Kaori chat and companion: no in-app AI response reporting flow identified. | Flag a specific answer without leaving the app, verify moderation receipt and test unsafe-output handling. Inventory voice, text and location recipients; obtain explicit permission before sharing personal data with third-party AI if applicable. |
| High | Public policy says spots use city-level location only. `app/(tabs)/spots/add.tsx:124–131` uses device coordinates and reverse geocoding. The policy also promises deletion and export. | Trace what leaves the device, storage and retention for location, media, conversations, SDKs and purchases. Reconcile actual behavior with policy, App Privacy and Data safety before signing declarations. |
| High | Account shows subscriptions unavailable with billing unconfigured. This is correct fallback behavior, but cannot support review of a subscription. | Use an isolated API/database and real store test accounts. Exercise purchase, cancel sheet, restore, renewal, grace, expiry, refund, account switch and existing Stripe subscriber. Validate pricing, management, privacy, terms and cross-device access. |

## Other defects

- **High:** Welcome and email login present the same Google action, but `app/(auth)/login.tsx:57,209` shows Coming Soon. Use the working provider flow consistently and verify Apple and Google cancellation, linked identities and recovery on signed builds.
- **High:** Profile edits announce success after only saving device state (`app/profile/edit.tsx:185–193`, `src/lib/stores/authStore.ts:285–291`). Reconcile the photo branch; test update, reload, second-device view and failed upload.
- **High:** `/notifications` renders invented activity (`app/notifications.tsx:13,98`); distinct from notification preferences. Use real events or a truthful empty state and verify push destinations.
- **Medium:** Forgot password uses yellow `#FCF150` on white (1.18:1 vs 4.5:1 normal text). Use dark text for links and reserve yellow for filled actions with dark labels. Audit icon-only back buttons with VoiceOver and TalkBack, 44 pt / 48 dp targets, increased text and dark theme.
- **Low:** Settings hardcodes 2.0.0 (`app/profile/settings.tsx:131`) while `app.config.js:22` and the built iOS plist say 3.3.0. Read installed version and build for support.

## Screen coverage — 47 route files

These are observations, not passes. Direct routes can bypass the navigation a rider normally takes. Android often showed the previous route during transition. The system location prompt obscured the second half of the sweep, especially on Android. Repeat the affected screens from normal navigation, waiting for a unique visible heading on each.

| Area | What was visible | Still needed |
|---|---|---|
| Welcome, login, register | Welcome and registration shell on both, login clearer on iOS. Brand and primary button stand out. Recovery and sign-up links fade into white. | Complete onboarding, reset and provider logins, keyboard, errors, terms and relaunch. |
| Home | iOS showed four clear choices, but empty film and event headings. The sport invitation appeared below the tabs and followed the rider into Settings and other tasks on both platforms. | Limit invitation to Home. Retest personalized cards and second-session return on both. |
| Profile, Edit, Settings, Account, password, privacy | Profile header, stats and actions collapsed into a narrow left-aligned stack on both. Check `className` styling on this route. Edit captured mid-transition. iOS Account clearly showed unavailable billing. Privacy and password forms rendered on both. | Verify layout after reload and fixes above. Confirm Account path from Home with reviewer credentials. |
| Language, theme, support, notification preferences, notification inbox | Language observed on iOS. Theme, support and preference error visible on both. Support also displays stale version. Inbox has cramped rows and mock activity. | Test translated copy, theme persistence, support links, push opt-out and cold-open routing. |
| Trickipedia, trick, trick list | Directory offers retry. Detail and list obscured. | Search by sport, add a trick, log a landing, reopen and verify saved progress. |
| Spots, add, spot detail, list | Map shell and Add Spot prompt. iOS list partially visible. | Denied and approximate location, manual pin, filters, list cap and restored access. |
| Events, shops, riders, pros and their detail pages | Events and riders signal load failure on iOS. Shops shows no results during outage. Pros and details inconclusive. | Use valid records, verify search, saves, maps, external links and back. |
| Homies, conversations, new chat, public profile, homie detail, DM | On iOS an outage looked like no friends or messages; details and thread obscured. Android inconclusive. | Distinguish offline from empty, test requests, delivery and abuse controls with two accounts. |
| Kaori, bot chat, companion stage | Kaori capture blank during transition; bot chat obscured. No verified voice or stage session. | Test consent, history isolation, quota, refusal, microphone denial and interruption. |
| Media, explore, my posts, upload, edit, post, collection, video | iOS media and explore showed empty catalog on outage. My Posts visible on both. Upload and details obscured; iOS video showed not found after denial. | Verify playback, audio interruption, ownership, upload retry, collection and moderation with seeded media. |
| Unknown route | iOS Page Not Found text overlaps the status bar. | Respect safe area and verify Go Home signed out and signed in. |

After the location prompt, Android displayed manual pin placement; the queued destinations were not verified. iOS displayed the expected physical-device notice for Kaori's 3D stage. These are not full feature passes.

Release owner: repeat on TestFlight and Play internal testing before submission. Track confirmed save failures, ANRs, failed restores, blocked-contact regressions and second-session return. Require zero false success messages and zero cross-account disclosures in the retest.

## Build and policy evidence

- **Google Play → App content: Location permissions declaration due January 28, 2027.** Policy status separately showed no issues. Add Spot sends latitude and longitude for reverse geocoding in a query string and posts the chosen coordinates on save (`app/(tabs)/spots/add.tsx:122–131,371–383`, `src/lib/api/spots.ts:266–271,527–531`). Distinguish device position from the submitted pin. Confirm precision, log redaction, downstream processors, retention and an approximate/denied-permission path before declaring the use. No declaration submitted.
- TypeScript passed. Jest: 59 tests in 13 suites passed. Biome failed: two formatting errors (`app/kaori.tsx`, `src/lib/storeBilling.ts`), 254 warnings and five informational diagnostics. Run `npm run validate` on the integrated release commit.
- Android debug APK: target 36 and billing permission present. All 34 inspected arm64 libraries had ELF LOAD alignment of at least 16 KB. Still verify packaging, all ABIs and execution on a 16 KB device with the signed Play build. Input timeout recorded in MainActivity while several system services also hung on a 2 GB emulator. Relaunched with 4 GB. Recheck low-memory physical devices before attributing to release code.
- iOS simulator SDK 18.5 is not submission evidence. Verify the distribution archive uses the required iOS 26+ SDK. Privacy manifests present in debug; inspect aggregate report and required-reason APIs in archive. Check unused Always location strings, permission denial, account access for reviewers, age ratings, child safety applicability, tracking disclosures and media rights.
- [Apple review guidelines](https://developer.apple.com/app-store/review/guidelines/) §§1.2, 2.1, 3.1, 4.8 and 5.1; [SDK requirements](https://developer.apple.com/news/upcoming-requirements/). Play: [deletion](https://support.google.com/googleplay/android-developer/answer/13327111), [UGC](https://support.google.com/googleplay/android-developer/answer/9876937), [AI](https://support.google.com/googleplay/android-developer/answer/13985936), [target API](https://support.google.com/googleplay/android-developer/answer/11926878), [page sizes](https://developer.android.com/guide/practices/page-sizes). [Public privacy policy](https://thetrickbook.com/privacy-policy) and [terms](https://thetrickbook.com/terms-conditions) returned HTTP 200. Store declarations and production behavior remain unverified.
