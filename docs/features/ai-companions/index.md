---
sidebar_position: 5
title: AI Companions
---

# AI Companions

Status: **Backend intelligence Phases 1–3 live in production** · Last updated: 2026-09-10

TrickBook's AI Companions are riders, not chatbots. They chat with real personality, act on your TrickBook data through tool calls, and — as of July 2026 — **exist as full 3D characters who talk to you out loud and physically demonstrate tricks with their bodies**.

This is the hub for the companions documentation. The deep-dives below were written from a full code audit of the mobile app, the web app, and the backend (2026-07-12).

:::tip[This section]
[**Mobile App Surfaces**](/docs/features/ai-companions/mobile-app) — roster, widget, bot chat, rich cards, voice stack · [**Web App Surfaces**](/docs/features/ai-companions/web-app) — the Kaori Live 3D stage, DMs, parity matrix · [**Animation System**](/docs/features/ai-companions/animation-system) — rider fundamentals, trick timelines, speech-synced choreography, scaling audit · [**The Board Model**](/docs/features/ai-companions/board-model) — how the board is generated and where per-design boards fit · [**Motion Capture Pipeline**](/docs/features/ai-companions/motion-pipeline) — how we'll learn real trick movements from video · [**RAG & Internal Tools**](/docs/features/ai-companions/rag-and-tools) — the knowledge/tool architecture today and the plan to make companions truly smart
:::

:::tip[Related pages]
Technical architecture: [**Kaori AI Architecture**](/docs/architecture/kaori) · Path to users: [**Companions Launch Audit**](/docs/roadmap/companions-launch) · Business model: [**Monetization: Paywall & Tokens**](/docs/roadmap/monetization)

Implementation record: [**Companion Intelligence Progress**](/docs/roadmap/companions-intelligence-progress) — shipped platform tools, Atlas RAG, relationship graph, multi-companion foundation, and remaining work
:::

## Kaori 🏔️ — the flagship companion

[Kaori Coach](/docs/features/ai-companions/kaori-coach) describes the practice planner preview, evidence requirements for footage review and the roadmap for competition planning.

- **Character:** Japanese snowboarder (homage to SSX's Kaori Nishidake) — 18, from Sapporo, youngest rider on the SSX circuit
- **Personality:** corpus-mined rider register — dry, understated, short replies, no cheerleader energy. Praise is one specific line ("that back lip was clean"). Trained against a banned-poser-vocabulary list mined from core snowboard media.
- **Brain:** Gemini Flash via OpenRouter with a 14-tool calling loop, Atlas retrieval, and graph traversal (TB-Backend `kaori-ai-response.js` + `kaori-tools.js`)
- **Memory:** unified across every surface — web DMs, mobile chat, and 3D-stage voice conversations merge into one chronological history, plus a relationship profile (stranger → bestie) that grows with interaction count
- **Voice:** ElevenLabs streamed through [Kith](https://github.com/wbaxterh/kith) (our own OSS voice runtime), gapless sentence-by-sentence playback

### The 3D Companion Stage (mobile)

Merged to `v2-rebuild` in PR #4 (2026-07-08). An interactive VRM stage where Kaori:

- **Renders in full 3D** — VRM avatar via three.js + react-three-fiber + expo-gl, orbit/pinch camera, physical devices only (simulators can't run the shaders; a fallback card explains)
- **Talks live** — speak to her with the mic (on-device STT), she answers in her ElevenLabs voice with mouth-sync, gestures, and emotion expressions; barge-in supported
- **Demonstrates tricks with her body** — speech-synced choreography: say "show me a frontside 360" and she explains it while physically performing it, her own sentences cueing the wind-up, pop, and landing. Built on a reusable rider-motion vocabulary (`riderFundamentals.ts`) + a per-trick timeline registry (`trickAnimations.ts`). Full details: [Animation System](/docs/features/ai-companions/animation-system).
- **Keeps the chat** — translucent chat overlay on the stage, same brain and history as regular chat

Entry points: the cube icon in Kaori's chat header and the Companion widget on Home. Details: [Mobile App Surfaces](/docs/features/ai-companions/mobile-app).

### The Kaori Live stage (web)

`thetrickbook.com/kaori-live` is a **full 3D VRM stage in the browser** (raw three.js, MToon materials intact, stylized snowy-mountain environment) with live voice: browser speech recognition in, Kith/ElevenLabs audio out. It shares the idle/gesture motion language with mobile but has **no board and no trick demos** — those are mobile-only today. It also has no nav entry point; it's reachable only by direct URL. Details: [Web App Surfaces](/docs/features/ai-companions/web-app).

## What Can Kaori Do? (the shipped tool registry)

The 14 tools actually live in production (`kaori-tools.js`):

| Tool | What it does |
|------|--------------|
| `search_spots` | Find approved skateparks / resorts / breaks — "any parks near Brooklyn?" |
| `search_trickipedia` | Look up tricks by name — "how do I do a backside 180?" |
| `search_films` | Search TrickBook films by title, rider, producer, sport, or year |
| `recommend_next_trick` | Recommend a next trick from user progress and TrickBook progression data |
| `films_featuring_trick` | Traverse the graph from a trick to films that feature it |
| `tricks_at_spot` | Find evidenced tricks performed at a TrickBook spot |
| `similar_tricks` | Find related tricks using progression and catalog signals |
| `learning_path` | Build an ordered progression path toward a target trick |
| `get_user_tricklists` | Read the user's real lists with resolved trick names |
| `create_tricklist` | Create a list in the user's account (flagged `createdBy: 'kaori'`) |
| `add_trick_to_list` | Add a trickipedia trick to one of the user's lists |
| `update_trick_status` | Mark a trick Complete / To Do |
| `lookup_boardsport_knowledge` | Curated static knowledge (magazines, events, culture per sport) |
| `remember_user_info` | Persist name / sports / facts to the relationship profile |

Spot submission (`create_spot_draft`) and rich-card sharing (`share_content`) were **planned but are not shipped** — see the [original tool-calling plan](/docs/roadmap/ai-companion-tools) vs. what landed. The mobile app already ships the rich-card renderer for when the backend starts sending them ([details](/docs/features/ai-companions/mobile-app#rich-content-cards)).

## Safety & Guardrails

What's actually enforced in code today:

- **No deletion tools** — create and read only
- **Ownership checks** — Kaori can only touch lists/tricks belonging to the requesting user
- **Approved spots only** — `search_spots` filters to `approvalStatus: 'approved'` and instructs the model to disclose when a suggestion isn't in TrickBook
- **Audit trail** — AI-created content flagged `createdBy: 'kaori'`
- **Loop caps** — max 3 tool iterations and 400 output tokens per reply
- **Stage prompt gating** — the trick-demo prompt only activates for live stage sessions (`x-kith-session` header), so normal chat stays normal

Kaori enforces per-account and per-device rate limits and [text and voice allowances](/docs/features/trickbook-plus). Voice-token wallets and voice WebSocket authentication remain open in the [launch audit](/docs/roadmap/companions-launch).

## The Vision

Companions are TrickBook's differentiator: a coach in your pocket for every action sport, with a body, a voice, and a memory. Two capability tracks make them genuinely smart rather than chat-deep:

1. **Knowledge (RAG)** — Atlas Vector Search now retrieves Trickipedia, films, spots, and events with lexical fallback, source metadata, and deep links. See [RAG & Internal Tools](/docs/features/ai-companions/rag-and-tools).
2. **Action and relationships** — 14 tools now cover platform search, tricklists, progression recommendations, and graph traversal. Rich cards and the remaining write/read actions are next. See the [implementation record](/docs/roadmap/companions-intelligence-progress).

And one embodiment track:

3. **Demonstration** — companions that can *show* every trick of their sport. The procedural foundation shipped; the scaling plan (motion capture → `.vrma` clip library layered over the procedural fundamentals) is in [Motion Capture Pipeline](/docs/features/ai-companions/motion-pipeline).

### Monetization — sample for free, tokens for voice

Free users get a daily Kaori voice allowance. Plus users get a monthly allowance. Unlocking a full companion roster and spending voice tokens are proposals in the [monetization roadmap](/docs/roadmap/monetization).

### Unlockables — boards, outfits, environments

- **Boards** — deck designs and snowboard graphics as unlockable props (easiest, most on-brand — see [The Board Model](/docs/features/ai-companions/board-model) for the technical path)
- **Outfit colorways → full outfits** — texture swaps first, complete alternate VRMs later
- **Per-sport environments** — Kaori belongs in a **snowy environment**, Tony in a street/park scene, the surf companion on water
- Unlocks come from **both** usage (streaks, tricks landed, XP) and payment tiers

### Roster — skateboarding and snowboarding first

| Companion | Sport | Status |
|-----------|-------|--------|
| **Kaori** 🏔️ | Snowboard | ✅ Live (chat + voice + 3D stage) |
| **Tony** 🛹 | Skateboard | 📋 Next — largest user segment, deepest Trickipedia coverage |
| **Rico** 🏄 | Surf | 📋 Later (after skate + snow are strong) |
| **Max** 🚲 | BMX | 📋 Backlog |
| **Zoe** ⛷️ | Ski | 📋 Backlog |

### Stance-aware coaching

One of the first profile questions for boardsports users will be **regular or goofy** — it changes which direction a frontside rotation goes, which foot leads, and how a companion coaches every trick. Choreography currently assumes regular ([why that matters](/docs/features/ai-companions/animation-system#whats-hardcoded)); stance-awareness is a prerequisite for coaching goofy riders correctly.

## Implementation Status

| Feature | Status |
|---------|--------|
| Chat with personality + 14 shipped tools | ✅ Live |
| Rider persona (corpus-mined register) | ✅ Live (prod 2026-07-09) |
| Unified cross-surface memory + relationship profile | ✅ Live (prod 2026-07-09) |
| Live voice pipeline (Kith + ElevenLabs) | ✅ Live (prod 2026-07-09) |
| Web Kaori Live (3D VRM stage + voice) | ✅ Live (hidden — no nav entry) |
| 3D companion stage (mobile) | ✅ Merged — awaiting new EAS build |
| Speech-synced trick demos (FS360) | ✅ Merged — awaiting new EAS build |
| Mobile rich-content card renderer | ✅ Shipped — dormant (backend never sends `richContent` yet) |
| Voice-endpoint auth + usage metering | 🟡 Partial: usage metering live 2026-09-30 ([TrickBook Plus](/docs/features/trickbook-plus)); signed Kith admission tickets still unbuilt, see [launch audit](/docs/roadmap/companions-launch) |
| Atlas RAG over Trickipedia, films, spots, and events | ✅ Live (prod 2026-09-10) |
| Trick/film/spot/rider relationship graph + traversal tools | ✅ Live (prod 2026-09-10) |
| Registry-driven multi-companion backend | ✅ Live; Kaori registered, next persona pending |
| Expanded action tools and rich response cards | 📋 Next — [remaining work](/docs/roadmap/companions-intelligence-progress#what-remains) |
| Mocap-driven trick clip library | 📋 Planned — [pipeline](/docs/features/ai-companions/motion-pipeline) |
| Paywall / free-sample gating | 🟡 Partial: daily text and voice allowances plus the web upgrade prompt are live; roster gating planned, see [monetization](/docs/roadmap/monetization) |
| Snowy stage environment · board/outfit unlocks | 📋 Planned |
| Tony (skateboard companion) | 📋 Planned |
| Regular/goofy stance onboarding | 📋 Planned |
