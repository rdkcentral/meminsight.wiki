# meminsight (xmeminsight) — Overview

This wiki documents the current `develop` code in this workspace (git HEAD: `af598e3`).

## What it does

`xmeminsight` collects:

- System memory summary fields from `/proc/meminfo`
- Per-process memory statistics by parsing `/proc/<pid>/smaps`
- Per-process CPU/page-fault stats by parsing `/proc/<pid>/stat`

It writes a CSV report per iteration into an output directory.

## Key inputs

- `/proc/meminfo`
- `/proc/<pid>/smaps`
- `/proc/<pid>/stat`
- `/version.txt` (firmware image name; fallback used if missing)
- A network interface (default `eth0`) to fetch the device MAC address

## Key outputs

- CSV files named like:

  `<output_dir>/<MAC>_<TIMESTAMP>_iter<iteration>_meminsight.csv`

- The CSV contains:
  - A small metadata header (firmware name, MAC, timestamp, report version)
  - A meminfo section (selected fields)
  - A process table section

## Where to look in the code

- CLI and default behavior: `src/memstatus.c` (`main()`, `printHelpAndUsage()`)
- Config parsing: `src/memstatus.c` (`parseConfig()`)
- Report writing: `src/memstatus.c` (`collectSystemMemoryStats()`, `saveMeminfo()`, `writeProcessInfo()`)
- Defaults/macros: `src/memstatus.h`
