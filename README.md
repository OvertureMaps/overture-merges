# overture-merges

![overture-merges: merge and validate Overture data](docs/assets/hero.svg)

[![Test Python](https://github.com/OvertureMaps/overture-merges/actions/workflows/test_python.yml/badge.svg?branch=main)](https://github.com/OvertureMaps/overture-merges/actions/workflows/test_python.yml)
[![Lint](https://github.com/OvertureMaps/overture-merges/actions/workflows/lint.yml/badge.svg?branch=main)](https://github.com/OvertureMaps/overture-merges/actions/workflows/lint.yml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-4051CC?labelColor=001A39)](.python-version)
[![uv](https://img.shields.io/badge/managed%20with-uv-0EC1BD?labelColor=001A39)](https://docs.astral.sh/uv/)
[![Ruff](https://img.shields.io/badge/lint-ruff-0EC1BD?labelColor=001A39)](https://docs.astral.sh/ruff/)
[![License: MIT](https://img.shields.io/badge/license-MIT-05A5AF?labelColor=001A39)](LICENSE)

Code for merging Overture data sets and validating merge results.

A monorepo of independently versioned, independently published Python packages. Each directory under [`packages/`](packages) with a `pyproject.toml` and a `tests/` directory is one package.

## What lives here (and what doesn't)

Libraries for merging Overture data, running merge-specific data checks, and validating merged results. Each package is published to PyPI and consumed as a pinned version.

Does not belong here:

- DAGs, schedules and cloud topology: those live in the orchestration repos.
- Theme-specific merges or checks: those live in the theme-specific packages or repos.
- Infrastructure as code and deployment config.
- Anything consumed via a git ref. Downstream consumption is published packages only.

## CI

- PR: [Test Python](.github/workflows/test_python.yml) tests, covers and builds every package that matches the package shape, and [Lint](.github/workflows/lint.yml) runs Ruff formatting, `ty` checks and a PEP 561 marker check across every package. DCO and PR title checks come from the org-level [Overture PR Checks](https://github.com/OvertureMaps/.github/blob/main/docs/pull-request-checks.md).
- Merge to main: [Publish Python Packages](.github/workflows/publish_packages.yml) releases each changed package. PR titles must use Conventional Commits because PRs are squash-merged and the title decides the version bump.
