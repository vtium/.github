# How a vtium repository is set up

These are the settings and files that every repository in the vtium organization has. `standards/check` reads the repositories and names each difference. It changes nothing unless you ask.

```sh
standards/check                       # read every repository
standards/check --apply vtium-tools   # set what differs in one
```

It needs `gh`, signed in as an administrator, and `jq`.

## Rules on the default branch

| Rule | Who it holds |
|---|---|
| The branch cannot be deleted, and its history cannot be rewritten | Everyone |
| A change arrives in a pull request, and its review threads are settled | Everyone but an administrator |
| Every commit is signed | Everyone but an administrator |

An administrator can pass the last two. vtium has one developer, and a rule that stops the only person who can fix something helps nobody. They say how work is meant to land, and GitHub asks for a deliberate step to go round them. When a second person has write access, look at this exception again.

A fork, such as `unicode-bidi`, keeps the history of the project it came from. The rules on signing and pull requests leave it out.

`vtium-arch` and `vtium-debian` are without the rule on signing and pull requests for now. A workflow in each opens a pull request for a new vtium release and lets it merge by itself, and it does not sign its commits. They get the rule once it does. Until then `standards/check` goes on naming them.

## Settings

- GitHub scans each push for secrets and refuses one it recognizes.
- Workflows get a token that can only read, unless a job asks for more.
- A repository is public from the day it is useful to read.

## Files

| File | Where it comes from |
|---|---|
| `README.md`, saying what the repository is for in its first sentence | Its own |
| `LICENSE`, MIT unless the code came with another | Its own |
| `CONTRIBUTING.md` | Its own where it has rules of its own, or [the shared one](CONTRIBUTING.md) |
| `SECURITY.md`, `CODE_OF_CONDUCT.md`, the issue and pull request templates | Shared, from this repository |

A repository that holds code also has a check that runs on each pull request.

## Decisions

A choice that is hard to undo, or that someone will ask about later, gets a decision record under `docs/architecture`. `docs/scripts/adr` keeps them. Each repository's numbers start where no other repository's do, so a number names one record across vtium.

| Repository | Numbers |
|---|---|
| `vtium` | 1000 to 1599 |
| `vtium-tools` | 2000 to 2199 |
| `vtium-config` | 2200 to 2399 |
| `vtium-fonts` | 2400 to 2499 |
| `libvtium` | 2500 to 2699 |
