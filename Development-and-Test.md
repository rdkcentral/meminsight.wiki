# Development and Test

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Development and Test](Development-and-Test) | [CI](CI)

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

- meminfo samples
- smaps samples
- buddyinfo samples
- pagetypeinfo samples

Run repository tests with:

```bash
sh test/run_ut.sh
```

## Leak detection scripts

- `scripts/build_memleak.sh`
- `scripts/detect_leak.sh`

See `scripts/README.md` for setup and troubleshooting details.
