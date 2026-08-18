# ADR-0002 — Keep the fast model on the tutoring chat

**System:** Lumia · **Status:** accepted · *written retrospectively*

## Context

A proposal was raised to restructure model usage in layers to reduce cost: a cheaper model for
interactions, a fast model for distillation, and a strong model reserved for higher-order analysis.
The cost pressure was real; the assistant is funded out of pocket and shared with other families for
free.

## Decision

**Do not downgrade the model on the student-facing chat.** Keep the fast mid-tier model there.

Keep the same fast model for memory distillation, which is a mechanical task.

Reserve a stronger model for a **periodic batch job** analysing anonymised patterns across students
to produce pedagogical insights, rather than for live interaction.

## Rationale

The quality of the tutoring *is* the product. Every other feature, points, streaks, the parent
dashboard, exists to get a child into a conversation that helps. Degrading that conversation to save
money is optimising the wrong variable.

The model in use is already inexpensive, so the realistic saving was small while the downside was a
worse hint at the exact moment a child is deciding whether they can do this. Risk exceeded reward.

The genuine unlock was placed elsewhere: a strong model running **occasionally, in batch**, over
anonymised cross-student patterns. Cheap precisely because it is not in the hot path, and it is what
would let the system get better at teaching rather than only better at remembering.

## Consequences

Per-interaction cost stays as it is. Cost control was moved to caching and routing on the flows that
are not the product itself.
