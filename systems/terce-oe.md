# Terce OE — Payroll operations platform

**Status:** in production for Terce since August 2026

## The problem

Terce is a Chilean payroll outsourcing firm. It runs its clients' monthly payroll from shared
mailboxes. Requests arrive as free-text email: a bonus for one worker, an advance for another, a
correction to last month. Consultants read each message, work out what it means, and key it into
the payroll system. The work is repetitive, deadline-bound, and an error lands in someone's salary.

## What it does

The platform reads the mailbox, extracts the payroll items each message contains, and presents them
to a consultant as structured tasks per client. A person reviews and approves. Approved items are
loaded into Buk, the payroll system, through its API.

The model proposes; a person decides. Nothing reaches a payslip without a human approval.

## Architecture

- **Front and back:** a web application on serverless hosting, with a managed Postgres database,
  authentication and row-level security.
- **Access:** row-level security is the only access boundary. Resources that belong to someone else
  answer 404. See [multi-tenant-security.md](../practices/multi-tenant-security.md).
- **Validation:** input is validated inside the service layer, not in the route handler, so every
  caller gets the same checks.
- **Privileged key:** used for three bounded side effects, each documented where it happens.
- **Extraction:** a language model with prompt caching turns email text into structured items, gated
  by an eval suite.
- **Integration:** the Buk API, with granular permissions per API key.

## Personal data handled on purpose

A worker's national ID is returned only by the single-task endpoint, never in list responses. The
worker search sends its query in a request body, so neither a name nor an ID ever appears in a URL
or in an access log.

## What testing against reality found

The mail ingestion was first run against a real mailbox with 608 automated tests passing. It worked
on the first attempt and still exposed two defects that none of those tests could see. Both became
permanent cases. The suite has since grown past 700 tests, with lint and type checks required on
every change.

The lesson I keep from it: a green suite describes the cases I thought of. The first contact with
real input describes the ones I did not.

## Where it is now

In production on Terce's own domain. The product is being reframed from "payment items" to the
consultant's full monthly task list per client and module, following Terce's own operating playbook.
