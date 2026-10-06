# Development and Test

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Upload and State](Upload-and-State) | [Development and Test](Development-and-Test) | [CI](CI)

## Debug and logging controls

Compile-time logging macros are defined in src/meminsight.h.

## Build for development

```bash
autoreconf -fiv
./configure
make
```

Wrapper flow:

```bash
sh cov_build.sh --clean
sh cov_build.sh
sh cov_build.sh --enable-cjson --enable-http-upload --test
```

## TESTME mode

The `-t/--test` option is available in TESTME builds.

Recommended path:

```bash
sh cov_build.sh --test
```

Direct example:

```bash
make clean
make CFLAGS="-DTESTME"
```

## Test fixtures

Fixtures are stored under the `test/` directory (numbered scenario folders), including:

- meminfo and smaps samples, including a negative duplicate-meminfo case
- buddyinfo and pagetypeinfo samples, including variant layouts
- CPU stat samples: `test/10-cpu-stat-sample/` (full aggregate line) and `test/11-cpu-stat-legacy-fields/` (short lines that must zero-fill missing counters)
- bandwidth sample: `test/12-bandwidth-sample/`

Run repository tests with:

```bash
sh test/run_ut.sh
```

## Leak detection scripts

- `scripts/build_memleak.sh`
- `scripts/detect_leak.sh`

See `scripts/README.md` for setup and troubleshooting details.
