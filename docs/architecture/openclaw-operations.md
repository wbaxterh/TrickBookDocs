---
sidebar_position: 8
---

# OpenClaw Operations and Agent Workflow

OpenClaw is TrickBook's primary data-research, scraping, enrichment, verification, and social-engagement system. It runs scheduled jobs, browser automation, local scripts, API workflows, and human-in-the-loop tasks.

## Working Model

```mermaid
flowchart LR
    Wes[Wes] <--> Discord[TrickBook Discord]
    Discord <--> Squid[Squid / OpenClaw]
    Squid --> Research[Research and scraping]
    Squid --> Data[Data enrichment and verification]
    Squid --> Social[Social engagement]
    Squid --> Cron[Scheduled agent jobs]
    Wes <--> Claude[Claude Code sessions]
    Squid --> Docs[TrickBookDocs]
    Claude --> Docs
    Squid --> Issues[GitHub Issues]
    Claude --> Issues
    Docs --> Reconcile[Shared source of truth]
    Issues --> Reconcile
```

### Squid and Discord

The TrickBook Discord server is the collaborative operations surface. Squid is the OpenClaw bot used to request research, scraping, enrichment, audits, implementation planning, and operational work.

The current primary reasoning model for this setup is GPT-5.6. OpenClaw adds durable browser control, code and filesystem access, scheduled jobs, messaging, research, media handling, and repeatable workflows.

### Claude Code and Reconciliation

Wes also uses Claude Code sessions. OpenClaw and Claude Code may work on the same product at different times, so chat history alone is not an acceptable handoff mechanism.

The reconciliation contract:

1. Product and architecture decisions are written to TrickBookDocs.
2. Concrete bugs, gaps, and implementation units are written as GitHub Issues.
3. Code changes reference an issue or documented feature when practical.
4. Conflicting assumptions are documented or raised as issues rather than silently resolved inside one session.

TrickBookDocs is the shared product and technical source of truth. GitHub Issues are the execution queue.

## OpenClaw Capabilities

- Multi-source web research and attribution
- Browser automation for sites without practical APIs
- Structured API and feed ingestion
- Extraction, normalization, geocoding, and deduplication
- Image discovery, visual review, curation, and broken-media audits
- Production enrichment and verification
- Full-page and carousel rendering checks
- Scheduled isolated agent runs
- Discord, Telegram, and supported platform messaging
- Social discovery, commenting, reply handling, and engagement logs
- Git and GitHub issue/PR workflows
- Local and remote scripts, server checks, and deployments
- Repeatable skills and operating procedures

External publishing, outreach, and public messaging remain subject to human authorization and platform-specific safety rules.

## Scheduled Jobs

OpenClaw supports cron expressions and fixed intervals. Jobs can run in isolated sessions or deliver system events into the main session. Each stores status, duration, error counts, and next execution.

The December 29, 2026 audit found 19 enabled TrickBook automations before the research expansion. Count active jobs from the scheduler, not archived configuration files. A saved checkpoint can outlive the job that produced it.

| Job family | Typical cadence | Purpose |
|---|---|---|
| Instagram engagement | Morning, midday, evening | Engage major and emerging skate/snow accounts |
| Instagram comment replies | Daily | Inspect replies, prevent duplicates, score responses, and log |
| Instagram discovery | Daily and weekly | Find shops, skateparks and creators for marketing review |
| Weekly growth review | Weekly | Summarize progress and set a target |
| Spot inventory and editorial | Hourly and daily | Research parks, locations and source links |
| Event inventory | Daily and weekly | Check resorts, local calendars, cancellations and artwork |
| Film dispatcher | Twice daily | Select a sport queue, check rights and retain unresolved leads |
| Shops and tricks | Weekly batches | Resolve duplicates, fill gaps and check rendering |
| Historical research | Two passes per topic per week | Queue El Toro evidence, careers and crew, and official final results for review |

### Reading a run report

Look for a summary in the relevant TrickBook Discord channel. The scheduler records completion separately from message delivery. A local check runs every five minutes while the operator is signed in. It gives delivery 90 seconds to settle, then checks for finished TrickBook runs without a confirmed scheduler announcement. It sends a short receipt with the job name, status, duration and run number. A separate announcement about a published event can accompany a receipt.

An `ok` receipt means the job finished. It does not prove that a record went live or an Instagram comment was posted. Check the job checkpoint and the destination before retrying. When delivery fails, retry the receipt rather than repeating the original action. A missed start has no completion receipt, so compare expected and actual start times after an outage.

### Research limits

Research runs inspect up to four public pages and save at most two candidates. Defer the run if the system drive has less than 25 GiB free or available memory is below 2 GiB. Keep the source, review date, attribution and unresolved conflicts with each claim. An editor must resolve identities and verify evidence before import. [El Toro review cues](../features/ai-companions/knowledge-sources.md) are starting points, not verified landings.

### After a gateway outage

Check the last event-loop samples, restart history and startup phase timestamps. On December 29, the gateway stopped responding while copying plugin files. State upgrade work accounted for about 24 minutes of the subsequent cold start. A running process or an open port alone does not establish recovery. Confirm the scheduler answers, Discord connects and a test receipt arrives before declaring the incident resolved.

## Cron Job Design Standard

Every durable TrickBook job documents:

- Unique name and owner
- Purpose and expected output
- Schedule and timezone
- Isolated or main-session execution
- Sources and required credentials
- Allowed external actions
- Idempotency and duplicate prevention
- Timeout, retry, and checkpoint behavior
- Delivery destination
- Success metric and failure alert
- Pause, replay, and retirement process

Secrets, tokens, private targets, and channel identifiers must not be committed to documentation.

## Events Application

OpenClaw is the primary ingestion and research operator for Events while stable partner connectors are developed.

Initial workflows:

- Scheduled checks of approved organizer calendars
- Raw snapshots and change detection
- Sport and discipline classification
- Geocoding and Spot links
- Duplicate candidate detection
- Cancellation, postponement, registration, and stream-state checks
- Admin review queues
- Coverage reports by sport, geography, and level

Browser scraping is a bridge and fallback. Licensed APIs, partner feeds, iCalendar, RSS, JSON, and schema.org data are preferred.

## Operating Boundaries

- OpenClaw is the primary data scraper and social media engager.
- TrickBookDocs records durable decisions and capabilities.
- GitHub Issues track implementation and reconciliation work.
- Claude Code and OpenClaw can both implement work, but private session context is not project state.
- Public data retains source provenance and respects access, display, attribution, and retention terms.
- Automated engagement avoids duplicate comments and uses the approved TrickBook voice.
- Production mutations require validation and an audit trail.

## Handoff Checklist

1. Update the relevant feature or architecture page.
2. Create or update the GitHub Issue.
3. Link affected repositories and files.
4. Record decisions, unresolved questions, validation, and deployment state.
5. Never store secrets or personal data in docs or issues.

