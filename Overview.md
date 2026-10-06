# Overview

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Upload and State](Upload-and-State) | [Development and Test](Development-and-Test) | [CI](CI)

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

- CSV reports (default), report schema version 1.4.0
- JSON reports when built with cJSON support and run with `--fmt json`
- T2 reports (`{"Report":[...]}`) when built with cJSON support and run with `--fmt t2`
- Persistent run state in `<output-dir>/.meminsight_configstore`
- Pre-run backup of existing reports in the output directory
- Upload marker and in-progress sentinel under `/tmp` when `--upload-enable` is used
- Direct HTTP upload of `*.t2.json` files when the binary is built with `--enable-http-upload`, `--fmt t2` is selected, and an upload URL is resolved

Current binary version is 1.3.0.

See [Output Format](Output-Format) for report structures and [Upload and State](Upload-and-State) for backup, configstore, and upload behavior.

## Output directory rule

The final path component of the output directory must contain the substring `meminsight`. The default directory is `/opt/meminsight`.

## Primary implementation files

- src/meminsight.c
- src/meminsight.h
