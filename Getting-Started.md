# Getting Started

## Build

The repository uses Autotools.

```bash
# from the meminsight/ directory
autoreconf -fiv
./configure
make
```

A helper script exists:

```bash
sh cov_build.sh
```

To clean build artifacts:

```bash
sh cov_build.sh --clean
```

## Run (system-wide)

The default run (no flags) is intended as a long-running capture:

- Interval: 900 seconds (15 minutes)
- Iterations: runs indefinitely (prints "indefinitely?: yes")
- Output directory: `/tmp/meminsight`

Example:

```bash
./xmeminsight
```

To run a finite capture, specify `--iterations` and/or `--interval`.

```bash
./xmeminsight --iterations 3 --interval 5
```

## Run (config/whitelist mode)

Provide a `.conf` file with a process whitelist.

```bash
./xmeminsight --config my.conf
```

See the configuration page for details.
