# How to submit a crate, or change its entry

To have a crate added without preparing it yourself, [fill in the form](https://github.com/rattlerack/cans/issues/new?template=submit-a-crate.yml).
The rest of this page is about pull requests.

A pull request here changes `cans/NAME.toml`, the entry of the crate NAME. A new crate also gets
[its category](#give-a-new-crate-its-category) in `uses.json`, and a version [with a recipe](#add-a-version-with-a-recipe) brings that recipe.
What is [proved of a version](#what-is-proved-of-a-version) has a file of its own. Nothing else changes. The source stays in its author's repository. rack's guide [Submit a crate](https://rattlerack.com/docs/how-to/publish-a-can)
says how to get a crate ready.

## Add a version

1. Commit the crate in a public repository on GitHub, and push the commit to a branch or tag.
2. In the crate's folder, on Ubuntu 24.04, run `rack lock` and then `rack can prepare --out ~/prepared`. It builds the crate
   with every proof checked, runs its tests, and writes `~/prepared/version.toml`.
3. Add that table at the end of `cans/NAME.toml`. For a new crate, make the file and start it with who you are:

   ```toml
   schema = 1
   owner = "alice"
   owner-id = 583231
   ```

   `gh api user --jq .id` prints your id. The GitHub username named here becomes the crate's owner.
4. For a new crate, [give it its category](#give-a-new-crate-its-category).
5. Open a pull request from your fork of this repository, using its template.

Each crate that yours depends on must be published first.

## Give a new crate its category

The list at <https://rattlerack.com/cans> shows each crate in one category, by what it is for. `uses.json` has the categories and the crates
in each. Whoever adds a crate gives it its category, in the same pull request: put its name on a line of its own, first in the list of the category that
fits it best.

```json
      "NAME",
```

In an empty list the line has no comma. A category without crates is there on purpose, ready for its first one, and the page does not show it.

If you are not sure, leave the line out and say so in the pull request: the maintainer who merges it adds the line. If no category fits, propose one there.
A new version of a crate changes nothing here.

## Add a program

A program, whose `rack.toml` says `kind = "bin"`, is added in the same way, and its entry looks the same. It takes rack 0.294 or
newer: `rack --version` says which you have.

- The can holds the program's source, never a built program: `rack install NAME` builds it on the computer of whoever installs it.
- If it does not run on every computer, say what it needs in the table `host` of its `rack.toml`:
  [What a program needs of the computer](https://rattlerack.com/docs/reference/cli#what-a-program-needs-of-the-computer).
- Its name becomes a command, so it cannot be that of a standard one, such as `ls` or `test`.

## Add a version with a recipe

A crate whose author wants no packaging files in the repository is added with a **recipe**: its `rack.toml`, kept here as
`recipes/NAME/VERSION.toml`. The author can write it, or anyone else to whom the author has agreed.

1. Clone the author's repository, and check out the release's tag. Nothing in it changes.
2. Write `recipes/NAME/VERSION.toml` in your fork: the crate's `rack.toml`, with the release's version. Its description and homepage say what
   the author says, and its licence is the author's, [named by its identifier](README.md#its-licence).
3. In the crate's folder of the clone, on Ubuntu 24.04, run
   `rack can prepare --recipe PATH/TO/recipes/NAME/VERSION.toml --out ~/prepared`. It builds the crate with every proof checked and runs
   its tests.
4. Add the table from `~/prepared/version.toml` to `cans/NAME.toml`. Its `recipe` is the SHA-256 of the recipe, so prepare again if you
   change that. The entry's `owner` is the author.
5. Open one pull request with the entry, the recipe and, for a new crate, [its category](#give-a-new-crate-its-category).

When the crate uses libraries of the toolchain such as `alloc` or `arena`, the table has a line for them:

```toml
libraries = { example = ["alloc"], "example.tests" = ["arena", "process"], "example.build" = ["heap"] }
```

rack asks the compiler which ones the crate `example` needs, which ones only its tests do, and which ones its build script does, and writes the line. Never write or
change it by hand: the registry makes the crate's build file from it, and refuses the version if that is another than the one prepared. A crate
that needs none has no such line.

When a build of the crate, or of a crate below it, needs a package of Ubuntu that rack does not, such as the headers of a C library, add the packages to the table
yourself, for rack does not know them:

```toml
packages = ["libssl-dev"]
```

Every version has a recipe of its own, and a published version's recipe never changes. A crate whose folder has a `rack.toml` of its author's
takes none.

## What is proved of a version

A crate's page on rattlerack.com can have a part "What is proved". It says in plain words what the proofs of that version show and, just as
plainly, what they do not. A proof shows what its contract says and nothing else: a function can be proved to end for every input, and still
give a wrong result.

The words are in `proved/NAME/VERSION.toml`, one file for each version:

```toml
schema = 1
archive = "…"
summary = "Every function of example 1.2.0 ends and never panics. That its results are right is tested, not proved."
not-proved = ["That `parse` reads a date as the standard says."]

[[proved]]
functions = ["Date::day"]
says = "The day of a `Date` is from 1 to 31."
```

| Field | Says |
|---|---|
| `archive` | the version's `sha256` from `cans/NAME.toml`, so that the words belong to that source and to no other |
| `summary` | what is proved and what is not, in a sentence or two |
| `not-proved` | what a reader could take for proved, and is not |
| `[[proved]]` | what the contracts of the public functions named in `functions` mean for whoever calls them |
| `[author]` | for a crate by another author: the day on which they agreed, where their answer can be read, and what they add |

**Who writes it.** Someone from the community reads the contracts of that version and puts them in words, and a second person holds each
sentence to the source. The README is not taken as a source. The page adds what can be read off the source by itself, such as whether every
function is proved to end and whether there is `unsafe` code, and on which systems the proofs were checked.

**The author decides.** What is written about your crate is shown only after you have read it and agreed. You can have it changed, or add
words of your own, which stand under your name. Until you agree there is no file here, and the crate's page does not mention it.
If you change your mind, say so in an issue, and it is changed or taken away.

**A new version** starts without the file, since what was true of the last one may not be true of it. The older version's page keeps its own.
If the contracts and what is said of them stay the same, your agreement holds for the new version too. If anything in it changes, you are asked again.

A yanked version keeps its file. The page of a revoked version does not show it.

## Withdraw a version, or hand the crate over

| To | Change |
|---|---|
| stop new projects from selecting a version | add `yanked = "why"` to its table; take the line away to restore it |
| forbid every use of a version | add `revoked = "why"`; this is final |
| give the crate to someone else | change `owner` and `owner-id` |

Nothing else in a published version's table changes, and it is never removed.

## Whose crate it is

The crate's owner opens the pull request, or says in it that they agree. A change of owner needs the new owner's word too. A
maintainer may yank or revoke a version without the owner.

## Once it is merged

The crate is available in the registry: anyone adds a library with `rack add NAME`, and installs a program with
`rack install NAME`. If a version cannot be published, because its source is
not what the entry says or a proof or test fails, you are told why in its pull request. Keep the commit where it is until the
version is available; the registry serves its archive from then on, whatever becomes of your repository.

## The format

[schema/entry.schema.json](schema/entry.schema.json) describes an entry, for editors. An editor that reads TOML schemas uses
it when the file starts with:

```toml
#:schema ../schema/entry.schema.json
```

[rack's registry reference](https://rattlerack.com/docs/reference/registry#the-index-of-cans)
defines every field and rule.
