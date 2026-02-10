# Development & Test

## Debug/logging macros

Most informational/debug printing is controlled by compile-time macros in `src/memstatus.h`:

- `PRINT_INFO`, `PRINT_DBG_*` are currently compiled out unless those `#if` blocks are changed.

## TESTME build (test mode)

The CLI help mentions `-t/--test`, but this option is only *parsed* when compiled with `-DTESTME`.

Build a TESTME binary:

```bash
make clean
make CFLAGS="-DTESTME"
```

Then run with sample files:

```bash
./xmeminsight --test tst/meminsight_testSmap.txt tst/meminsight_testMeminfo.txt
```

## Test fixtures in this repo

The `tst/` directory contains sample inputs used for test mode:

- `tst/meminsight_testSmap.txt`
- `tst/meminsight_testSmap2.txt`
- `tst/meminsight_testSmapNoSwap.txt`
- `tst/meminsight_testMeminfo.txt`
- `tst/meminsight_testMeminfo2.txt`

The test-mode code also contains a linked-list ordering self-test (`testList()`), compiled under `-DTESTME`.
