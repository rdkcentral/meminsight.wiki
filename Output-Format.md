# Output Format

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Development and Test](Development-and-Test) | [CI](CI)

## File naming

Each iteration writes one report file:

`<output_dir>/<MAC>_<TIMESTAMP>_iter<iteration>_meminsight.<csv|json>`

- `<MAC>` is device MAC without separators
- `<TIMESTAMP>` format is `YYYYMMDDHHMMSS`

## CSV report sections

1. Metadata header and values row
2. Meminfo field header and values row
3. CPUStat section (raw aggregate /proc/stat counters)
4. Optional sections:
	- Fragmentation (when `--frag` is enabled)
	- Bandwidth (when platform data is available)
5. Process table sorted by descending PSS
6. Totals row

### Metadata columns

`FIRMWARE_NAME,MAC_ADDRESS,TIMESTAMP,UPTIME,KERNEL_VERSION,REPORT_VERSION,ITERATION,RUN_ITERATIONS,RUN_INTERVAL,RUN_ID`

### CPUStat section (CSV)

Section header:

`CPUStat:`

Columns:

`USER,NICE,SYSTEM,IDLE,IOWAIT,IRQ,SOFTIRQ,STEAL,GUEST,GUEST_NICE`

Notes:

- Values are raw cumulative kernel tick counters from the aggregate `cpu` line in `/proc/stat`.
- The section is omitted if `/proc/stat` is unavailable or cannot be parsed.

### Bandwidth section (CSV)

Section header:

`Bandwidth:`

Columns:

`TotalBandwidth,UsagePercentage`

Notes:

- Data is read from platform DDR bandwidth sysfs interfaces.
- The section is emitted only when bandwidth source files are available and parseable.

The process section includes columns such as:

`PID,EXE,RSS,PSS,SHARED_CLEAN,PRIVATE_CLEAN,PRIVATE_DIRTY,SWAP_PSS,MIN_FAULTS,MAJ_FAULTS,CPU_TIME`

`CPU_TIME` is the per-process combined user+system CPU time from `/proc/<pid>/stat`.

## JSON structure highlights

When `--fmt json` is used, JSON includes the same logical data as CSV, with structured keys:

- Root metadata fields (firmware, MAC, timestamp, uptime, kernel, versions, run identifiers)
- `meminfo`: key/value object for `/proc/meminfo`
- `cpu_stat`: object with `user`, `nice`, `system`, `idle`, `iowait`, `irq`, `softirq`, `steal`, `guest`, `guest_nice`
- `fragmentation`: object (when `--frag` is enabled and source data is available)
- `bandwidth`: object with `total_bandwidth` and `usage_percentage` (when source data is available)
- `processes`: per-process entries

## JSON output

JSON is available when built with cJSON support and invoked using:

```bash
./meminsight --fmt json
```

Use `--json-pretty` for formatted JSON output.

## Metadata and state context

Report metadata includes firmware, MAC, timestamp, uptime, kernel version, report version, and run identifiers.

When upload signaling is enabled, related state files are written under /tmp.
