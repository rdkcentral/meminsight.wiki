# Upload and State

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Upload and State](Upload-and-State) | [Development and Test](Development-and-Test) | [CI](CI)

## Configstore

Every run writes or updates `<output-dir>/.meminsight_configstore` before capture starts. The file is mode `0640`. If every stored key already matches the current run, the file is left unchanged. meminsight does not delete it.

Keys:

```
UPTIME
KERNEL_VERSION
MEMINSIGHT_VERSION
REPORT_VERSION
RUN_ITERATIONS
RUN_INTERVAL
RUN_ID
OUTPUT_FORMAT
OUTPUT_DIR
BACKUP_ENABLED
BACKUP_COUNT
BACKUP_BASE
FRAGMENTATION_ENABLED
```

`OUTPUT_FORMAT` is `csv`, `json`, or `t2`. `BACKUP_ENABLED` is written as `1`. `BACKUP_BASE` is `backup`. `FRAGMENTATION_ENABLED` is `1` only when `--frag` is set. Upload URL and upload interval are not stored here.

## Pre-run backup

When the output directory already exists, meminsight applies a backup policy before the new run:

- JSON mode (`--fmt json`) considers regular files ending in `.json`.
- CSV mode and T2 mode consider regular files ending in `.csv`.
- Hidden files, including the configstore, and non-matching reports are left in place.
- If the matching count is less than or equal to the backup count, all of those files move into `<timestamp>_<RUN_ID>_backup`.
- If the count is higher, the newest `N` files move into that directory and the older matching files are deleted.
- `N` defaults to 30. `-b`/`--backup` sets it in the range 1–100.
- Backup is best-effort. A partial failure is logged and the run continues when the output directory is still usable.
- A missing output directory is created with mode `0755`. Creation is one directory level only.

## In-progress sentinel

`/tmp/.meminsight_inprogress` is created when the capture loop starts and removed when the run finishes, including handled error exits.

## Marker-based upload

`--upload-enable` publishes `/tmp/.meminsight_upload` after the configstore is written and before capture begins. `--upload-interval` requires `--upload-enable`.

The marker is key=value text:

```
CONFIGSTORE_PATH=<output-dir>/.meminsight_configstore
RUN_ID=<run id>
UPLOAD_ENABLED=1
UPLOAD_INTERVAL=<seconds>
```

A platform upload service can watch that path, read `OUTPUT_DIR` and run identity from the configstore, and use `UPLOAD_INTERVAL` from the marker. meminsight does not remove the marker.

## Direct T2 HTTP upload

This path is compiled in with `--enable-http-upload` (or `sh cov_build.sh --enable-cjson --enable-http-upload`).

At the end of a run, meminsight POSTs each `*.t2.json` file in the output directory when all of the following are true:

- `--upload-enable` was passed
- `--fmt t2` is the active format
- an upload URL was resolved

URL order is `--upload-url`, then the `MEMINSIGHT_UPLOAD_URL` environment variable. With no URL, `g_uploadUrl` stays unset and only the marker path is used.

The client uses `GetConfigFile` to supply a PKCS#12 passphrase to `curl` without placing it on the process command line. Certificate selection, first match wins:

1. `/opt/certs/devicecert_1.pk12` with passphrase file `/tmp/.cfgDynamicxpki`
2. `/opt/certs/devicecert_2.pk12` with `/tmp/.cfgDynamicxpki`
3. `/nvram/certs/devicecert_1.pk12` with `/tmp/.cfgDynamicxpki`
4. `/nvram/certs/devicecert_2.pk12` with `/tmp/.cfgDynamicxpki`
5. `/etc/ssl/certs/staticXpkiCrt.pk12` with `/tmp/.cfgStaticxpki`

If none of those certificates exist, upload is skipped and the report files remain. HTTP 200 deletes the uploaded `*.t2.json` file. Any other result leaves the file in the output directory. URLs containing quotes, backticks, `$`, backslash, or newlines are rejected.
