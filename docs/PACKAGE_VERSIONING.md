# Package versioning and publishing

Each package under [`packages/`](../packages) is versioned and released independently, and fully automatically: there's no version to bump and no tag to create by hand.

## Background: python-semantic-release

python-semantic-release (PSR) reads Conventional Commits history and derives the next SemVer version. It tags the release, generates release notes and can publish the package.

The distinguishing feature this repository uses is PSR's `conventional-monorepo` commit parser. It understands a monorepo has more than one independently versioned package and attributes a commit to the package directories that changed. That lets each package get tagged and released on its own schedule from the same commit history.

## Version bump

There is no `version` field to edit. Each package's `pyproject.toml` declares `dynamic = ["version"]`; `setuptools-scm` resolves the version from that package's latest `<package_dir>-v<version>` git tag at build time.

The version bump comes from Conventional Commits on the PR:

| Commit prefix | Bump |
| --- | --- |
| `fix: ...` | patch |
| `feat: ...` | minor |
| `feat!: ...` / a `BREAKING CHANGE:` footer | major |

PSR attributes a commit to a package by changed files, not by a scope in the message.

## PR title = the commit PSR reads

This repository requires Overture PR Checks (v2), which accepts strict Conventional Commits titles (`type: description` / `type(scope): description`). PRs are squash-merged, so GitHub's default squash commit subject is the PR title. PSR parses that subject.

## Release

On every push to `main`, [`publish_packages.yml`](../.github/workflows/publish_packages.yml) discovers the packages touched by that push, runs PSR for each package and either tags, builds and publishes it or does nothing.

For each package, PSR looks at commits since its last release tag. It tags and pushes `<package_dir>-v<version>` for a recognized bump:

- no commit is made back to `main`
- no `CHANGELOG.md` is committed
- release notes go to the GitHub Release
- the package is built with `uv build`
- the package is published to PyPI through trusted publishing

## Manual dispatch publishes to Test PyPI instead

Running `publish_packages.yml` manually with `workflow_dispatch` never tags, releases or touches real PyPI. Every package builds from its current state and publishes to Test PyPI through a separate `testpypi-<package_dir>` GitHub Environment.

## Trusted publishing setup

Each package publishes through a GitHub Environment named `pypi-<package_dir>` for real releases and `testpypi-<package_dir>` for manual-dispatch smoke tests.

When adding a package:

1. Create the project or pending trusted publisher on [PyPI](https://pypi.org/manage/account/publishing/) and [Test PyPI](https://test.pypi.org/manage/account/publishing/).
2. On PyPI, add a trusted publisher for this repository, workflow `publish_packages.yml`, and environment `pypi-<package_dir>`.
3. On Test PyPI, add a trusted publisher for this repository, workflow `publish_packages.yml`, and environment `testpypi-<package_dir>`.

## Release token prerequisite

The release job mints a push token from the overture-pull-requester GitHub App through the `gha-pull-requester-secrets-reader` AWS role. This repository must be in `pull_requester_secrets_reader_repos` in the Overture infrastructure repository, and the app must be installed on it. Until both are true, the release job fails before it tags or publishes anything.
