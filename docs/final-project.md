# Final project overview

Market Data Toolkit is a C++17 command-line program for inspecting the history
of one asset or exchange-rate series. It checks the source data before computing
price changes and a trailing average. The output keeps the observation date
beside each result so an analyst can trace it back to the input row.

For review, start with the [requirements and test matrix](technical-specification.md).
The [SVG validation task](documentation-validation-change.md) links the
acceptance criteria and first failing tests recorded before the fix, and
marks the implementation notes added for final review.
The [engineering retrospective](engineering-retrospective.md) traces
that change and a Windows CI failure from discovery to verification.

| Course criterion | Where to find the evidence |
| --- | --- |
| Requirements analysis (5 points) | [Functional and technical requirements](technical-specification.md), with acceptance criteria, named checks and CI steps. |
| Software architecture (5 points) | [Data flow and module boundaries](data-flow.md), the [alternative SMA designs](algorithms.md) and the [file output decision](adr/0001-csv-file-replacement.md). |
| Software engineering practice (20 points) | [Task and acceptance criteria](documentation-validation-change.md), [review evidence](engineering-retrospective.md), [platform verification](platforms.md) and the [CI workflow](https://github.com/xinrui-dong/market-data-toolkit-cpp/actions/workflows/ci.yml). |
| C++ implementation (20 points) | Reproduction commands below, the [usage guide](usage.md) and the [ECB example checked against Python Decimal](market-example.md). |

## Requirements

All requirements listed below are implemented. The input is a local CSV for a
single series with a consistent quotation and price basis. Data acquisition,
corporate-action adjustment, trade execution and backtesting are outside scope.

| Functional requirement | Acceptance check |
| --- | --- |
| Read and validate a `date,close` CSV. | Dates must be valid and strictly increasing. Prices must be finite and positive. A malformed record reports its line number. |
| Compute adjacent simple price returns. | Input prices of 100 and 110 give a return fraction of 0.10 on the second row. |
| Compute a trailing SMA using either algorithm. | The user can select `naive` or `rolling`. For 100, 110, 99 and 108 with window 3, both produce complete averages of 103 and approximately 105.6667. |
| Export one row per observation. | The first return and the first `window - 1` SMA cells are empty. The output keeps the original row order. |

| Technical requirement | Acceptance check |
| --- | --- |
| Build in another environment. | CMake uses bundled dependencies with checked hashes. CI builds on Ubuntu, macOS and Windows. |
| Keep computation independently verifiable. | CTest exercises invalid inputs, hand-calculated results and the [ECB EUR/USD example](market-example.md), which uses an independent Decimal reference. |
| Keep the default SMA calculation linear in the number of observations. | The rolling queue processes each price a bounded number of times and uses extra workspace proportional to the window size. |
| Compare algorithms on the same workload. | The benchmark uses identical data, window sizes and timing boundaries, and validates the raw measurements. |
| Handle file output failures. | File output is staged before replacement. Tests cover preserving existing results on a failed write or replacement. |

## Architecture and algorithm choice

`main.cpp` reads the CLI options and coordinates the work. `core.cpp` parses
and validates the input into `PriceRecord` values, then formats the aligned
output. `indicators.cpp` computes returns and SMA from a price vector. It has
no file I/O, so the CLI, tests and benchmarks can call the same functions.
`atomic_output.cpp` handles the final replacement when output goes to a file.

The direct SMA sums each complete window from scratch. For `n` prices and window
`w`, its total time is `O(n + (n - w + 1) * w)`. The rolling SMA caches sums in a
two-stack queue. Each price transfers between stacks at most once, so total
time is `O(n)` and the queue uses `O(w)` extra space. Both methods use
compensated summation to reduce rounding error.

The rolling method is the default because its total work grows linearly even
for large windows. The simpler method is useful as a reference and can be faster
for small windows. For example, the recorded macOS run with 65,536 prices favored
the direct method at window 2 and the rolling method at window 100. The crossover
depends on the machine and data. See the [benchmark results](benchmark-results.md)
and [algorithm details](algorithms.md).

## Task specification and verification

I chose the topic and defined the input, output and acceptance criteria.
For the four-price CLI exercise, I calculated the expected returns and SMA
before running the program. I ran the valid CSV case and compared the first
report with those values. The [CLI acceptance and timing record](https://github.com/xinrui-dong/market-data-toolkit-cpp/pull/1#issuecomment-7641047777)
separates that check from the subsequent replay and measurements.

I split work into CSV validation, calculation, output, and verification.
The initial brief set the scope. Detailed cases were refined as the
implementation developed. For duplicate dates, the acceptance conditions
are concrete. The command must exit with code 1, identify the CSV line,
produce no successful CSV output, and leave the previous result file
intact. The [command-line test](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/tests/test_cli.cmake)
checks those outcomes. The [agent instructions](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/v0.3.4/AGENTS.md)
specify the build and test commands and restrict changes to CI and
dependency versions.

For the numerical check, a separate Python `Decimal` calculation uses
22 ECB observations and compares both C++ outputs against it, including
dates and empty cells at the start of the series. CMake specifies the build,
and GitHub Actions runs the checks across three operating systems. Git
records each change and the `v0.3.4` tag identifies the version used for
homework. For example, generated Doxygen pages had links to missing
anchors. The [fix](https://github.com/xinrui-dong/market-data-toolkit-cpp/commit/acce56f19bd063a707f826d2d00fe09ab6f07c18)
added an automated link check, so generation alone is no longer enough
for the documentation target to pass.

I used Codex to look up data, translate and edit documentation, review
results, and help with parts of the code and tests. The
[engineering retrospective](engineering-retrospective.md) links a specific
change to the tests used to check it. For a future change, I would record
the input example, expected result and acceptance check before implementation.
The [README](../README.md) discusses the speed comparison and the
consequences of a failed CSV write.

## Work plan and effort estimate

The table estimates the effort to reproduce the project from scratch. The
ranges are planning estimates rather than a record of hours spent.

| Step | Deliverable | Estimated effort |
| --- | --- | --- |
| Define the input and indicator behavior | CSV rules and hand-calculated examples | 1–2 h |
| Build the CLI and reference implementation | CSV validation, returns, direct SMA and aligned output | 4–6 h |
| Implement and compare rolling SMA | Independent result checks and small- and large-window measurements | 4–6 h |
| Verify the build across platforms | CTest, real data, CI and Doxygen | 5–8 h |
| Prepare a reproducible walkthrough | Project overview and sample run | 2–3 h |

## Reproduce the sample

On Linux or macOS, run these commands from the repository root. The output CSV
contains all four sample observations and two complete SMA values.

~~~sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel 2
ctest --test-dir build -C Release --output-on-failure --no-tests=error
./build/bin/market_data --input data/sample_prices.csv --window 3 --output build/analysis.csv
~~~

The [platform guide](platforms.md) gives the equivalent Windows commands.
Use the [main-branch verification runs](https://github.com/xinrui-dong/market-data-toolkit-cpp/actions/workflows/ci.yml?query=branch%3Amain)
to find the run for the same commit as this overview. The workflow records
three platform jobs and the documentation deployment. The
[published Doxygen site](https://xinrui-dong.github.io/market-data-toolkit-cpp/)
serves the most recent successful deployment.
The [original homework run](https://github.com/xinrui-dong/market-data-toolkit-cpp/actions/runs/39160715734)
belongs to the separate `v0.3.4` release.
