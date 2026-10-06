# Getting Started

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Upload and State](Upload-and-State) | [Development and Test](Development-and-Test) | [CI](CI)

## Build

From the meminsight repository root:

```bash
autoreconf -fiv
./configure
make
```

JSON, T2, and HTTP upload are optional configure features:

```bash
./configure --enable-cjson
./configure --enable-cjson --enable-http-upload
```

Alternative wrapper script:

```bash
sh cov_build.sh
sh cov_build.sh --enable-cjson
sh cov_build.sh --enable-cjson --enable-http-upload
```

Clean artifacts:

```bash
sh cov_build.sh --clean
```

## Run (system-wide)

A run with no flags continues until the process is stopped and samples every 15 minutes (900 seconds). Reports record `RUN_ITERATIONS` as 48. Passing `--iterations` or `--interval` switches to a finite capture.

The output directory's final path component must contain `meminsight`. The default is `/opt/meminsight`.

```bash
./meminsight
```

Finite run example:

```bash
./meminsight --iterations 3 --interval 5
```

Custom output directory example:

```bash
./meminsight --output /tmp/meminsight --iterations 3
```

## Run (config mode)

```bash
./meminsight --config my.conf
```

See [Configuration](Configuration) for config syntax and precedence rules.

## Optional modes

- JSON output (build with cJSON support): `./meminsight --fmt json --json-pretty`
- T2 output (same build): `./meminsight --fmt t2 --json-pretty --top-procs 5 --sort-by RSS`
- Fragmentation capture: `./meminsight --frag`
- Upload signaling: `./meminsight --upload-enable --upload-interval 3600`
- Direct T2 HTTP upload (also build with `--enable-http-upload`): `./meminsight --fmt t2 --upload-enable --upload-url https://example.invalid/t2`

## Verify CPUStat and Bandwidth in output

Generate one quick sample:

```bash
./meminsight --iterations 1 --interval 0 --output /tmp/meminsight
```

Check section presence in CSV:

```bash
grep -n "^CPUStat:" /tmp/meminsight/*_meminsight.csv
grep -n "^Bandwidth:" /tmp/meminsight/*_meminsight.csv
```

`CPUStat` is expected on Linux systems with readable `/proc/stat`.
`Bandwidth` appears only on platforms exposing supported DDR bandwidth sysfs nodes.
