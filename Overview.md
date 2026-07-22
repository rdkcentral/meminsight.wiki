# Overview

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Development and Test](Development-and-Test) | [CI](CI)

## What meminsight does

meminsight collects and reports:

- System memory fields from /proc/meminfo
- System CPU raw counters from /proc/stat (aggregate cpu line)
- Per-process memory statistics from /proc/<pid>/smaps or /proc/<pid>/smaps_rollup
- Per-process faults and CPU stats from /proc/<pid>/stat
- Optional fragmentation information from /proc/pagetypeinfo (preferred) or /proc/buddyinfo
- Optional DDR bandwidth data when platform files are available

## Runtime modes

- System-wide mode: scans processes directly from /proc
- Config mode: focuses on a configured process whitelist
- Test mode (TESTME build): runs against fixture files

## Key inputs

- /proc/meminfo
- /proc/stat
- /proc/<pid>/smaps and /proc/<pid>/smaps_rollup
- /proc/<pid>/stat
- /proc/pagetypeinfo and /proc/buddyinfo (when --frag is used)
- /sys/class/aml_ddr/mode and /sys/class/aml_ddr/bandwidth (when available)
- /version.txt and /etc/device.properties for report metadata

## Key outputs

- CSV reports (default)
- JSON reports when built with cJSON support and run with --fmt json
- Upload/state marker files under /tmp when upload flags are enabled

See [Output Format](Output-Format) for detailed structures and naming.

## Primary implementation files

- src/meminsight.c
- src/meminsight.h
