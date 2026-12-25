# work-speed

Make your jobs easy. An agent skill for fast, honest execution of small tasks.

"Sat-set" is Indonesian slang for getting something done in one clean motion:
fast, direct, no drama. This skill exists because agents love turning a
one-minute lookup into a ten-minute expedition — opening browsers to read
static pages, retrying the same failing form in silence, researching
adjacent topics nobody asked about, and then reporting "done" for something
that was only attempted.

## What it does

`work_speed` teaches the agent to:

- **Pick the fastest reliable route first** — memory and local files, then
  connector/API/CLI, then search or page fetch, and a live browser only
  when interaction or sign-in is truly needed.
- **Timebox by task size** — trivial tasks in about a minute, small checks
  get one approach for roughly 60–90 seconds before switching routes or
  reporting back.
- **Cap retries** — one retry for a failed format or form; a second
  identical failure means the route is wrong. An empty, silent result is
  reported as inconclusive, never rounded up to "safe" or "done".
- **Report blockers early** — what was tried, what happened, and the
  thirty-second manual alternative, instead of silent grinding.
- **Finish with short evidence** — the value and its source, the file that
  exists, the link that was created, or the exact reason it failed.
- **Slow down on purpose** for money moves, approvals, deletions, outward
  messages, and installing outside code: preview, one explicit
  confirmation, then a single clean execution.

## Install

Copy the skill folder into your custom-skills directory:

```text
skills/work_speed/  ->  ~/workspace/custom-skills/work_speed/
```

Then start a new conversation so the skill list refreshes.

## Layout

```text
skills/
  work_speed/
    SKILL.md     the skill itself
    skill.yaml   catalog metadata
examples/
  before-after.md
```

## License

MIT. See [LICENSE](LICENSE).
