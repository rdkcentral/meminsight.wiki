# CLI

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Development and Test](Development-and-Test) | [CI](CI)

The authoritative reference is the binary help output:

```bash
./meminsight --help
```

## Core options

- `-a`, `--all`: include kernel threads in process monitoring
- `-c`, `--config <file>`: run in config mode using a .conf file
- `-o`, `--output <directory>`: output directory for report files (default from build macro)
- `--interval <seconds>`: delay between iterations
- `--iterations <count>`: number of iterations to run
- `-s`, `--smaps`: force /proc/<pid>/smaps (disable smaps_rollup auto-detection)
- `-h`, `--help`: print usage and exit

## Optional feature flags

- `--upload-enable`: enable upload marker/state flow
- `--upload-interval <seconds>`: upload cadence (requires --upload-enable)
- `--frag`: enable fragmentation collection

## Automatic collectors (no dedicated flag)

- CPUStat collection is attempted each iteration from `/proc/stat`.
- Bandwidth collection is attempted when platform DDR bandwidth files are available.
- If either source is unavailable or unparsable, that section is omitted while the report continues.

## JSON options (ENABLE_CJSON build)

- `--fmt <csv|json>`
- `--json-pretty` (requires `--fmt json`)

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
```
