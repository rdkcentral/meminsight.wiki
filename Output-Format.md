# Output Format

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Development and Test](Development-and-Test) | [CI](CI)

## File naming

Each iteration writes one report file:

`<output_dir>/<MAC>_<TIMESTAMP>_iter<iteration>_meminsight.<csv|json>`

- `<MAC>` is device MAC without separators
- `<TIMESTAMP>` format is `YYYYMMDDHHMMSS`

## CSV report sections

1. Metadata header and values row
2. Meminfo field header and values row
3. Process table sorted by descending PSS
4. Totals row
5. Optional sections:
	- Fragmentation (when `--frag` is enabled)
	- Bandwidth (when platform data is available)

The process section includes columns such as:

`PID,EXE,RSS,PSS,SHARED_CLEAN,PRIVATE_CLEAN,PRIVATE_DIRTY,SWAP_PSS,MIN_FAULTS,MAJ_FAULTS,CPU_TIME`

## JSON output

JSON is available when built with cJSON support and invoked using:

```bash
./meminsight --fmt json
```

Use `--json-pretty` for formatted JSON output.

## Metadata and state context

Report metadata includes firmware, MAC, timestamp, uptime, kernel version, report version, and run identifiers.

When upload signaling is enabled, related state files are written under /tmp.
