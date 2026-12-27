# specs

Specs for work that changes more than one repo.

## Where a spec lives

- **One repo:** the spec lives in that repo's `docs/specs/`, next to the code it changes.
- **More than one repo:** the spec lives here, in [`docs/specs/`](docs/specs/).

Specs written before this repo existed stay where they are.

## How a spec here is tracked

- The spec file is numbered (`0001-<name>.md`) and lands through a pull request.
- Each spec has one planning issue in this repo. It is labelled `documentation` and links to the spec file. That file is the current copy: if it and a ticket disagree, the spec wins.
- Build tickets live in the repos they change, as sub-issues of the planning issue, and are labelled `ready-for-agent`.

## Specs

| Spec | Repos |
| --- | --- |
| [0001 Oxc toolchain](docs/specs/0001-oxc-toolchain.md) | akli-ui, personal-website, pokedex, akli-infrastructure, paper-plane, oxlint-config |
