# Spec-driven development

I write the spec before the code, and I let two things guard it: an adversarial review of the spec
itself, and an eval suite that has to pass before anything touching model behaviour ships.

## The shape of a spec

Every project carries a small set of standing documents that do not change often:

- **`mission.md`** — what we are building, for whom, and the non-negotiable principles. This is the
  document I point at when someone proposes a feature that would technically work and still be wrong.
- **`tech-stack.md`** — the stack, the house patterns, and the constraints that are easy to forget
  and expensive to break. Shared database between environments, additive-only migrations, which
  resources are shared with other projects.
- **`roadmap.md`** — sequencing, so scope conversations happen against something written down.

Then one spec per feature, in its own folder, covering the problem, the intended behaviour, the data
model changes, and the acceptance criteria.

## What goes in `tech-stack.md` that people usually leave out

The most useful section is not the list of technologies. It is the list of constraints:

> The Supabase project is **shared** between five systems. This project lives in its own schema, but
> `auth.users` belongs to all of them: delete only by explicit ID list, never by date or pattern.
> Destructive project-level operations are prohibited. Migrations share history with the other
> systems, so prefix them clearly and do not assume the history is only ours.

That paragraph exists because the cost of someone not knowing it is a production incident in a
system they have never worked on.

## Splitting the work: server versus model

A house pattern I apply everywhere:

> **Anything that has to be counted or guaranteed is done by the server. Anything that needs judgment
> or warmth is done by the model.**

Point totals, streak logic, deduplication, risk detection thresholds: server. Tone, explanation,
choosing which hint to give next: model. This keeps the model out of the places where being
approximately right is the same as being wrong.

## Adversarial review of the spec

I am building a layer where two models attack the same draft spec in parallel, each looking for
assumptions that do not hold, edge cases the spec ignores, and alternative resolution paths. Their
challenges are reconciled into a single version that a human approves or rejects before any code is
written. The point is to move the hard argument from the pull request to the spec, where changing
your mind is still cheap.

## Evals as the gate

See [evals.md](evals.md). Short version: a golden dataset, a model-as-judge run, a retry to filter
noise, run **before** every prompt change. Real bugs become permanent cases.
