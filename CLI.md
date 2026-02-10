# CLI Reference

The authoritative help text is printed by running:

```bash
./xmeminsight --help
```

## Options (from current code)

- `-a`, `--all`
  - Include kernel threads in process monitoring
- `-c`, `--config <file>`
  - Run in config mode using a configuration file (must end with `.conf`)
- `-o`, `--output <directory>`
  - Output directory for generated CSV files (default: `/tmp/meminsight`)
- `--interval <seconds>`
  - Interval between iterations (overrides config values)
- `--iterations <count>`
  - Number of iterations (overrides config values)
- `-h`, `--help`
  - Print help
- `-t`, `--test <smapsFile> <meminfoFile>`
  - Test mode using supplied sample files

Note: `--test` is only accepted when the binary is compiled with `-DTESTME` (see Development & Test).

## Precedence

Command line values override configuration file values, which override built-in defaults.

## Examples

```bash
# include kernel threads
./xmeminsight --all

# finite run (system-wide)
./xmeminsight --iterations 2 --interval 10

# config mode
./xmeminsight --config my.conf --iterations 3 --interval 60

# write reports to a custom output directory
./xmeminsight --output /var/log/meminsight --iterations 3
```
