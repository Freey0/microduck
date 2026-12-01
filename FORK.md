# Working in this fork

This file exists only in the fork (`origin`), never upstream, so it never conflicts on a sync.
`CLAUDE.md` and `CONTRIBUTING.md` are upstream's and stay as upstream has them.

## One line of development: `main`

- Work lands on `main`, directly or through a short-lived branch cut from `main` and merged back.
- Nothing is cut from `upstream/main` for day-to-day work.

## Taking upstream: merge, never rebase

```bash
git fetch upstream
git merge --no-ff upstream/main
```

- Each conflict is resolved once, here.
- `rerere` is on (`git config rerere.enabled true`, `rerere.autoupdate true`), so a resolution
  recorded once is replayed wherever the same conflict comes back, including on a `pr/*` branch.
- `cargo test --workspace` before committing the merge.

## A change belongs in the commit that made it

Fix the original commit rather than adding a correction after it, even once it is on `main`:
this fork has one user, so rewriting `main` costs a force-push and nothing else.

```bash
GIT_SEQUENCE_EDITOR="sed -i '' 's/^pick <commit>/edit <commit>/'" git rebase -r -i <commit>^
# change the files, then:
git commit --amend && git rebase --continue
git push --force-with-lease origin main
```

`-r` keeps the merge commits, including those from upstream, which replay unchanged.

## API_VERSION is upstream's

A fork change does not bump `API_VERSION` or add a changelog entry under it. Two sides each taking
the next number is a conflict on every sync; a number taken only when a change is offered upstream
(below) never collides. A change that keeps the field, type and wire format — a field starting to
do what its doc already promised — is not an API change at all.

## Offering something upstream: cherry-pick on demand

```bash
git switch -c pr/<name> upstream/main
git cherry-pick <commit>...
```

- The conflict with upstream is resolved only for the change being offered, and only then.
- While the PR is open and upstream moves, rebase it: `git rebase upstream/main`, then
  `git push --force-with-lease`. A `pr/*` branch is short-lived and only ours, so rewriting it
  costs nothing. `main` takes upstream by merge, so each sync conflict is resolved once.
- A change that alters the API takes upstream's next `API_VERSION` here, on the `pr/*` branch.
- Once upstream merges it, the next sync brings the same change back and usually merges clean;
  delete `pr/<name>`.

## Commits that cherry-pick cleanly

- One logical change per commit.
- Anything only the fork wants (local tooling, this file) is a commit of its own, never mixed into
  a change that might go upstream.
