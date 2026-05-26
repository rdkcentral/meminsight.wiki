# Configuration

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Development and Test](Development-and-Test) | [CI](CI)

## File requirements

- File extension must be `.conf`
- Format is `key=value` (one setting per line)

## Supported keys

- `process_whitelist`: comma-separated process names and/or numeric PIDs
- `output_dir`: report output directory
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
