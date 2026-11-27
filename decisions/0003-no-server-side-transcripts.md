# ADR-0003 — Do not persist student conversations

**System:** Lumia · **Status:** amended by [ADR-0006](0006-keep-conversations-four-days.md) on
30 October 2026 · *written retrospectively*

> **What still holds and what changed.** The parent never sees a conversation. That part is
> unchanged and remains non-negotiable. The other half of this decision, that nothing is stored on
> the server, stopped being true on 30 October 2026: the text of a session is now kept for four days
> so the assistant can resume it, then deleted. The record below is left as it was written, because
> it describes the decision as it stood. ADR-0006 explains the change.

## Context

Parents are the ones who install the assistant, set the reward catalogue and approve redemptions.
The obvious product instinct is to show them the conversations: it is the most reassuring artefact a
worried parent could receive, and the easiest thing to build, since the data is already flowing
through the server.

## Decision

Conversations are **not persisted server-side** and are **never shown to the parent**. The parent
dashboard shows **signals, not content**: minutes worked, topics covered, quiz results, streak,
level. What the child worked on, never what the child said.

When memory was later added so the assistant could pick up on what a student had struggled with,
distillation was constrained by explicit rules: academic and pedagogical content only, never
personal, emotional or family material, with the parent able to delete any stored memory.

## Rationale

A child who knows the transcript goes to their parent stops writing "I don't understand any of this".
The value of the assistant depends on the student being willing to admit confusion, which depends on
the conversation being theirs.

The parent's legitimate need is to know whether their child is working and where they are struggling.
That need is fully served by signals. The transcript would only serve reassurance, at the cost of the
thing that makes the product work.

## Consequences

**Traded away.** A visible feature that would help sell to parents, and the ability to debug a bad
interaction by reading it after the fact.

**Follow-on cost.** Since transcripts live only on the device, they had to be isolated per user
there. An early bug had them under a single global key, so two accounts on the same phone could see
each other's history. Server-side data was correctly isolated; the local store was not. Found in
testing, fixed by namespacing every key by user id with a one-time cleanup of the old keys. The
decision to keep data on the device does not remove the obligation to isolate it.
