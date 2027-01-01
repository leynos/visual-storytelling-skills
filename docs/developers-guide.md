# Developer's guide

This guide is for maintainers of these skills and of the tool that ships with
them. The [README](../README.md) describes the skills, and
[AGENTS.md](../AGENTS.md) holds the conventions.

## 1. Tests

The Python tests belong to `tools/media-project`. `make test` at the repository
root runs that tool's own `make test`, which runs pytest under xdist, one
worker per core.

Continuous integration runs `make test` on a GitHub-hosted runner for every
pull request and push to `main` (`.github/workflows/test.yml`). The workflow
files under `tools/media-project/.github/` do not run: GitHub reads workflows
from the repository root only.

## 2. Lint

`make lint` at the repository root runs `yamllint`, `actionlint` and the
docstring-coverage check over `scripts`, `skills` and `tools`. The
media-project tool keeps its own Makefile for its other gates.
