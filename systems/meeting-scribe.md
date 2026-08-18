# Meeting Scribe — local-first meeting capture

**Status:** in production · **replaced** a vendor-heavy predecessor I built and shut down

## What came first

I built a meeting intelligence agent that watched the calendar, dispatched bots into meetings,
transcribed them, enriched the transcript into a summary with insights and action items, and
delivered it to Slack with routing (internal meetings to the team channel, external ones to me
directly). It ran on a hosted platform and stitched together three external vendors.

It worked. Measured against actual usage, it cost considerably more than it returned.

## What replaced it

- Recording happens locally on the machine, capturing both system audio and microphone.
- Transcription runs locally with a local speech model, at zero model cost.
- A fast model does the cleanup and structuring, which is the only step where paying for a model
  earns its keep.
- Delivery is triple: a message to Slack with internal/external routing, a memory written to the
  [Brain](brain.md), and an activity entry against the matching account in the operations platform.
- **The note is always written to disk locally, even if every delivery fails.** The capture is the
  product; the deliveries are conveniences.

## Why it is in this portfolio

Not because the architecture is clever. Because deciding to kill your own working system is the part
of maintenance nobody puts in a portfolio. In the same review I decommissioned the hosting account,
cancelled the vendor subscriptions and shut down a hosted automation platform that had been quietly
broken for weeks, recovering around USD 50 a month in the process.

An automation nobody uses is not neutral: it costs money, holds credentials, and creates a false
sense that the problem is handled.

## Related decisions

- [ADR-0005: Decommission the meeting agent](../decisions/0005-decommission-the-meeting-agent.md)
