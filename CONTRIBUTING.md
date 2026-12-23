# How to add a can, or change one

A pull request here changes one file, `cans/NAME.toml`, the entry of the can NAME. The source stays in your own
repository. rack's guide [How to publish a rattle can](https://github.com/rattlerack/rack/blob/main/docs/how-to/publish-a-can.md)
says how to get a library ready.

## Add a version

1. Commit the library in a public repository on GitHub, and push the commit to a branch or tag.
2. In the library's folder, on Ubuntu 24.04, run `rack lock` and then `rack can prepare --out ~/prepared`. It builds the library
   with every proof checked, runs its tests, and writes `~/prepared/version.toml`.
3. Add that table at the end of `cans/NAME.toml`. For a new can, make the file and start it with who you are:

   ```toml
   schema = 1
   owner = "alice"
   owner-id = 583231
   ```

   `gh api user --jq .id` prints your id. The login named here becomes the can's owner.
4. Open a pull request from your fork of this repository, using its template.

Each can that yours depends on must be published first.

## Withdraw a version, or hand the can over

| To | Change |
|---|---|
| stop new projects from selecting a version | add `yanked = "why"` to its table; take the line away to restore it |
| forbid every use of a version | add `revoked = "why"`; this is final |
| give the can to someone else | change `owner` and `owner-id` |

Nothing else in a published version's table changes, and it is never removed.

## Whose can it is

The can's owner opens the pull request, or says in it that they agree. A change of owner needs the new owner's word too. A
maintainer may yank or revoke a version without the owner.

## Once it is merged

The can is available in the rattle can registry: anyone adds it with `rack add NAME`. If a version cannot be published, because its source is
not what the entry says or a proof or test fails, you are told why in its pull request. Keep the commit where it is until the
version is available; the registry serves its archive from then on, whatever becomes of your repository.

## The format

[schema/entry.schema.json](schema/entry.schema.json) describes an entry, for editors. An editor that reads TOML schemas uses
it when the file starts with:

```toml
#:schema ../schema/entry.schema.json
```

[rack's registry reference](https://github.com/rattlerack/rack/blob/main/docs/reference/registry.md#the-index-of-cans)
defines every field and rule.
