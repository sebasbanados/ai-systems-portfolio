# Model consumption governance

**Status:** completed audit, routing criteria now standing practice

## What I did

Inventoried every point in the organisation where we call a model over an API: **17 call sites across
8 workflows**. The result went into a living map document and a tracking board with **14 prioritised
findings**, each with an owner and a state, so the portfolio could be managed rather than admired.

## What came out of it

**Routing per task.** Not every call deserves the same model. The internal copilot moved to a fast,
cheap model behind its own environment variable, separate from the variable used by a benchmark job
so the two could diverge. Client-facing document generation stayed on the stronger model, because
that is where output quality is the product. The criterion is per task, not per organisation.

**A finding that invalidated our own prior recommendation.** We had previously recommended enabling
prompt caching everywhere. Measuring it showed that caching has a **minimum token threshold that
varies by model**, and below that threshold the cache directive is **silently ignored**, no error, no
warning. Most of our prefixes did not qualify. The recommendation was wrong and had to be withdrawn.

**An honest conclusion.** Total spend turned out to be small. That meant the ceiling on savings was
low and the team's effort was better spent generating demand than shaving cents off inference. The
audit's most valuable output was the recommendation to stop working on the audit's own subject.

## Why this is governance

Governance of AI is usually discussed as ethics and data protection, and those matter. But in
practice it also means: knowing which model is running where, knowing what each flow costs, being
able to change that routing from configuration rather than a deploy, and being willing to report a
result that makes your own project look unnecessary.
