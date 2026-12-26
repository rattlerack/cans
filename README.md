# RattleRack's index of cans

RattleRack is a registry of crates for the language Rattle. A crate in the registry is a **can**, short for rattle can:
its source, specifications and proofs, in one archive that never changes. A project adds it with `rack add NAME`.

This repository is the index of the cans: for each, its owner, the public GitHub repository its source is in, and the
exact commit of every published version. The source itself stays in its author's repository.

## Submit a crate

A crate is prepared with rack. It is installed with apt, and `rack setup` then installs the Rattle toolchain:
[Install rack](https://rattlerack.com/install) has the lines to run.

Open a pull request here, using its template. It adds or changes one file, `cans/NAME.toml`. Your source stays in your own
repository. Once it is merged by the community, the crate is available in the registry: anyone adds it with `rack add NAME`.

[CONTRIBUTING.md](CONTRIBUTING.md) says what the file holds.

| Folder | Holds |
|---|---|
| `cans/` | an entry for each can, `NAME.toml` |
| `schema/` | the format of an entry, for editors |

RattleRack is independent tooling, not affiliated with or endorsed by Rattle's authors. Rattle is an
experimental research language: a proof checked here is a check by that research toolchain, not a security review and not
a production-safety guarantee.
