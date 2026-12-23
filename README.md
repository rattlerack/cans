# RattleRack's index of cans

A **rattle can** (a **can**, for short) is a library for the language Rattle, published with its specifications and
proofs, and added to a project with `rack add NAME`. This repository is the index of them: for each can, its owner, the
public GitHub repository its source is in, and the exact commit of every published version. The source itself stays in
its author's repository.

A can or a new version of one is proposed by a pull request here, which RattleRack's maintainers read and merge. What is on
`main` is approved: when they next publish the catalog, each new version is built from its own repository at that commit,
with every proof checked and its tests run, and published. [CONTRIBUTING.md](CONTRIBUTING.md) says how to propose one.

| Folder | Holds |
|---|---|
| `cans/` | an entry for each can, `NAME.toml` |
| `schema/` | the format of an entry, for editors |

RattleRack is independent, community-operated tooling, not affiliated with or endorsed by Rattle's authors. Rattle is an
experimental research language: a proof checked here is a check by that research toolchain, not a security review and not
a production-safety guarantee.
