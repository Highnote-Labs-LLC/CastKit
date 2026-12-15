# CastKit

Guidance for agents working in this repo.

## Docs and the highnotelabs-product skill

The documentation and the `highnotelabs-product` skill live in **Highnote-Labs-LLC/highnotelabs-docs**: `docs/` for people, `skills/highnotelabs-product/` for agents. The old Notion pages are a frozen archive: don't edit them.

- **Read the skill before working here.** On Scott's Mac mini it is at `~/.claude/skills/highnotelabs-product`. Anywhere else, clone highnotelabs-docs and start at `skills/highnotelabs-product/SKILL.md`.
- **Update the docs and the skill with every change that ships.** If your PR adds, renames, removes or changes something they describe (a screen, setting, feature, server capability, synced field, background task, widget, intent, extension, permission, build setting, CI workflow, release track or rule), open a docs PR in highnotelabs-docs as part of the same work. Link each PR from the other. The work isn't done until the docs PR is open. A feature built on Apple and Android gets one docs PR that covers both.
- Follow highnotelabs-docs' own `CLAUDE.md`: a small edit in the reference file for the area, a line in `references/recent-changes.md`, and no secrets, server addresses or personal details. If this repo has no reference file there yet, add one in that docs PR.
- A refactor that changes no behavior needs no docs PR.
