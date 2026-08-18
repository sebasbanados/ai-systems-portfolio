# Brain — Shared memory layer for teams and their agents

**Status:** in production, productised

## The problem

Every person and every AI agent started each session from zero. Nobody had access to what a colleague
had already worked out, or already gotten wrong. The same mistake got made twice by two people who
never knew the other had hit it.

## What it does

A shared memory layer with semantic retrieval. Work done with AI leaves a structured, recoverable
record: decisions, learnings, state changes. If I get something wrong today, the next person who
touches that problem does not repeat it. Individual sessions get smarter over time; more importantly,
the organisation does, rather than only the person who happened to hit the issue.

## Architecture

- **Storage:** Postgres with a vector extension. Memories carry type, importance, scope, tags,
  entities and confidence, not just text.
- **Embeddings server-side.** Generated inside the write and search functions rather than by the
  client. One model per instance, enforced: the functions reject externally supplied embeddings, so
  the vector space cannot be silently poisoned by a client using a different model.
- **Interface:** a remote MCP server with OAuth. Agents connect by authorising a URL. Nothing to
  install on the client.
- **Access:** multi-tenant by organisation scope, with a per-collaborator token stored hashed, never
  in plaintext, issued by the user from the app and shown once. Writes stay attributable.
- **Canon layer:** source-of-truth documents upsert by path and supersede the previous version
  instead of accumulating, so retrieval does not surface a corrected fact and its stale predecessor
  side by side.

## The reusable kit

The same design ships as an installable kit: templates, an onboarding runbook, a configuration
example, and a sync script that ingests a repository's canonical documents. There is a `LEARNINGS.md`
that accumulates the gotchas found during each installation, and a mandatory canary test before an
installation is considered done, because "the write returned 200" and "search can find it" are not
the same claim.

## Related decisions

- [ADR-0001: Managed Postgres only, drop the external embedder](../decisions/0001-postgres-only-drop-external-embedder.md)
