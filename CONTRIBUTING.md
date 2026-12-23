# How to add a can, or change one

A pull request here changes one file, `cans/NAME.toml`, the entry of the can NAME. The source stays in your own
repository. rack's guide [How to publish a rattle can](https://github.com/rattlerack/rack/blob/main/docs/how-to/publish-a-can.md)
says how to get a library ready.

## Add a version

1. Commit the library in a public repository on GitHub, and push the commit to a branch or tag.
2. In the library's folder, run `rack can prepare --out ../prepared`. It builds the library with every proof checked, runs
   its tests, and writes `../prepared/version.toml`.
3. Add that table at the end of `cans/NAME.toml`. For a new can, make the file and start it with who you are:

   ```toml
   schema = 1
   owner = "alice"
   owner-id = 583231
   ```

   `gh api user --jq .id` prints your id. The login named here becomes the can's owner.
4. Open a pull request.

Each can that yours depends on must be published first.

## Withdraw a version, or hand the can over

| To | Change |
|---|---|
| stop new projects from selecting a version | add `yanked = "why"` to its table; take the line away to restore it |
| forbid every use of a version | add `revoked = "why"`; this is final |
| give the can to someone else | change `owner` and `owner-id` |

Nothing else in a published version's table changes, and it is never removed.

## Who must agree

The can's owner opens the pull request, or approves it as it stands. A change of owner needs the new owner too. A push after
an approval needs a new approval. A maintainer may yank or revoke a version without the owner.

## What happens to a pull request

| Check | What it does | When |
|---|---|---|
| `cans/entry` | fetches the source at that commit, checks it against the [publication policy](https://github.com/rattlerack/rack/blob/main/docs/reference/registry.md#can-policy), and compares its archive's digest with the entry's; it runs nothing of yours | on every push |
| `cans/build` | builds the can with every proof checked and runs its tests | once a maintainer has approved that commit |

A check that fails says why in a comment, naming the rule and the file. Correct the entry, or push a corrected commit to your
repository and name that one here.

A maintainer then reviews the source and merges. The version is published with the next signed catalog. Until then, keep the
commit where it is; afterwards the registry serves the can's archive, and nothing depends on your repository.

## The format

[schema/entry.schema.json](schema/entry.schema.json) describes an entry, for editors. An editor that reads TOML schemas uses
it when the file starts with:

```toml
#:schema ../schema/entry.schema.json
```

[rack's registry reference](https://github.com/rattlerack/rack/blob/main/docs/reference/registry.md#the-index-of-cans)
defines every field and rule.
