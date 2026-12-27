# CLAUDE.md

This repo holds specs for work that changes more than one repo. It has no code. A spec that changes a single repo belongs in that repo's `docs/specs/`, not here (see `README.md`).

## Specs

New specs go in `docs/specs/`, numbered `NNNN-<name>.md`, and land through a pull request. Add each new spec to the table in `README.md`.

Once a spec is merged, its planning issue is created in this repo: labelled `documentation`, with a short body that links to the spec file and says the file wins if it and a ticket disagree. The planning issue never lists its tickets; the sub-issue panel shows them.

Build tickets go in the repo they change, never here, and become sub-issues of the planning issue.

## Agent skills

### Issue tracker

Planning issues live in this repo's GitHub Issues. Build tickets live in the affected repos' GitHub Issues. Both use the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default triage vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root, created when first needed. Each affected repo's own `GLOSSARY.md` still applies to the parts of a spec that touch it. See `docs/agents/domain.md`.
