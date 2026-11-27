# AI Systems — Portfolio

Sebastián Bañados · Santiago, Chile · [linkedin.com/in/sebasbanados](https://www.linkedin.com/in/sebasbanados)

This repository documents AI systems I have designed, built and operated over the last three years:
what problem each one solves, how it is put together, the decisions behind it, and how it is kept
alive in production.

**Why documentation and not source code.** Most of the implementation lives in private repositories:
client work I do not own, a commercial product, and one system used daily by my son and his
classmates. What I can share openly is the part that usually matters more when someone is deciding
whether to work with me: the reasoning, the architecture, the trade-offs and the operational
discipline. If you need to see code, I can grant read access to a specific private repository or
walk through it live.

## What is here

| Section | Contents |
|---|---|
| [`systems/`](systems/) | One document per system: problem, architecture, what it runs on, current state |
| [`decisions/`](decisions/) | Architecture Decision Records: what was decided, why, and what was traded away |
| [`practices/`](practices/) | How I work: spec-driven development, evals, tenant isolation, client engagements, production runbooks |

Versión en español: [README.es.md](README.es.md).

## Systems

- **[Lumia](systems/lumia.md)** — Socratic tutoring assistant. In production, used by a pilot class.
  Spec-driven, with an eval suite that gates every prompt change.
- **[Brain](systems/brain.md)** — Shared memory layer with semantic retrieval, exposed to AI agents
  over MCP. Multi-tenant, scoped access per collaborator.
- **[Meeting Scribe](systems/meeting-scribe.md)** — Local-first meeting capture. The replacement for
  a vendor-heavy agent I built, measured and shut down.
- **[Model consumption governance](systems/model-governance.md)** — Inventory of every API call point
  across the organisation, routing criteria per task, and what the numbers actually said.
- **[Terce OE](systems/terce-oe.md)** — Payroll operations platform, in production for Terce. Email
  requests become reviewed tasks and load into Buk. Row-level security as the only access boundary,
  700+ automated tests.
- **[Maqgo](systems/maqgo.md)** — Heavy machinery rental marketplace. An inherited application I
  audited before real money went through it. Server-side pricing, payout state machine, idempotent
  checkout.

## Working with clients

- **[Multi-tenant data isolation](practices/multi-tenant-security.md)** — How one application serves
  several organisations without one seeing another's data, and what only testing against a real
  database reveals.
- **[Running a fixed-scope build](practices/client-engagement.md)** — Signed spec first, milestones
  you can watch working, what I ask of the client, and who owns the result.

## A note on honesty

The decision records in [`decisions/`](decisions/) were written retrospectively, from project logs
and commit history, for systems that were built before I kept formal ADRs. They document decisions
that were genuinely made and the reasoning that was genuinely applied. They are not reconstructions
of a process I did not follow. Where a system was built spec-first, the specs are the real ones and
that is stated on the system's page.
