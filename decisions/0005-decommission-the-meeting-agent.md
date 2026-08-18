# ADR-0005 — Decommission the meeting agent

**System:** Meeting Scribe · **Status:** accepted, executed · *written retrospectively*

## Context

A meeting intelligence agent was running in production: calendar monitoring, bots dispatched into
meetings, transcription, model enrichment into summaries with insights and action items, delivery to
Slack with internal/external routing. It ran on a hosted platform and depended on three external
vendors.

It worked. It was also one of the more impressive things I had built, which is precisely why it was
difficult to look at honestly.

## Decision

Shut it down. Cancel the vendor subscriptions, delete the hosting account, and replace it with a
local-first version.

## Rationale

Measured against actual usage rather than intended usage, the recurring cost was not justified. The
enrichment was genuinely useful; the expensive parts, hosted infrastructure and per-minute vendor
transcription, were not the parts creating the value.

The replacement keeps what earned its cost and removes what did not: local recording, local
transcription at zero model cost, a fast model for cleanup only, and the same triple delivery. The
local note is always written to disk even when every delivery fails, so a downstream outage cannot
lose the meeting.

## What the review also found

Auditing the rest of the stack in the same pass turned up a prospecting automation that had been
**broken for weeks** with an expired credential, running on a paid platform, plus an inbound webhook
with no traffic at all. Nobody had noticed because nobody was checking. Total recovered: roughly USD
50 a month, and more importantly, the removal of credentials that were sitting in services no longer
serving a purpose.

## Consequences

**Traded away.** Fully automatic capture for meetings I do not attend, which is what the dispatched
bots provided. Accepted: those meetings were rare, and the honest alternative was paying continuously
for a capability used occasionally.

**The general lesson,** now part of my [production runbook](../practices/production-runbook.md): an
automation nobody uses is not neutral. It costs money, holds credentials, and produces a false sense
that the problem is handled.
