# Multi-tenant data isolation

When several organisations share one application, the question a client actually cares about is
simple: can another tenant ever see my data? My answer is to make the database enforce the boundary,
and then to distrust my own answer until a test has tried to break it.

## The rule

**Row-level security is the access boundary. Application code is not.**

Every table carries the tenant it belongs to, and Postgres policies decide which rows a session can
read or write. If an application bug asks for another tenant's data, the database returns zero rows.
A resource that belongs to someone else answers 404, not 403: confirming that something exists is
already a leak.

The service key, which bypasses these policies, is reserved for a short written list of side effects.
Each one is documented where it is used. An assistant that reads business data runs under the user's
own session and inherits the same policies, instead of opening a privileged path that would need its
own audit.

## What only shows up against a real database

These were all found by testing against a live database, after unit tests were green.

- **An insert that returns its row also passes through the read policy.** Creating something that
  does not yet satisfy the read condition fails with "permission denied" on a row that was, in fact,
  created.
- **An update the policy forbids does not raise an error.** It affects zero rows and returns
  success. Code that does not check the affected count will report a save that never happened.
- **The service role skips policies but not table grants.** On a project that does not auto-expose
  new tables, the grant has to be explicit.
- **An update policy without a column list lets any signed-in client write state columns directly.**
  A business rule that lives only inside a function the client is supposed to call protects nothing:
  the client can make the same write without the function. What held was a trigger that refuses the
  state change unless a transaction-local flag is set, which only the function sets.
- **A policy that calls a privileged function per row is the real bottleneck.** Evaluating
  membership once, as a subquery the planner resolves a single time, was roughly ten times cheaper
  than calling the function for every row.
- **An exposed schema with no policies is protected only by missing grants.** One future `GRANT`
  opens everything. Enable row-level security on every table, including the ones nothing can reach
  today.
- **Privileged functions are callable by the anonymous role unless that is revoked.** Audit who can
  execute each one, not only who can read each table.

## How it is verified

- A test suite signs in as a user of tenant A and attempts to read, update and delete tenant B's
  rows through every public path. The suite passes only when each attempt fails.
- Those tests run on every change, against a real database, not a mock.
- Sensitive identifiers never travel in URLs, where they end up in logs. Lookups that need them use
  a request body.
- Development and test environments hold synthetic data only.

## Why this matters more for sensitive data

For health records or data about minors, "we check permissions in the code" is a promise. A policy
in the database plus a failing-attack test is evidence. That difference is what I show a client
before go-live.
