# Pull Requests

- Write PR titles, summaries, and descriptions in English.

# Releasing

`RELEASING.md` is the procedure, and it is not optional reading before a publish. Things
it is easy to get wrong from the outside:

- The npm second factor is a passkey. A typed one-time code is always rejected, so never ask
  for one. `npm publish` offers the passkey link only on a terminal; from a non-interactive
  shell, run it under a pseudo-terminal as section 9 shows and hand the link to the person.
  `npm login` prints its link without one.
- The publish credential is an `npm login` session in a temporary user config, ended with
  `npm logout` when the release is done. No publish credential is written to `~/.npmrc`, the
  repo, or the Keychain, and none outlives the release.
- The git tag names the release commit the tarball was built from, on the release branch,
  not the merge commit on `main`. Push the tag alone and merge the pull request with a merge
  commit.
