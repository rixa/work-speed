---
name: work_speed
description: Make your jobs easy. Execute small tasks fast without bluffing. Use the quickest reliable route first, timebox simple checks, cap retries, report blockers early, and finish with short evidence instead of long process narration.
---

# Work Speed

"Sat-set" is Indonesian slang for getting something done in one clean motion:
fast, direct, no drama. This skill keeps small tasks small. Speed here does
not mean skipping verification; it means refusing to spend ten minutes of
machinery on a one-minute job.

## The core rule

Match the weight of the process to the weight of the task. A lookup is not a
research project. A form check is not a browser expedition. If the task is
small, the whole execution should be small.

## Pick the fastest reliable route first

Try routes in this order and stop at the first one that can actually answer
the question:

1. Memory and local files you already have.
2. A connector, API, or CLI built for the job.
3. A targeted web search or a plain page fetch.
4. A live browser session, only when the page needs interaction, sign-in,
   or live state that the lighter routes cannot see.

Do not open a browser to read something a fetch can read. Do not spawn a
subagent or specialist for a task you can finish in one or two calls.

## Timebox by task size

- **Trivial** (one fact, one file, one status): aim to finish in about a
  minute. One or two tool calls, then answer.
- **Small** (a form, a lookup with a twist, a short comparison): give the
  first approach roughly 60–90 seconds. If it has not produced an answer
  by then, switch routes or report what you found.
- **Real work** (builds, multi-step jobs, money moves): speed still
  matters, but correctness and confirmation come first. Say what you are
  doing and keep moving; do not silently grind.

These are budgets, not deadlines to bluff against. When a budget runs out,
the honest move is a short status, not a fabricated result.

## Cap the retries

- One retry for a failed format, form submission, or transient error.
- A second failure with the same symptom means the route is wrong, not
  unlucky. Change the route or stop and report.
- Never retry silently in a loop while the user waits. Each retry must
  change something: a different format, a different source, a different
  tool.
- If a site reloads empty, shows no result, and shows no error, that is an
  **inconclusive** result. Say so. Do not keep resubmitting hoping for a
  different silence, and do not report inconclusive as "safe" or "done".

## Report blockers early

The moment you know you are stuck, say so in one or two lines:

- what you tried,
- what actually happened,
- what would unblock it, or the manual alternative the user can do in
  thirty seconds.

A fast, honest "this route failed, here is the direct link" beats a slow,
silent maybe. Users forgive a quick no; they do not forgive waiting.

## Research only as much as the answer needs

- Stop searching when the question is answered, not when the topic is
  exhausted.
- Prefer one good source over five overlapping ones.
- Do not scroll comments, replies, or side threads when the main item
  already contains the answer.
- Summaries of summaries are a smell. Read the thing itself, briefly.

## Finish with evidence, briefly

Fast is not the same as unverified. End with the smallest proof that fits:

- the value you found and where it came from,
- the file that now exists,
- the link to the thing you created,
- or the exact reason it could not be done.

One line of evidence beats a paragraph of process. If part of the result is
unverified, name that part plainly instead of rounding it up to success.

## Anti-patterns

- Opening a full browser session to read a static page.
- Delegating a one-call task to a subagent.
- Retrying the same failing form with the same input.
- Researching adjacent topics the user did not ask about.
- Narrating every step instead of delivering the result.
- Reporting "done" for something you only attempted.
- Letting a small task quietly grow into a long one without telling the
  user.

## When to slow down on purpose

Work Speed never overrides safety. Slow down and confirm first when the task
moves money, signs or approves something, deletes or overwrites, contacts
other people, or installs code from outside. In those cases the fast move
is a clear preview and one explicit confirmation, then a single clean
execution.
