# Evals

Prompts are not code you can unit test by asserting on a return value, but they are also not
something you can safely change by feel. The compromise I run in production:

## The loop

1. **Golden dataset.** A set of representative inputs with the behaviour that should result. Cases
   come from two places: scenarios I care about, and real bugs. Every genuine failure in production
   is converted into a case so it can never quietly come back.
2. **Judge run.** Each output is evaluated by a model against the expected behaviour, with a
   retry pass to filter out noise from the judge itself rather than trusting a single verdict.
3. **The gate.** `npm run evals` runs **before** any change to the prompt. If the suite regresses,
   the change does not ship.
4. **Report.** Each run writes a report that can be diffed against the previous one, so it is
   visible not just whether the suite passed but which cases moved.

## Why this matters more than it looks

The system this runs on is a tutoring assistant whose core promise is that it never gives the answer,
only hints. That promise is enforced entirely in the prompt. Without a gate, a well-intentioned
tweak to make explanations clearer can quietly turn it into a homework-answering machine, and the
first person to find out would be a child who stops learning.

The eval suite is the difference between a prompt being a product feature and a prompt being a
liability.
