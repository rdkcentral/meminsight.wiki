# Configuration (.conf)

## File requirements

- The config file must end with `.conf`.
- Format is simple `key=value` per line.

## Supported keys (from parseConfig)

- `process_whitelist`
  - Comma-separated list of process names and/or numeric PIDs.
  - Example: `process_whitelist=myapp,systemd,1234`
- `output_dir`
  - Output directory for CSV files.
- `iterations`
  - Number of iterations.
- `interval`
  - Interval in seconds.
- `log_level`
  - Stored in config struct; current code’s logging output is primarily controlled by compile-time debug macros.

## Example

```ini
process_whitelist=myapp,systemd,1234
output_dir=/tmp/meminsight
iterations=10
interval=60
log_level=INFO
```

## How whitelist entries are resolved

- If the entry is numeric, it is treated as a PID.
- Otherwise, the code scans `/proc/<pid>/comm` looking for an exact name match.

## CLI overrides

In config mode, CLI arguments can override `output_dir`, `iterations`, and `interval`.
