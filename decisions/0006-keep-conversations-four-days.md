# ADR-0006 — Keep a student's conversation for four days, to resume it

**System:** Lumia · **Status:** accepted, in production since 30 October 2026 · *summarised from the
project's own decision record, which was written when the decision was made*

## Context

[ADR-0003](0003-no-server-side-transcripts.md) set two rules: a parent never sees a conversation,
and conversations are not stored on the server. The second rule had a cost. The only copy of a
session lived on the student's device. The server kept short academic notes about what a student
found hard, but not the thread of the last session, so the assistant could not resume it.

## Decision

The text of a session is stored on the server for **four days, for one purpose: resuming it**.

- One record per student per day.
- Each record carries an expiry four days out, and a nightly job deletes what has expired.
- Turns that carry a risk signal are never stored.
- The record is never visible to the parent. ADR-0003 holds in full on that point.
- When a student opens a session, a low-cost model condenses the previous one into a short note of
  at most 400 characters. The greeting receives that note as "where you left off". The assistant
  does not replay the conversation.

## How it shipped

Behind a single switch. The same switch changes the privacy page, the "how it works" page, the home
page and the FAQ. The published promise and the behaviour cannot drift apart, because one setting
controls both.

## Rationale

The promise that mattered to a student was never "nothing is stored". It was "this is not shown to
your parent". Keeping the first promise absolute was making the assistant worse at its job without
protecting anything the student cared about.

The retention is short and has a single use on purpose. Nothing in the design reads a stored
conversation for any reason other than writing that short note.

## Consequences

**Traded away.** The simplest and strongest privacy claim the product had: that the server holds no
conversations at all. The claim it makes now is narrower and has more conditions, and it is the true
one.

**New obligations.** A purge job that has to run every night, an expiry on every record, and a rule
that excludes risk-flagged turns before anything is written. Each of these is a place where the
promise can fail silently, so each needs its own check.

**What this record corrects.** Until this file was added, this repository still described the older
rule as current. A decision record that outlives its decision is worse than no record.
