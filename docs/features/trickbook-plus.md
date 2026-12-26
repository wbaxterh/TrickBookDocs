---
title: TrickBook Plus
---

# TrickBook Plus and Free-Tier Limits

**Status:** Live<br />
**Price:** $10 per month through Stripe Checkout, web only<br />
**Allowance snapshot:** October 5, 2026

This page describes the monetization that exists today: one subscription, three kinds of free-tier limit, and the surfaces that show them. The companion paywall and voice-token model that extends it is a roadmap item: [Monetization: Paywall & Tokens](/docs/roadmap/monetization).

## What a rider gets

| | Free | Plus |
|---|---|---|
| Named spot lists | 3 | unlimited |
| Spots per list | 5 | unlimited |
| Total saved spots | 15 | unlimited |
| Kaori text replies | 20 per day | 250 per day |
| Kaori voice replies | 5 per day | 200 per month |
| Kaori burst limit | 6 per minute per account, 10 per device | 12 per minute per account, 20 per device |
| Verified badge on profile | no | yes |
| Price | $0 | $10 per month |

The default "Saved Spots" bucket does not count toward the list limit. Above the per-user allowances sits one global safety budget of 5,000 Kaori text replies per day across all users (`KAORI_DAILY_TEXT_BUDGET`).

## How entitlement is decided

`users.subscription` in MongoDB is the single source of truth. `hasPremiumAccess()` in `middleware/subscription.js` returns true when `plan` is `premium` and `status` is `active` or `canceled`, so a canceled subscription keeps access until the paid period ends. Admins can set `subscription.adminOverride` to `free` or `premium` to test either tier. Every surface reads the server; none of them trust client-side store state.

## Where limits are enforced

| Limit | Enforced in | Response when exceeded |
|---|---|---|
| Spot lists and spots | `middleware/subscription.js` on `POST /api/spotlists` and `POST /api/spotlists/:id/spots` | `403` with `limit`, `current`, and `upgradeRequired: true` |
| Kaori text | `services/kaoriUsage.js`, called from the bot-chat route (mobile) and the DM route (web) | `402` with `code: ALLOWANCE_EXHAUSTED`, `resetsAt`, and `upgradeRequired: true` for free users |
| Kaori voice | same service, `consumeVoice()` | the text reply still returns; the reply is not spoken and the usage payload reports `remaining: 0` |
| Kaori bursts | same service, per account and per device | `429` with `code: RATE_LIMITED` or `DEVICE_RATE_LIMITED` and `retryAfter: 60` |

Kaori metering shipped to production on September 30, 2026 (TB-Backend #68). It takes a single-generation lease per user and reserves the allowance atomically before generating, so a retry or a second tab cannot double-spend, and it refunds the reservation when generation fails. Usage is readable at `GET /api/companion/kaori/usage` (text and voice: used, limit, remaining, reset time) and `GET /api/spotlists/usage` (counts, limits, `isPremium`).

## Surfaces

| Surface | Current behavior |
|---|---|
| Web settings (`/settings`) | Plan card, usage meters for lists and total spots, "Upgrade Now - $10/month" into Stripe Checkout, cancel and reactivate for Plus members |
| Web Kaori widget | Shows text and voice balances. When the daily text allowance is spent it shows "Upgrade to TrickBook Plus for a larger daily allowance", and it disables the voice control when the voice allowance is spent |
| Mobile account screen | Shows Free Plan or TrickBook Plus and a premium badge on the profile. The "Upgrade - $10/month" and "Manage Subscription" buttons are placeholders: there is no in-app purchase path, and no limit or upgrade UI when Kaori allowances run out |

## Quiet launch and pricing

Keep the US $10 monthly price aligned with web for the pilot. This is a starting price, not a measured willingness to pay. Make Plus discoverable in Account without an onboarding paywall or Home promotion. Keep the free progression loop intact. Later, explain the specific benefit when a rider reaches a real limit, such as saving spot 16.

Review weekly: of riders logging a first session, how many log another on a different day within 14 days? Ask returning riders what they used on their last ride. Track limit encounters, purchase starts, verified subscriptions and first renewals separately. If returning riders want the benefits but cite price, consider a $6.99 test for new subscribers and compare net revenue after store fees and coaching costs per eligible rider. No price experiment is active.

## Native billing pilot — configuration pending

The `feat/plus-store-billing` branches add a monthly store subscription in mobile Account. Purchases stay unavailable without both store configuration and the verification API. Stripe continues to bill website subscribers. Native billing requires new builds, not an OTA update.

Store handoff (2026-12-26): both native debug builds passed. No sandbox purchase or store release yet.

1. Apple: TrickBook Plus group and `com.thetrickbook.trickbook.plus.monthly` are drafted at US $10/month. The Paid Apps Agreement, bank account and listed tax forms show **Active**. All 175 territories selected and review notes saved. Verify the reviewer path in the release build, add a review screenshot and submit the first subscription with a new app version. RevenueCat's product-status check needs a separate App Store Connect API key; do not replace the valid In-App Purchase key.
2. Google: upload a signed billing-enabled AAB to internal testing to unlock subscription creation. Create `trickbook_plus` with an auto-renewing `monthly` base plan. Both apps use `com.thetrickbook.trickbook`. Confirm storefront prices before activation. The app displays the actual localized price.
3. RevenueCat: Apple IAP credentials are valid, but product status says **Could not check**. The Apple product is linked to `plus` and `default` → `$rc_monthly`. Verified **Keep with original App User ID** after saving. Add Play service-account credentials to the registered Android app, link `trickbook_plus:monthly` to the same entitlement and package, verify the current offering on device and configure store server notifications. Track successful restores and check for cross-account access in sandbox.
4. Set server-only `REVENUECAT_SECRET_KEY` (v1 subscriber API) and `REVENUECAT_WEBHOOK_SECRET` (random, at least 24 characters). Configure RevenueCat webhook `https://api.thetrickbook.com/api/mobile-billing/webhook` for all purchase lifecycle events, with Authorization `Bearer YOUR_WEBHOOK_SECRET`. Enable `REVENUECAT_SANDBOX=1` only on an isolated non-production API and database. The server refreshes store state using the account's random alias, never a device-supplied plan. It writes `subscription.mobile` without replacing Stripe fields.
5. Set only public SDK keys `EXPO_PUBLIC_REVENUECAT_IOS_KEY` and `EXPO_PUBLIC_REVENUECAT_ANDROID_KEY` in the corresponding Expo builds. Deploy the billing API and web settings support before distributing clients. Test purchase, restore, cancel, renewal, refund, account switch and existing Stripe access with Apple sandbox and Play license testers. Use the staging API for sandbox tests. Monitor store-confirmed purchases without account activation and duplicate-provider reports.

## Stripe lifecycle

Checkout activation was fixed on October 6. The API verifies webhook signatures against the raw request body and handles duplicate deliveries. On return from Stripe, the website checks `GET /api/payments/verify-session`. `POST /api/payments/reconcile` restores access for payments missed during the outage. The API reads the paid period end from the first subscription item, falling back to the subscription field for older Stripe responses (TB-Backend #83).

- `POST /api/payments/create-checkout-session` creates or reuses the Stripe customer, then opens a subscription Checkout session for `STRIPE_PREMIUM_PRICE_ID`, falling back to an inline $10/month "TrickBook Plus" price when the id is unset. `STRIPE_PREMIUM_YEARLY_PRICE_ID` exists in the environment but nothing reads it.
- `GET /api/payments/subscription`, `POST /api/payments/cancel-subscription`, `POST /api/payments/reactivate-subscription`, and `POST /api/payments/admin/toggle-subscription`.
- `POST /api/payments/webhook` handles `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.payment_succeeded`, and `invoice.payment_failed`, writing `subscription.plan`, `status`, `stripeSubscriptionId`, `currentPeriodEnd`, and `lastPaymentDate` with dotted `$set` paths.
- If `STRIPE_SECRET_KEY` is unset the server logs a warning and the payment routes are disabled.

## Analytics

The web widget emits `kaori_paywall_viewed` and `kaori_upgrade_clicked`. The wider funnel vocabulary (`paywall_viewed`, `checkout_started`, `trial_started`) is specified in [Retention and LTV](/docs/roadmap/retention-ltv) and is not instrumented yet.

## Not built yet

- Mobile purchases (RevenueCat or StoreKit) and any mobile upgrade or limit UI.
- Voice tokens, wallets, top-up packs, `usage_events`, and companion roster gating from the roadmap.
- Yearly billing: the price id is configured, nothing uses it.
- Signed Kith admission tickets for the voice endpoint.

## Related Documentation

- [Monetization: Paywall & Tokens](/docs/roadmap/monetization)
- [Backend API](/docs/backend/api-endpoints)
- [Database](/docs/backend/database)
- [Data Flow](/docs/architecture/data-flow)
- [AI Companions](/docs/features/ai-companions)
