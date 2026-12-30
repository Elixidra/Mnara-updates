# How releases reach main

`release.sh` in Elixidra/Mnara runs on HQ after Alan's 🚀. It uploads the DMG to a
GitHub release here, then commits `appcast.xml` (and `appcast-v2.xml` for builds ≥ 61)
as "Mnara Release Bot". No GitHub Actions workflow writes to this repo.

Until now that commit was pushed straight to `main`. From here on:

- `release.sh` opens a pull request from `release/mnara-<version>-<pid>` with auto-merge
  (squash) turned on, and waits up to 10 minutes for it to merge. The patch is in
  [`docs/release-sh-merge-via-pr.patch`](docs/release-sh-merge-via-pr.patch). It was
  written against `release.sh` from the 1.5.19 release; apply it in Elixidra/Mnara.
- `main` is protected by [`.github/rulesets/main-require-pr.json`](.github/rulesets/main-require-pr.json):
  no direct pushes, force pushes or deletion. A pull request needs no review but must pass the
  `validate` job (Validate Appcast). Nobody can bypass it.

## Order (do not reverse)

1. Turn on auto-merge and branch cleanup here:
   `gh repo edit Elixidra/Mnara-updates --enable-auto-merge --delete-branch-on-merge`
2. Check that Actions runs on pull requests here (open a test PR and confirm `validate` runs).
3. Merge the `release.sh` change in Elixidra/Mnara.
4. Create the ruleset:
   `gh api -X POST repos/Elixidra/Mnara-updates/rulesets --input .github/rulesets/main-require-pr.json`

If the ruleset goes in before step 3, the next release uploads its DMG but stops at the
appcast push, so the feed is never updated.
