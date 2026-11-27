# Lumia — Socratic tutoring assistant

**Status:** in production, piloted by a full class · **Built spec-first**, specs and eval suite are real

## The problem

My son was struggling at school and I did not always have the hours to sit with him. The obvious
solution, an assistant that answers homework questions, teaches nothing: it moves the thinking from
the child to the machine. So the constraint came first and everything else was designed around it.

## The core constraint

Lumia never gives the answer. It gives hints, asks the next question, and lets the student arrive on
their own. Errors are treated as the first step of learning, never penalised. That promise lives
entirely in the prompt, which is exactly why it needs a gate (see below).

## Architecture

- **Front:** Next.js 15 (App Router) + React 19, installable PWA, mobile first. KaTeX for formulas
  and a maths visualisation library for graphs and number lines.
- **Back:** Next API routes on serverless. No servers to run.
- **Data:** Postgres, own schema inside a shared project, per-user isolation.
- **Model:** Claude Haiku with prompt caching, model configurable by environment variable.
- **Signals:** the model emits invisible markers in its output (quiz passed, quiz failed, behaviour
  flags) which the server strips before display and turns into state. The student never sees them.

## The pattern that keeps it honest

> Anything that must be counted or guaranteed is handled by the server. Anything that needs judgment
> or warmth is handled by the model.

Points, streaks, quiz deduplication, calendar logic and the risk safety-net are server-side. Tone,
hint selection and explanation are the model's. This matters because the reward economy is real
money to a family: a model that miscounts points is not a charming quirk.

## Privacy as a design constraint, not a policy page

A parent never sees a conversation. The parent dashboard shows **signals, not content**: minutes
worked, topics covered, quiz results, streak. It never shows what the child said. When memory was
added so the assistant could pick up where a student struggled, distillation was given explicit
rules restricting it to academic content and excluding anything personal or emotional.

This was a deliberate trade. A product that showed parents the transcripts would be easier to sell
and would destroy the child's willingness to admit they do not understand something.

For most of the product's life, conversations were not stored on the server at all. Since October
2026 the text of a session is kept for four days so the assistant can resume where the student left
off, and then deleted. Turns that carry a risk signal are never stored, and the parent still sees
none of it. See [ADR-0006](../decisions/0006-keep-conversations-four-days.md).

An early bug proved the point: chat history was keyed globally in browser storage instead of per
user, so two accounts on the same device could see each other's history. Server-side data was
correctly isolated; the local transcript was not. Found in testing, fixed by namespacing every key
by user id, with a one-time cleanup of the old keys.

## Curriculum accuracy

Rather than trusting the model's general knowledge of a national curriculum, the syllabus was
verified: teachers' actual topics cross-checked against the official national curriculum by a
parallel sweep of agents, consolidated into per-subject reference documents that are injected into
the cached prompt. The sweep surfaced that the school teaches some units a year ahead of the official
standard, which is the kind of detail that makes an assistant either credible or useless to a
student the week before a test.

## Evals

A golden dataset with a model-as-judge run and an anti-noise retry, executed before every prompt
change. Real production bugs are converted into permanent cases. See
[practices/evals.md](../practices/evals.md).

## Where it is now

Started for one child, now used by families in his class, with a parent dashboard, per-family reward
catalogues, a shared class calendar of upcoming assessments, and a pedagogical view showing pass
rates by topic in aggregate, so it is possible to see where the *teaching* is failing and not only
the student. The school reviewed it and invited me to present it at their technology event.

## Related decisions

- [ADR-0002: Keep the fast model on the tutoring chat](../decisions/0002-model-choice-for-the-tutor.md)
- [ADR-0003: Do not persist student conversations](../decisions/0003-no-server-side-transcripts.md)
- [ADR-0006: Keep a student's conversation for four days, to resume it](../decisions/0006-keep-conversations-four-days.md)
