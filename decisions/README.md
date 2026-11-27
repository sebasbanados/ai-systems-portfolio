# Architecture Decision Records

One file per decision: the context, the decision, and what was traded away.

**These were written retrospectively.** The systems below were built before I kept formal ADRs, so
these records were reconstructed from project logs, commit history and the decision notes I keep as I
work. They document decisions that were genuinely made and reasoning that was genuinely applied, but
they were not written before the fact. Where a system *was* built spec-first, the specs are the
original ones and this is stated on that system's page.

I am stating this because the whole point of an ADR is to be trustworthy about how a decision
happened.

| # | Decision | System |
|---|---|---|
| [0001](0001-postgres-only-drop-external-embedder.md) | Managed Postgres only, drop the external embedder | Brain |
| [0002](0002-model-choice-for-the-tutor.md) | Keep the fast model on the tutoring chat | Lumia |
| [0003](0003-no-server-side-transcripts.md) | Do not persist student conversations (amended by 0006) | Lumia |
| [0004](0004-provenance-and-a-human-promotion-gate.md) | Provenance as a first-class property, with a human promotion gate | Design system infrastructure |
| [0005](0005-decommission-the-meeting-agent.md) | Decommission the meeting agent | Meeting Scribe |
| [0006](0006-keep-conversations-four-days.md) | Keep a student's conversation for four days, to resume it | Lumia |

ADR-0006 is the exception to the note above: it summarises a record written when the decision was
made.
