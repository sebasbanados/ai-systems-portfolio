# ADR-0004 — Provenance as a first-class property, with a human promotion gate

**System:** design system infrastructure consumed by AI agents · **Status:** accepted

## Context

The product is infrastructure that a client's own AI coding agents call to generate interface code.
The value proposition is consistency: the same intent produces the same result across designers,
developers and agents. But a generative system will happily invent a component that looks right and
is not part of the canonical set, and the agent calling it has no way to tell the difference.

If invented output is indistinguishable from verified output, the consistency being sold quietly
stops being true, and nobody finds out until it is embedded across a codebase.

## Decision

Make **provenance** a first-class property of every component. A component is either:

- **canon** — verified, part of the official set, or
- **generated** — produced by a model under rules.

A single resolution path is the **only** way to grant canon status. Anything invented is stamped
provisional, held in quarantine, and can only enter the canonical set through an explicit **human
promotion gate**.

## Rationale

Determinism is preferred over inference wherever the two compete. This is the mechanism that makes
that preference enforceable rather than aspirational.

It also produces the audit trail that enterprise and regulated buyers ask for early: for any given
component, it is answerable whether a machine or a person put it there, and who approved it.

## Consequences

**Gained.** The consistency guarantee is structurally protected rather than dependent on model
behaviour. Auditability comes for free.

**Traded away.** Throughput. Generated components do not flow straight into the canonical set, so
there is a human in a path that could otherwise be fully automatic. That cost is accepted: the
alternative is a system whose central promise degrades invisibly.
