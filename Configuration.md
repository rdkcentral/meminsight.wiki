# Configuration

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Upload and State](Upload-and-State) | [Development and Test](Development-and-Test) | [CI](CI)

## File requirements

- File extension must be `.conf`
- Format is `key=value` (one setting per line)

## Supported keys

- `process_whitelist`: comma-separated process names and/or numeric PIDs
- `output_dir`: report output directory. The final path component must contain `meminsight` (default `/opt/meminsight`).
- `iterations`: iteration count
- `interval`: interval in seconds
- `log_level`: parsed and stored; runtime verbose output is mainly compile-time macro controlled

## Example

```ini
process_whitelist=myapp,systemd,1234
output_dir=/opt/meminsight
iterations=10
interval=60
log_level=INFO
```

## Whitelist resolution

- Numeric entry: treated as PID
- Non-numeric entry: matched against process names in /proc

## Override rules

In config mode, command-line values for output directory, iterations, and interval override values in the config file.

## CPUStat and Bandwidth behavior

- CPUStat collection is runtime automatic (from `/proc/stat`) and is not controlled by a `.conf` key.
- Bandwidth collection is runtime automatic when supported platform sysfs sources are available; there is no `.conf` key to force-enable unsupported platforms.

## CLI-only controls

These settings are not `.conf` keys:

- `--backup`, `--frag`, `--upload-enable`, `--upload-interval`, `--upload-url`
- `--fmt`, `--json-pretty`, `--top-procs`, `--sort-by`

`--top-procs` and `--sort-by` affect only `--fmt t2`. Backup, upload, and report-format choices are recorded in the configstore or upload marker described in [Upload and State](Upload-and-State).
