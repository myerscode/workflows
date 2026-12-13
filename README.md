# myerscode/workflows

Shared, reusable GitHub Actions workflows for the [myerscode](https://github.com/myerscode) organization.

Write CI once here, call it everywhere. Each workflow is a [reusable workflow](https://docs.github.com/en/actions/using-workflows/reusing-workflows) invoked with `uses:` from a consumer repo and pinned to a release tag.

## Available workflows

| Workflow | File | Purpose |
|----------|------|---------|
| Dependabot Auto-merge | `.github/workflows/dependabot-auto-merge.yml` | Approve + auto-merge Dependabot PRs when checks pass and there are no conflicts |
| PHP Tests | `.github/workflows/php-tests.yml` | PHPUnit across an OS + PHP-version matrix |
| Lint & Analyse | `.github/workflows/php-lint.yml` | Pint + PHPStan; `fix: true` auto-fixes and commits |
| Security Audit | `.github/workflows/php-security-audit.yml` | `composer audit` |
| Code Coverage | `.github/workflows/php-coverage.yml` | PHPUnit coverage + Codecov upload |
| PHP Release | `.github/workflows/php-release.yml` | Tag, changelog, GitHub release + CHANGELOG commit (CalVer or SemVer) |
| Go Release | `.github/workflows/go-release.yml` | Tag the next SemVer version and release it with GoReleaser (+ provenance on public repos) |
| Go Post Release | `.github/workflows/go-post-release.yml` | After a release: record the version in the docs and the notes in CHANGELOG.md via an auto-merged PR |
| PHP Changelog | `.github/workflows/php-changelog.yml` | Regenerate + commit CHANGELOG.md for a version on demand |
| Composer Normalize | `.github/workflows/composer-normalize.yml` | `composer normalize` all composer.json (check or fix+commit) |
| Compile Assets | `.github/workflows/compile-assets.yml` | npm build + commit compiled assets (for the sites) |
| PR Hygiene | `.github/workflows/pr-hygiene.yml` | Nudge external draft / non-editable PRs; close uneditable ones |
| Issue Triage | `.github/workflows/issue-triage.yml` | Comment on issues when a label (e.g. `help wanted`) is applied |
| Starlight Docs | `.github/workflows/starlight-docs.yml` | Build `docs/` with the Starlight action and deploy to GitHub Pages |

## Usage

Add a workflow to a consumer repo (`.github/workflows/ci.yml`) that calls these. A full example lives in [`examples/consumer-ci.yml`](examples/consumer-ci.yml):

```yaml
name: CI

on:
  push:
    branches: [ main, develop, feature/** ]
  pull_request:
    branches: [ main, develop, feature/** ]

permissions:
  contents: read

jobs:
  quality:
    uses: myerscode/workflows/.github/workflows/php-lint.yml@v1

  tests:
    uses: myerscode/workflows/.github/workflows/php-tests.yml@v1
    with:
      php-versions: "['8.5']"
      os: "['ubuntu-latest', 'macos-latest', 'windows-latest']"

  audit:
    uses: myerscode/workflows/.github/workflows/php-security-audit.yml@v1

  coverage:
    uses: myerscode/workflows/.github/workflows/php-coverage.yml@v1
    secrets:
      CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}
```

## Inputs

Every workflow ships defaults that match current myerscode conventions (PHP 8.5; `ctype, iconv, json, mbstring`; `composer install --prefer-dist --no-progress --no-interaction`), so most repos can call them with no `with:` block. Override only what differs.

### `dependabot-auto-merge.yml`

Approves and enables auto-merge on Dependabot PRs. GitHub completes the merge
only once branch protection's required checks pass **and** the branch has no
conflicts, so the "no conflicts" rule is enforced by GitHub itself.

Only **one** run proceeds at a time per repo (shared concurrency group,
`cancel-in-progress: false`, `queue: max`): if several Dependabot PRs open at
once they wait in order (up to 100) and none are dropped. Without `queue: max`
GitHub keeps only one pending run per group and cancels the others.

Grouped (multi-dependency) PRs are handled: Dependabot leaves `update-type`
empty for a group, so the gate reads `updated-dependencies-json` and judges the
PR by the **highest** bump in the group (e.g. a group containing a major bump
is blocked under `highest-auto-merge: minor`). An unparsable group fails closed.

The caller triggers on `pull_request` and grants `contents: write` and
`pull-requests: write` — see
[`examples/consumer-dependabot-auto-merge.yml`](examples/consumer-dependabot-auto-merge.yml).
That is GitHub's documented pattern for Dependabot auto-merge, and the workflow
only needs `GITHUB_TOKEN`. Do not use `pull_request_target`: GitHub blocks it by
default in public repos since 2026-12-02, so runs end in `startup_failure`.

Repo prerequisites:
- Settings → General → **Allow auto-merge** enabled.
- Branch protection with required status checks on the default branch (else
  `--auto` merges immediately with nothing to gate on).

| Input | Default | Notes |
|-------|---------|-------|
| `merge-method` | `squash` | `merge`, `squash`, or `rebase` |
| `highest-auto-merge` | `minor` | `patch`, `minor`, or `major`. Caps the semver bump that may auto-merge |
| `approve` | `true` | Also submit an approving review |
| `resolve-conflicts` | `recreate` | How to unstick a PR that can't merge: `rebase` (fix behind only), `recreate` (also rebuild a conflicted branch), or `off` |
| `ignore-indirect` | `true` | Judge the semver cap against **direct** dependencies only, so a transitive (indirect) major pulled in alongside a direct minor/patch does not block auto-merge. `false` counts any bump |

### Handling stuck PRs

`--auto` completes a merge only once the branch is up to date and conflict-free.
When a PR falls behind `main` or conflicts (common when several Dependabot PRs
touch the same lockfile), the workflow reads its merge state and nudges
Dependabot:

- **behind** → comments `@dependabot rebase`
- **conflicted** → comments `@dependabot recreate` (rebuilds the branch;
  `resolve-conflicts: rebase` instead leaves a note for a human)

To nudge PRs that are already stuck (outside a fresh workflow run), run:

```bash
scripts/kick-stuck-prs.sh myerscode/<repo>
```

### Adding the workflow to another repo

```bash
scripts/add-auto-merge.sh myerscode/<repo> v1   # use develop while testing
```

It clones the repo, writes the caller workflow (and a starter `dependabot.yml`
if none exists), stages the change, and prints the signed-commit + PR commands
to run. It never commits or pushes to a protected branch for you.

### `php-tests.yml`
| Input | Default |
|-------|---------|
| `php-versions` | `['8.5']` (JSON array) |
| `os` | `['ubuntu-latest', 'macos-latest', 'windows-latest']` (JSON array) |
| `extensions` | `ctype, iconv, json, mbstring` |
| `composer-flags` | `--prefer-dist --no-progress --no-interaction` |
| `test-command` | `vendor/bin/phpunit --testdox --no-coverage` |

### `php-lint.yml`
| Input | Default |
|-------|---------|
| `php-version` | `8.5` |
| `lint-command` | `vendor/bin/pint --test` |
| `analyse-command` | `vendor/bin/phpstan analyse --no-progress` |

### `php-security-audit.yml`
| Input | Default |
|-------|---------|
| `php-version` | `8.5` |
| `audit-command` | `composer audit` |

### `php-coverage.yml`
| Input / Secret | Default |
|----------------|---------|
| `php-version` | `8.5` |
| `coverage-command` | `vendor/bin/phpunit --testdox --coverage-clover ./coverage.xml` |
| `coverage-file` | `./coverage.xml` |
| `CODECOV_TOKEN` (secret) | **required** |

### `go-release.yml`

Copy [`examples/consumer-go-release.yml`](examples/consumer-go-release.yml) to `.github/workflows/release.yml` and keep a `.goreleaser.yaml` in the repo. Run it from **Actions → Release → Run workflow**.

| Input / Secret | Default | Notes |
|----------------|---------|-------|
| `version` | `''` | Exact version (`1.2.3` or `v1.2.3`). Empty: bump the latest `vX.Y.Z` tag, or release the pushed tag |
| `bump` | `patch` | `patch`, `minor` or `major` when no version is given. The first release is `v0.1.0` |
| `prerelease` | `false` | Release `vX.Y.Z-rc.N` with the next free N |
| `default-branch` | `main` | Branch to tag |
| `go-version-file` | `go.mod` | |
| `goreleaser-version` | `~> v2` | |
| `goreleaser-args` | `release --clean` | |
| `attest` | `true` | Provenance for `dist/checksums.txt`; always skipped on private repos |
| `PAT` (secret) | optional | Lets the tag and release trigger other workflows, e.g. a `release: published` follow-up |

It refuses a tag that already exists, since tags and releases are protected and immutable. GoReleaser uploads every asset to a draft before publishing, so it works with immutable releases.

### `go-post-release.yml`

Copy [`examples/consumer-go-post-release.yml`](examples/consumer-go-post-release.yml) to `.github/workflows/post-release.yml`. On `release: published` it updates the files the repo names, adds the release notes to the changelog, opens `chore/post-release-docs-<tag>` and arms a squash auto-merge on it. It replaces a per-repo post-release workflow and its separate auto-merge workflow.

| Input / Secret | Default | Notes |
|----------------|---------|-------|
| `tag` | required | The release, e.g. `v1.2.3` |
| `replacements` | `''` | One `<glob> :: <Python regex> :: <replacement>` rule per line; `{tag}` and `{version}` expand. A rule that matches nothing is a warning |
| `changelog` | `true` | Add the release notes with `stefanzweifel/changelog-updater-action` |
| `changelog-file` | `CHANGELOG.md` | |
| `include-prereleases` | `false` | Prereleases are skipped by default |
| `default-branch` | `main` | |
| `commit-author` | `github-actions[bot] <…>` | `Name <email>` for the update commit |
| `auto-merge` | `true` | Squash auto-merge; merges at once when there are no required checks |
| `PAT` (secret) | optional | So the pull request runs CI; a release published with `GITHUB_TOKEN` does not trigger this at all |

## Versioning

Consumers pin to a tag. To release, push a signed exact tag from `main`:

```bash
git tag -s v1.0.6 -m "v1.0.6"
git push origin v1.0.6
```

[`release.yml`](.github/workflows/release.yml) then lints every workflow, publishes the GitHub release with generated notes, and moves the floating major tag (`v1`) to the new tag. It refuses a tag that isn't on `main`, never moves the major tag backwards, and can be re-run from **Actions > Release > Run workflow** with the tag.

Pin to `@v1` for automatic minor/patch updates, or to an exact `@v1.0.0` for a frozen contract. Avoid `@main` in consumers — an unversioned change here would hit every repo at once.

## License

MIT
