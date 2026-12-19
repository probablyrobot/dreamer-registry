# Dreamer app registry

The list of apps for the [Dreamer](https://github.com/probablyrobot/dreamer)
terminal that `dream app search` shows and `dream app install ID`
installs from. It holds no packages and no code: one index file per app,
naming for each version the repository it is in, the commit, and the
SHA-256 of the package made there.

Dreamer from 0.25.0 reads it without being told to:

```sh
dream app repo update
dream app search
```

`dream app repo registry none` stops reading it, and
`dream app repo registry default` reads it again.

## What a listing means

| Tier | What it means |
| --- | --- |
| `official` | Dreamer's own apps |
| `reviewed` | A maintainer of this registry read the version that was reviewed. It says so in the pull request that set the tier |
| `listed` | The submission passed the checks below. Nobody reviewed what the app does |

No tier says an app is safe. Before installing, Dreamer shows what the
app asks for, and `dream app verify ID` makes a report on it on your own
machine.

## Submitting an app

Your app lives in a public repository of your own account. Its id is
`<your account, in lowercase>.<name>`.

1. Fork this repository.
2. Write the entry, from your app's repository at the commit to list:

   ```sh
   dream registry entry https://github.com/ACCOUNT/REPOSITORY --app FOLDER \
     --account ACCOUNT --account-id NUMBER --into .
   ```

   `NUMBER` is your account's number: `gh api users/ACCOUNT --jq .id`.
   This writes `apps/<account>/<name>.toml`.
3. Open a pull request with that one file. Do not edit `catalog.json`:
   it is generated when the pull request is merged.

A new version is the same command again at the new commit; it adds a
`[[versions]]` block. Raise `version` in `app.toml` first: a version
that is listed never changes.

## The checks

Before a pull request is merged, a maintainer runs
`dream registry check` on the files it changes, with the pull request's
author as the submitter. It fails when:

- the id's namespace is not the owner's account, or the source is not a
  repository of that account;
- the pull request's author is not the owner, by name and by number;
- the owner's number differs from the entry already listed, or a version
  already listed is removed or changed;
- a new id reads like, or is a character or two from, one already
  listed;
- the commit is not a full commit of the source, the `app.toml` there is
  not valid, or the package made there has another SHA-256 than the one
  given;
- the tier is anything but `listed`. Maintainers set `reviewed`.

## Namespaces

A namespace belongs to the hosting account it is named after, and the
entry records the account's number. If you rename your account, your
namespace stays yours and keeps its old name; open an issue to discuss
moving it. An account that takes a name someone else gave up does not
get that namespace: the number differs. `dreamer.` is Dreamer's own.

## Revocation and appeal

A maintainer takes a version back by adding it to `revoked.toml`, with a
reason and a note that says what was found:

- `malicious`: the app does something its users would not agree to. On
  every machine that reads this registry the app is held until its user
  releases it, and nobody installs that version from here.
- any other reason (for example `broken` or `withdrawn`, at the author's
  request): users are warned.

A version is never removed from the list, so that what a user installed
can always be traced to its entry.

To report an app, open an issue, or for something that should not be
public first, write to the maintainers privately. To appeal a
revocation, open an issue naming the entry and what the note got wrong.
A revocation that was mistaken is answered with a new version of the
app, listed in the usual way; the note on the old one is corrected to
say so.

## For maintainers

On merge to `main`, generate and commit the catalog:

```sh
dream registry check . && dream registry build .
```

The history of `main` is never rewritten: clients refuse a registry
whose history does not build on the commit they read before, and refuse
a catalog that lost a version it listed.
