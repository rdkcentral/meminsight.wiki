# Getting Started

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Development and Test](Development-and-Test) | [CI](CI)

## Build

From the meminsight repository root:

```bash
autoreconf -fiv
./configure
make
```

Alternative wrapper script:

```bash
sh cov_build.sh
```

Clean artifacts:

```bash
sh cov_build.sh --clean
```

## Run (system-wide)

Default run with no flags starts a long capture profile (15-minute interval).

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
- Fragmentation capture: `./meminsight --frag`
- Upload signaling: `./meminsight --upload-enable --upload-interval 3600`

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
