# CI

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Development and Test](Development-and-Test) | [CI](CI)

This repository includes a GitHub Actions pipeline for native build and leak tooling checks.

## Workflow

- `.github/workflows/native_full_build.yml`

## Trigger conditions

- Pull requests targeting `develop`
- Changes to source/header/shell/build workflow files matched by the workflow path filter

## Current CI steps

1. Install Autotools dependencies
2. Run `sh cov_build.sh --clean`
3. Build with cJSON and test flags: `sh cov_build.sh --enable-cjson --test`
4. Verify `./meminsight` binary
5. Build memleakutil via `scripts/build_memleak.sh`
6. Run leak detection via `scripts/detect_leak.sh`

## Notes

- The workflow currently focuses on build and leak detection path validation.
- Unit tests can be added/expanded as a separate CI step using `sh test/run_ut.sh`.
