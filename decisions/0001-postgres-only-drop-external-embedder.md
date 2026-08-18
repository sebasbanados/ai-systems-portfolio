# ADR-0001 — Managed Postgres only, drop the external embedder

**System:** Brain · **Status:** accepted, in production · *written retrospectively*

## Context

The first version of the memory layer generated embeddings in a separate service running on a hosted
platform, with the client also holding an embedding library. Three moving parts had to agree on the
same model and the same vector dimensions. They did not always agree, and one of the first real write
failures was exactly that: the client posted to an API shape that the server had already moved past,
and writes failed silently from the caller's point of view.

Distribution was also a problem: the connector was an installable package, which meant every user had
an install step and a version that could drift.

## Decision

1. Generate embeddings **server-side**, inside the write and search functions, using the managed
   database platform's own inference. No external embedding service, no embedding library on the
   client.
2. Enforce one model per instance: the functions **reject externally supplied embeddings**.
3. Replace the installable connector with a **remote MCP server with OAuth**. The user authorises a
   URL. Nothing to install.
4. Collapse the stack to managed database plus hosting plus source control. Two vendors.

## Consequences

**Gained.** One place where vector space is defined, so it cannot be silently poisoned by a client
running a different model. No separate service to keep alive or pay for. Onboarding a new user went
from an install to authorising a URL.

**Traded away.** Model choice is now constrained to what the platform offers. The chosen model is
English-centric while most of our content is Spanish, which was accepted as a known risk with a
planned quality spot-check in the first week of the pilot, on the reasoning that re-embedding is
cheap while the dataset is small. Fixing it later would get expensive; the risk was taken knowingly
and with an exit.
