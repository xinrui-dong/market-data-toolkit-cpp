# ADR 0001 - Replace CSV results after a complete write

**Status:** implemented. This record explains the decision already visible
in the [output protection change](https://github.com/xinrui-dong/market-data-toolkit-cpp/commit/7138e5f9cdc02c2aafb127249305c9daafb01642)
and is part of the final project documentation.

## Context

A downstream analysis may reopen a report by a fixed filename. Opening that
file for direct overwrite can truncate the last good result before any new
data has been written. If writing stops partway through, a downstream CSV
reader could accept the truncated series and calculate indicators from
incomplete data. The acceptance check for this failure is recorded under
NFR-01 in the [technical specification](../technical-specification.md).

## Options considered

| Option | Benefit | Cost |
| --- | --- | --- |
| Overwrite the destination directly. | Simple and uses only the destination file. | A failed write can destroy the previous report and leave a partial file at the expected path. |
| Write a temporary file beside the destination, then replace it. | Keeps the previous report in place until the replacement is ready and preserves the existing CLI path. | Requires extra disk space during a write, cleanup and platform-specific replacement behavior. |

## Decision and consequences

File output is staged in a temporary directory beside the destination.
The formatter writes to the temporary file. The file-output module checks
the stream after flushing and closing, rechecks the destination, and then
performs same-volume replacement. Linux and macOS use filesystem rename
and retain the existing POSIX mode bits. Windows uses its native replacement
operation and the directory's access-control rules. Normal return or
exception handling attempts to clean up the temporary output.

The previous complete result remains available when an ordinary write
fails or when replacement is rejected. It might be stale. A calling job
should check the program's exit status before using the path as the result
of the current run. The tests address normal-process failure handling.
Persistence across power loss, simultaneous writers and retention of every
historical report are outside this guarantee. See the
[platform notes](../platforms.md) for the tested filesystem scope.

## Verification

- The [partial-write test](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_atomic_output.cpp#L117-L128)
  first writes a previous result, then writes part of a replacement and
  injects a failure. It checks the old file byte for byte and verifies that
  no temporary output remains in the directory.
- The [replacement failure test](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_atomic_output.cpp#L154-L202)
  checks that a rejected replacement leaves the destination unchanged.
  Windows and POSIX exercise failure using different filesystem mechanisms.
- `cli_end_to_end` checks the corresponding failure status and preservation of
  existing output on rejected input. The release build runs these tests
  through CTest on all three CI platforms.

The [data flow diagram](../data-flow.md) shows where the replacement occurs.
