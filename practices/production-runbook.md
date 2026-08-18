# Running automations in production

A workflow that ships is not finished. This is the checklist I hold my own builds to.

## Before it goes live

- **What outcome should this create?** Written down, in business terms, before choosing tools. If
  this cannot be answered, the build does not start.
- **What happens when it fails?** Every automation has a failure mode that is worse than not running
  at all. Identify it first. Prefer designs that degrade instead of breaking: the local note is
  always written to disk even when every downstream delivery fails.
- **Credentials and permissions.** No shared privileged keys. Scoped tokens per collaborator, stored
  hashed, never in plaintext. Where an assistant reads business data, it runs under the user's own
  session and inherits existing row-level permissions instead of opening a new privileged path that
  would have to be audited separately.
- **Idempotency and deduplication.** Anything triggered on a schedule or a webhook will run twice
  eventually. Design for it rather than apologising for it later.

## While it runs

- **Alerting on silence, not just on errors.** A workflow that stops firing is harder to notice than
  one that throws.
- **Cost per flow, measured.** Model spend attributed to the workflow that causes it, not to a single
  line item. See [model governance](../systems/model-governance.md).
- **Documented assumptions.** The README states what the automation assumes about its inputs. Most
  production breakage is an assumption that stopped being true.

## Knowing when to retire one

The hardest part of maintenance is deciding that something should stop existing. I built a meeting
intelligence agent that worked: it watched the calendar, sent bots into meetings, transcribed and
delivered summaries with action items. Measured against real usage, the cost did not justify it. I
shut it down, cancelled the vendors, and replaced it with a local-first version at zero model cost.

An automation nobody uses is not neutral. It costs money, it holds credentials, and it produces a
false sense that the problem is handled.
