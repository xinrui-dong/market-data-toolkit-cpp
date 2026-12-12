# Technical specification and traceability

Market Data Toolkit prepares one historical price or exchange-rate series for
basic quantitative analysis. A researcher can check the sequence, calculate
simple returns and trailing averages, and trace each result to the original
observation date. The scope is a C++17 command-line program for local CSV
files. Live data acquisition, trading, and multi-asset alignment are outside
the project scope.

This specification consolidates the requirements and the checks used in the
project. The initial task set the scope. Detailed failure cases and acceptance
conditions were refined as the implementation developed. For example, the
duplicate-date task specifies an input, an exit code, a diagnostic and which
file must survive. That gives a reviewer a concrete way to check a proposed
change from Codex.

## Reading the evidence

The [CI workflow](https://github.com/xinrui-dong/market-data-toolkit-cpp/actions/workflows/ci.yml)
runs the following checks on Ubuntu, macOS and Windows. On Windows the build,
CTest, benchmark and documentation targets run inside the step named
`Run the complete Windows verification script`. Use the workflow run for
the exact commit under review. Application and data-processing test links
point to the frozen homework tag. Documentation verification is maintained
separately for the final project.

| CI key | Check |
| --- | --- |
| Build | Configure and build a C++17 Release configuration with CMake and bundled dependencies. |
| Core build | On Ubuntu, compile the CLI from a fresh export of the core sources and run the ECB reference verification against that executable. |
| CTest | Run doctest cases, the direct source-boundary check, CLI checks, the real-data reference and output validators. CTest treats an empty test set as an error. |
| Sanitizers | Run CTest on an Ubuntu Clang Debug build with AddressSanitizer and UndefinedBehaviorSanitizer. An instrumented test or a sanitizer report can fail the job. |
| ECB | Run `Check the real EUR/USD example` separately. The same calculation is also covered by `real_market_example` in CTest. |
| Bench | Run `run_benchmarks` and validate the resulting JSON. |
| Docs | Run `docs` to generate Doxygen HTML and check local links, anchors and embedded assets. Pages publishes after the Release jobs and the sanitizer job pass. |

The benchmark calibration minimum is 0.20 seconds on Windows and 0.02
seconds elsewhere. Windows CI recorded a zero CPU time in a short repetition.
Both methods now use the longer minimum on Windows, and the same validator
still rejects zero or malformed timings.

## Functional requirements

| ID | Requirement and acceptance condition | Test or check | CI |
| --- | --- | --- | --- |
| FR-01 | Accept a nonempty two-column `date,close` CSV. Keep the original row order and accept the documented whitespace, CRLF and leading BOM. | [CSV reading and permitted formatting](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_core.cpp#L98-L116). | CTest |
| FR-02 | Reject malformed rows, invalid calendar dates, nonfinite or nonpositive prices, and duplicate or decreasing dates. A duplicate date gives exit code 1 and a line diagnostic, emits no success CSV, and leaves the previous output intact. | [Parser rejection cases](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_core.cpp#L117-L169) and the [duplicate-date and invalid-price cases in cli_end_to_end](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_cli.cmake#L171-L191). | CTest |
| FR-03 | Calculate adjacent simple returns. Prices 100 and 110 give a return of 0.10 on the second row. | [Hand-calculated returns](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_core.cpp#L191-L197) and [real_market_example](market-example.md). | CTest, ECB |
| FR-04 | Select either trailing SMA implementation. With prices 100, 110, 99 and 108 and window 3, the first complete results are 103 and about 105.6667. Reject windows outside the supported range. | [Hand-calculated and boundary-window cases](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_core.cpp#L198-L211) and [real_market_example](market-example.md). | CTest, ECB |
| FR-05 | Emit `date,close,simple_return,sma` with one row per input observation. The first return and the first `W - 1` SMA cells stay empty. | [Output alignment test](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_core.cpp#L279-L302), [CLI output check](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_cli.cmake#L84-L97) and [real_market_example](market-example.md). | CTest, ECB |
| FR-06 | Write to standard output by default or to `--output` when requested. An invalid argument returns 2. Refuse to overwrite the input or use an output directory or symbolic link as a file. | [CLI argument and output mode checks](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_cli.cmake#L99-L159) and [protected destination checks](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_cli.cmake#L200-L286). | CTest |

## Technical requirements

| ID | Requirement and acceptance condition | Test or check | CI |
| --- | --- | --- | --- |
| NFR-01 | Replace a result file only after a complete write. If writing fails or replacement is rejected, keep the previous complete file. After a simulated ordinary write failure, remove the temporary output. | [Atomic-output creation, replacement and failure tests](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_atomic_output.cpp#L90-L202) and [ADR 0001](adr/0001-csv-file-replacement.md). | CTest |
| NFR-02 | Check numerical results against known values and a separate implementation. The ECB fixture has 22 observations and both C++ outputs must agree with the Decimal reference within the stated tolerance. | [Reference checker](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/scripts/check_market_example.py#L53-L95) and [numerical stress cases](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_core.cpp#L212-L278). | CTest, ECB |
| NFR-03 | The default rolling SMA takes `O(N)` total work and `O(W)` extra queue space. Compare it with direct recomputation on identical workloads. | [Complexity argument and timing scope](algorithms.md) and [benchmark implementation](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/benchmarks/benchmark_core.cpp). Complexity follows from the queue operations. The benchmark measures the comparison on sampled workloads. | Bench |
| NFR-04 | Run both methods on 42 configured workloads with three raw repetitions per workload by default. Reject missing, duplicate, zero or malformed measurements. | `benchmark_json_validation` and the [actual benchmark-output validator](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/cmake/check_benchmark.cmake). Valid output includes 126 raw records plus aggregate rows. | CTest, Bench |
| NFR-05 | A clean checkout builds and runs on Linux, macOS and Windows with the documented toolchains. Verify pinned dependency archives before use. The core-source export also builds and passes the ECB check on Ubuntu. | [CMake dependency declarations](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/CMakeLists.txt#L30-L81), [platform commands](platforms.md) and the [reduced-source build](data-flow.md). | Build, Core build, CTest, Sanitizers |
| NFR-06 | Generate browsable API documentation. Missing local files, HTML anchors and files referenced by embedded objects must fail verification. | `documentation_link_validation` and generated HTML verification from the `docs` target. The [SVG validation task](documentation-validation-change.md) gives the regression cases and expected exit statuses. | CTest, Docs |
| NFR-07 | Keep direct CLI, test and benchmark dependencies out of `course_core`. Keep direct file and stream I/O out of the indicator implementation and CSV/indicator operations out of the file replacement implementation. | [Source boundary acceptance criteria](data-flow.md) and `architecture_boundary_check`. | CTest |

The [project overview](final-project.md) explains how changes were reviewed
using these checks. The [benchmark results](benchmark-results.md) separate
SMA CPU time from observed time for a complete command. The whole-command
measurements describe the tested workload. Power-loss recovery is outside
the file replacement guarantee.
