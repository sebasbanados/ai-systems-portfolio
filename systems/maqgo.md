# Maqgo — Heavy machinery rental marketplace

**Status:** in production, preparing a pilot with companies in Santiago

## The problem

Maqgo is a marketplace for renting heavy machinery by the hour in Chile: a customer requests a
machine, a provider accepts, the customer pays by card, the provider is paid out later. I did not
build the first version. I was brought in to audit the existing application before real customers
and real money went through it.

## What the audit was for

The application looked finished. I audited it against the code rather than against the existing
audit documents, and organised the work around one question: where is each amount decided?

In a marketplace, every figure a customer pays or a provider receives needs a single owner. The work
that followed gave that ownership to the server and made the path of the money traceable from the
request to the payout.

## The rules it follows now

- **The server is the law.** Every chargeable amount is computed server-side from stored data. If
  the interface shows a breakdown, the server repeats the same sum and rejects a mismatch.
- **One function owns the payout record.** The backend creates it when the customer is charged, and
  it moves through a defined set of states. It never moves backwards once approved.
- **Prices live inside a range.** A provider sets the rate for each machine, always within the
  minimum and maximum an administrator defines per machine type and capacity. There are no generic
  fallback prices.
- **Checkout is idempotent.** A retry or a double submission never charges twice, and a transient
  failure never blocks a later attempt.
- **The health endpoint reports the deployed commit**, so "is the change live?" has a factual
  answer.

## Architecture

- **Front:** a React progressive web app built with Vite, hosted on Vercel.
- **Back:** a FastAPI service with MongoDB, on Railway behind an edge proxy.
- **Payments:** card payments through Transbank.
- **Quality:** unit guardrails, browser tests and a quality gate on every change.

## Why it is in this portfolio

Most of this repository is about building. This system is about inheriting: reading someone else's
code, deciding what matters most, and working in the order that risk dictates. The rules it
left me with, especially that anything counted or charged is decided by the server, are the same
ones I apply to any system with a till.
