# RattleRack's index of cans

A **rattle can** (a **can**, for short) is a library for the language Rattle, published with its specifications and
proofs, and added to a project with `rack add NAME`. This repository is the index of them: for each can, its owner, the
public GitHub repository its source is in, and the exact commit of every published version. The source itself stays in
its author's repository.

## Submit a can

rack's first release is coming, and a can is prepared with it.

Open a pull request here, using its template. It adds or changes one file, `cans/NAME.toml`. Your source stays in your own
repository. Once it is merged by the community, the can is available in the rattle can registry: anyone adds it with `rack add NAME`.

[CONTRIBUTING.md](CONTRIBUTING.md) says what the file holds.

| Folder | Holds |
|---|---|
| `cans/` | an entry for each can, `NAME.toml` |
| `schema/` | the format of an entry, for editors |

RattleRack is independent, community-operated tooling, not affiliated with or endorsed by Rattle's authors. Rattle is an
experimental research language: a proof checked here is a check by that research toolchain, not a security review and not
a production-safety guarantee.
