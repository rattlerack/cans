# RattleRack's index of cans

A **rattle can** (a **can**, for short) is a library for the language Rattle, published with its specifications and
proofs, and added to a project with `rack add NAME`. This repository is the index of them: for each can, its owner, the
public GitHub repository its source is in, and the exact commit of every published version. The source itself stays in
its author's repository.

To publish a can, or a new version of one, open a pull request here: [CONTRIBUTING.md](CONTRIBUTING.md) says how. Once it is merged,
the version is published with the next catalog. Anyone can then add it to a project, and it has a page on
[rattlerack.com](https://rattlerack.com).

| Folder | Holds |
|---|---|
| `cans/` | an entry for each can, `NAME.toml` |
| `schema/` | the format of an entry, for editors |

RattleRack is independent, community-operated tooling, not affiliated with or endorsed by Rattle's authors. Rattle is an
experimental research language: a proof checked here is a check by that research toolchain, not a security review and not
a production-safety guarantee.
