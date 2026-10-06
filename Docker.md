# Docker

## Navigation

[Home](Home) | [Overview](Overview) | [Getting Started](Getting-Started) | [Docker](Docker) | [CLI](CLI) | [Configuration](Configuration) | [Output Format](Output-Format) | [Upload and State](Upload-and-State) | [Development and Test](Development-and-Test) | [CI](CI)

## Purpose

meminsight includes a multi-stage Dockerfile with targets for runtime usage and test execution.

## Build images

From the meminsight repository root:

```bash
# Build runtime image
docker build -t meminsight:latest .

# Build test target (runs fixture tests as part of Docker build target)
docker build --target test -t meminsight:test .
```

## Run meminsight in container

```bash
# Show CLI help
docker run --rm meminsight:latest --help

# Single finite run
docker run --rm meminsight:latest --iterations 1 --interval 0
```

## Persist reports to host

The runtime image is built with cJSON and TESTME support. HTTP upload (`--enable-http-upload`) is not enabled in that image.

By default, reports are generated inside the container filesystem. Mount a host directory whose container path ends in a component containing `meminsight`:

```bash
mkdir -p /tmp/meminsight-reports
docker run --rm \
  -v /tmp/meminsight-reports:/opt/meminsight \
  meminsight:latest \
  --output /opt/meminsight --iterations 1 --interval 0
```

## Run with JSON and optional collectors

```bash
docker run --rm \
  -v /tmp/meminsight-reports:/opt/meminsight \
  meminsight:latest \
  --fmt json --json-pretty --frag --output /opt/meminsight --iterations 2 --interval 10
```

Notes:

- `CPUStat` is collected automatically from `/proc/stat` when available.
- Bandwidth output appears only when required platform bandwidth sysfs sources are available in the container runtime environment.

## Troubleshooting

- No report files on host:
  - Ensure `-v <host_dir>:<container_dir>` is provided.
  - Ensure `--output` points to the mounted container path.
  - The final path component must contain `meminsight`. `--output /reports` is rejected.
- Missing bandwidth section:
  - Expected on non-supported platforms or when bandwidth sysfs nodes are not available in container context.