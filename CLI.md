# CLI

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Upload and State](Upload-and-State) | [Development and Test](Development-and-Test) | [CI](CI)

The authoritative reference is the binary help output:

```bash
./meminsight --help
```

## Core options

- `-a`, `--all`: include kernel threads in process monitoring
- `-c`, `--config <file>`: run in config mode using a .conf file
- `-o`, `--output <directory>`: output directory for report files (default `/opt/meminsight`). The final path component must contain `meminsight`.
- `-b`, `--backup <count>`: newest matching reports moved into the pre-run backup directory (default 30, allowed range 1–100)
- `--interval <seconds>`: delay between iterations
- `--iterations <count>`: number of iterations to run
- `-s`, `--smaps`: force /proc/<pid>/smaps (disable smaps_rollup auto-detection)
- `-h`, `--help`: print usage and exit

Passing `--interval` or `--iterations` ends the default indefinite run and uses a finite capture.

## Optional feature flags

- `--upload-enable`: publish `/tmp/.meminsight_upload`. The configstore is written on every run, with or without this flag.
- `--upload-interval <seconds>`: upload cadence recorded in the marker (requires `--upload-enable`)
- `--upload-url <url>`: T2 HTTP endpoint. The option is active in binaries built with `--enable-http-upload`. When it is omitted, that build uses `MEMINSIGHT_UPLOAD_URL` if the variable is set.
- `--frag`: enable fragmentation collection
- `--top-procs <N>`: limit the T2 process section to N processes (default 5). `0` includes every collected process.
- `--sort-by <field>`: T2 process sort field. Accepted values are `RSS` (default), `PSS`, `CPU_TIME`, and `delta_cpu_time`.

## Automatic collectors (no dedicated flag)

- CPUStat collection is attempted each iteration from `/proc/stat`.
- Bandwidth collection is attempted when platform DDR bandwidth files are available.
- If either source is unavailable or unparsable, that section is omitted while the report continues.

## JSON and T2 options (ENABLE_CJSON build)

- `--fmt <csv|json|t2>`
- `--json-pretty` (requires `--fmt json` or `--fmt t2`)

`t2` writes a T2 telemetry document. See [Output Format](Output-Format). If cJSON support is not compiled in, or `libcjson` cannot be loaded at runtime, `--fmt json` and `--fmt t2` fall back to CSV.

## Test mode (TESTME build)

- `-t`, `--test <smapsFile> <meminfoFile> [buddyinfoFile] [pagetypeinfoFile] [statFile] [bandwidthFile]`

## Precedence

Command-line values override configuration file values, which override built-in defaults.

## Examples

```bash
./meminsight --all
./meminsight --iterations 2 --interval 10
./meminsight --config my.conf --iterations 3 --interval 60
./meminsight --output /var/log/meminsight --iterations 3
./meminsight --upload-enable --upload-interval 3600
./meminsight --frag --iterations 1
./meminsight --backup 10 --iterations 1 --interval 0
./meminsight --fmt t2 --top-procs 10 --sort-by PSS --iterations 2 --interval 60
```
