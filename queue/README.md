# Queue

Task-tracking layer for this repo, per `methodology/queue-anatomy/`.

## Structure

- `INDEX.md` — navigation hub: waves, phases, epics, counts, known gaps.
- `RULES.md` — repo rules for humans and AI agents (dialogue gates, commit shape, branching, security).
- `SOURCES.md` — source-of-truth references backing decisions.
- `inventory.tsv` — flat task list with statuses.
- `W<N>-<slug>/` — waves, each holding `P<n>-<slug>/` phases and a `DECISIONS.md`.
- `epic-<NN>-<slug>/` — cross-cutting epics (created as needed).

Empty scaffold — fill in waves/phases/epics as the project is scoped. See
`methodology/queue-anatomy/anatomy.md` and `methodology/queue-anatomy/rules-template.md`
for how to populate this.
