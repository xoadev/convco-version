# convco-version

A public GitHub Action that says the current and next semantic version; the bump and the changelog
from Conventional Commits, with convco.

**In production**: other repositories use its tagged releases, so its inputs, outputs and behaviour
are added to, never removed or renamed.

## Checks

`make check`, and `.github/workflows/test.yml`, whose jobs run the action itself with `uses: ./`:
every feature is verified there. `make test` runs the same cases against `src/*.sh` and throwaway
git repositories, without a runner: a behaviour added or changed gets a case in both. No unit test
suites (like Bats) unless asked for.

## Pitfalls

- **Releases are published by hand**, in GitHub's web UI, ticking "Publish this Action to the
  GitHub Marketplace": publishing through the API is not known to keep the listing.
  `release-draft.yml` keeps the draft; before publishing, its commit
  (`gh release view vX.Y.Z --json targetCommitish`) is `main`'s and its CI green.
- **`action.yml` pins its actions by commit SHA too**: a workflow that pins this action by SHA does
  not pin what it uses.
- **A new convco version needs the sha256 of each asset** in `src/install.sh`: each asset's `digest`
  in `gh api repos/convco/convco/releases/tags/v<version>`. Renovate moves convco's default version;
  Dependabot the actions and xoa-base's commit.
- **A title that releases a version updates the README's examples to it**:
  `.github/scripts/check-readme-version.sh` checks it in CI.
