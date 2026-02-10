# Output Format

## File naming

Each iteration writes one CSV file:

`<output_dir>/<MAC>_<TIMESTAMP>_iter<iteration>_meminsight.csv`

- `<MAC>` is read from the configured interface (default `eth0`), without separators.
- `<TIMESTAMP>` uses `YYYYMMDDHHMMSS`.

## CSV structure

### 1) Metadata

The file starts with:

- Header: `FIRMWARE_NAME,MAC_ADDRESS,TIMESTAMP,REPORT_VERSION`
- Values row

Firmware name is taken from `/version.txt` (falls back to a default string if missing).

### 2) Meminfo section

The tool writes a `/proc/meminfo` section consisting of:

- A header line listing selected fields
- A value line listing those fields’ values

The selected fields are:

- `MemTotal`, `MemFree`, `MemAvailable`, `Buffers`, `Cached`, `SwapCached`
- `Active(anon)`, `Inactive(anon)`, `Active(file)`, `Inactive(file)`
- `SwapTotal`, `SwapFree`, `AnonPages`, `Mapped`, `Shmem`, `Slab`, `KernelStack`
- `VmallocUsed`, `CmaFree`, `CmaTotal`

### 3) Process table

System-wide mode prints:

`PID,EXE,RSS,PSS,SHARED_CLEAN,PRIVATE_CLEAN,PRIVATE_DIRTY,SWAP_PSS,MAJ_FAULTS,CPU_TIME`

Rows are written in descending `PSS` order.

A final totals row is written:

`0,Total,<rssTotal>,<pssTotal>,<shared_clean_total>,<private_clean_total>,<private_dirty_total>,<swap_pss_total>,0,0,0`

Config mode uses a slightly different header and totals row formatting (see `handleConfigMode()` in `src/memstatus.c`).
