# RattleRack's index of cans

RattleRack is a registry of crates for the language Rattle. A crate in the registry is a **can**, short for rattle can:
its source, specifications and proofs, in one archive that never changes. A crate is a library, which a project adds with
`rack add NAME`, or a program, which anyone installs with `rack install NAME`.

This repository is the index of the cans: for each, its owner, the public GitHub repository its source is in, and the
exact commit of every published version. The source itself stays in its author's repository.

## Submit a crate

There are two ways:

- **[Fill in the form](https://github.com/rattlerack/cans/issues/new?template=submit-a-crate.yml).** You say where the crate is, and someone from the
  community prepares it. Your repository needs no new files.
- **Open a pull request.** It takes a few more steps and is faster.

### Its licence

A crate can be under any [open-source licence](https://rattlerack.com/docs/reference/registry#licences), the GPL and the LGPL among them. Its `rack.toml` names the
licence by its [SPDX identifier](https://spdx.org/licenses/), such as `license = "GPL-3.0-or-later"`, or `license = "MIT OR Apache-2.0"` where you offer a choice.

Your licence and notice files, such as `LICENSE-MIT`, `THIRD_PARTY.md` or a folder `licenses`, go into the package as they are. Nothing about them has to change in
your repository.

### By a pull request

A crate is prepared with rack. It is installed with Homebrew on a Mac and with apt on Ubuntu or Debian, and `rack setup`
then installs the Rattle toolchain: [Install rack](https://rattlerack.com/install) has the lines to run.

Open a pull request here, using its template. It adds or changes the crate's entry, `cans/NAME.toml`, and gives a new crate its
category in `uses.json`. Your source stays in your own
repository. Once it is merged by the community, the crate is available in the registry: anyone adds a library with
`rack add NAME`, and installs a program with `rack install NAME`.

[CONTRIBUTING.md](CONTRIBUTING.md) says what the file holds.

| File or folder | Holds |
|---|---|
| `cans/` | an entry for each can, `NAME.toml` |
| `recipes/` | the packaging of a version whose author keeps none in the repository, `NAME/VERSION.toml` |
| `proved/` | in plain words, what is proved of a version and what is not, `NAME/VERSION.toml`, for the crate's page |
| `schema/` | the format of an entry, for editors |
| `uses.json` | the category of each crate, for the list on rattlerack.com |

The entries, recipes and other files of this repository are under the [Apache License 2.0](LICENSE). A crate itself is under its author's
licence, which its page on rattlerack.com names.

RattleRack is independent, community-operated tooling, not affiliated with or endorsed by Rattle's authors. Rattle is an
experimental research language: a proof checked here is a check by that research toolchain, not a security review and not
a production-safety guarantee.
