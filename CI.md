# CI

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Upload and State](Upload-and-State) | [Development and Test](Development-and-Test) | [CI](CI)

Pull requests use separate GitHub Actions workflows.

## Native full build

- Workflow: `.github/workflows/native_full_build.yml`
- Trigger: pull requests targeting `develop` that touch source, headers, shell scripts, Autotools inputs, or workflow files
- Steps:
  1. Install Autotools dependencies
  2. Run `sh cov_build.sh --clean`
  3. Build with cJSON and test flags: `sh cov_build.sh --enable-cjson --test`
  4. Verify `./meminsight`
  5. Build memleakutil via `scripts/build_memleak.sh`
  6. Run leak detection via `scripts/detect_leak.sh`

## Unit tests

- Workflow: `.github/workflows/unit-test.yml`
- Trigger: the same `develop` pull-request paths, plus changes under `test/**`
- Steps: clean, `sh cov_build.sh --enable-cjson --test`, then `sh test/run_ut.sh`

## Other checks

- `.github/workflows/cla.yml` runs the RDK CLA signature check on pull requests
- `.github/workflows/fossid_integration_stateless_diffscan_target_repo.yml` runs a FossID diff scan on non-fork pull requests
