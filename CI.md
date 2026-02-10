# CI

This repo includes a GitHub Actions workflow that builds the component in a container.

Workflow file:

- `.github/workflows/native_full_build.yml`

## Triggers

- Pull requests targeting `develop`
- Changes to C/C++ headers/sources and shell scripts (per workflow `paths` filter)

## What it does

- Installs Autotools dependencies
- Runs `sh cov_build.sh --clean`
- Runs `sh cov_build.sh`
- Verifies that the `xmeminsight` binary exists

## Tests

The workflow contains a commented section for running tests, but no test step is enabled in the current workflow file.
