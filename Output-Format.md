# Output Format

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Upload and State](Upload-and-State) | [Development and Test](Development-and-Test) | [CI](CI)

## File naming

Each iteration writes one report file:

`<output_dir>/<MAC>_<TIMESTAMP>_iter<iteration>_meminsight.<csv|json|t2.json>`

- `<MAC>` is device MAC without separators
- `<TIMESTAMP>` format is `YYYYMMDDHHMMSS` (local time)
- CSV suffix is `meminsight.csv`
- JSON suffix is `meminsight.json`
- T2 suffix is `meminsight.t2.json`

Current report schema version (`REPORT_VERSION`) is `1.4.0`. Current binary version (`MEMINSIGHT_VERSION`, written to the configstore) is `1.3.0`.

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

`FIRMWARE_NAME,MAC_ADDRESS,TIMESTAMP,UPTIME,KERNEL_VERSION,REPORT_VERSION,ITERATION,RUN_ITERATIONS,RUN_INTERVAL,RUN_ID,BACKUP_ARG_PASSED,BACKUP_COUNT`

`BACKUP_ARG_PASSED` is `1` when `-b`/`--backup` was passed and `0` otherwise. `BACKUP_COUNT` is the effective backup count (default `30`). `RUN_ID` is `<epoch seconds><pid><two-digit random suffix>`.

### CPUStat section (CSV)

Section header:

`CPUStat:`

Columns:

`USER,NICE,SYSTEM,IDLE,IOWAIT,IRQ,SOFTIRQ,STEAL,GUEST,GUEST_NICE`

Notes:

- Values are raw cumulative kernel tick counters from the aggregate `cpu` line in `/proc/stat`. meminsight does not convert these CSV or JSON counters into percentages.
- A line is accepted when it has at least the first four counters (`user`, `nice`, `system`, `idle`). Missing trailing counters are written as `0`, so the section always has ten columns.
- The section is omitted if `/proc/stat` is unavailable or the aggregate `cpu` line has fewer than four counters.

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
- `BACKUP_ARG_PASSED` and `BACKUP_COUNT`
- `meminfo`: key/value object for `/proc/meminfo`
- `cpu_stat`: object with `user`, `nice`, `system`, `idle`, `iowait`, `irq`, `softirq`, `steal`, `guest`, `guest_nice`
- `fragmentation`: object (when `--frag` is enabled and source data is available)
- `bandwidth`: object with `total_bandwidth` and `usage_percentage` (when source data is available)
- `processes`: per-process entries, including a synthetic totals row

## JSON output

JSON is available when built with cJSON support and invoked using:

```bash
./meminsight --fmt json
```

Use `--json-pretty` for formatted JSON or T2 output.

## T2 report

`--fmt t2` writes one JSON document per iteration:

```json
{"Report":[{"Profile_Name":"MEMINSIGHT_REPORT"},{"Profile":"RDKB"},"..."]}
```

Each array element is a single key/value object. String values are used for counters. Top-level fields include:

- `Profile_Name` (`MEMINSIGHT_REPORT`), `Profile` (`RDKB`)
- `mac`, `Version` (firmware image name)
- `device.model`, `device.version`, `device.environment`, split from the firmware name on `_` (first token, second token, remainder)
- `Time` (`YYYY-MM-DD HH:MM:SS`), `Date` (`YYYY-MM-DD`), `Uptime`, `Iteration`

`meminfo.<field>` entries are included for this subset when present in `/proc/meminfo`: `MemTotal`, `MemFree`, `MemAvailable`, `Buffers`, `Cached`, `SwapCached`, `Active(anon)`, `Inactive(anon)`, `Active(file)`, `Inactive(file)`, `SwapTotal`, `SwapFree`, `AnonPages`, `Mapped`, `Shmem`, `Slab`, `KernelStack`, `VmallocUsed`, `CmaFree`, `CmaTotal`.

`cpu_stats` includes raw `user`, `system`, `idle`, and `iowait`, plus `delta_user`, `delta_system`, `delta_idle`, `delta_total`, and `cpu_percent`. Deltas and `cpu_percent` are `0` on the first iteration. Later iterations use the previous sample from the same process.

When `--frag` is enabled, fragmentation is flattened under `fragmentation.*` keys (`source`, `path`, optional `rows.<n>.*`, and parse status when the source cannot be read).

Processes are limited by `--top-procs` (default 5) and ordered by `--sort-by` (default `RSS`). Each selected process contributes `<name>.PID`, `<name>.RSS`, `<name>.PSS`, `<name>.SHARED_CLEAN`, `<name>.PRIVATE_CLEAN`, `<name>.PRIVATE_DIRTY`, `<name>.SWAP_PSS`, `<name>.CPU_TIME`, `<name>.MIN_FAULTS`, `<name>.MAJ_FAULTS`, `<name>.delta_cpu_time`, `<name>.delta_min_faults`, and `<name>.delta_maj_faults`. The T2 document does not include the bandwidth section.

## Metadata and state context

Report metadata includes firmware, MAC, timestamp, uptime, kernel version, report version, run identifiers, and backup fields.

Run state, backup archives, and upload handoff are described in [Upload and State](Upload-and-State).
