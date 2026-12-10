# Market Data Toolkit

A C++17 command-line tool for validating a historical close-price CSV, calculating adjacent simple price returns and trailing simple moving averages (SMA), and exporting aligned results. It includes two SMA algorithms, doctest tests, Google Benchmark comparisons, and Doxygen documentation.

[Repository](https://github.com/xinrui-dong/market-data-toolkit-cpp) · [Published documentation](https://xinrui-dong.github.io/market-data-toolkit-cpp/) · [GitHub Actions](https://github.com/xinrui-dong/market-data-toolkit-cpp/actions)

The [final project overview](docs/final-project.md) covers the requirements,
architecture, engineering practices, and a reproducible example. It also
links to the [SVG validation task](docs/documentation-validation-change.md)
and the [engineering retrospective](docs/engineering-retrospective.md),
which show how acceptance criteria and tests were used to review changes.
The [technical specification](docs/technical-specification.md) maps each
requirement to tests and CI. The [data flow](docs/data-flow.md) and
[file output decision record](docs/adr/0001-csv-file-replacement.md) show how
the program handles accepted input and failed writes.

**Homework submission:** [one-page acceptance index](docs/acceptance-index.md) · [fixed version v0.3.4](https://github.com/xinrui-dong/market-data-toolkit-cpp/releases/tag/v0.3.4). The release records the exact submission commit and its successful CI run, with downloadable source and CI evidence. Start there when reviewing the six assignment requirements.

The tool processes one asset, quotation, and consistent price basis at a time.
Small teaching fixtures and benchmark inputs are synthetic. A separate
[real-data example](docs/market-example.md) uses 22 official ECB EUR/USD
reference rates, with original data, provenance and independent result checks.
The tool computes indicators; it does not place orders, model trading costs,
or establish a profitable strategy.

## Technical Requirements

As a student of probability, stochastic processes and statistics, I wanted a
repeatable way to turn a financial price series into basic quantities I could
check by hand. Before comparing indicators, I need to know which observation
each result belongs to and whether the sequence of observations is valid.

- **Input.** Read a local `date,close` CSV for one series with a consistent price
  basis. Require at least one observation, valid Gregorian dates in strictly
  increasing order, and finite positive prices. Reject malformed rows with a
  line number. A window of size `W` counts observations and must be between 1
  and the size of the series.
- **Output.** Write `date,close,simple_return,sma` with one row per input
  observation, in the original order. The simple return is the current price
  divided by the previous price minus one. Leave the first return and the first
  `W - 1` SMA cells empty because those observations do not have enough history.
  If a file write or replacement fails, report an error and preserve any
  previous result at the destination.
- **Performance.** For `N` prices, the default rolling SMA must take `O(N)`
  total work and use `O(W)` extra space beyond the input and output. Compare it
  with direct recomputation on identical inputs, verify agreement within the
  benchmark tolerance before timing, and record CPU time over several values
  of `N` and `W`. The target is for SMA computation in an offline tool.

## Requirements and build

- A C++17 compiler and a build tool such as Make.
- CMake 3.24 or newer.
- Python 3.9 or newer for the real-data test and documentation checks (standard library only), and Doxygen for documentation generation.

CI checks Ubuntu/GCC, macOS/Apple Clang and Windows/MSVC. Windows users can
run `./scripts/verify.ps1` in PowerShell; Linux and macOS users can run
`bash scripts/verify.sh`. See [platform commands and tested scope](docs/platforms.md).
All configurations place application executables in `build/bin/`; Windows uses
`market_data.exe`.

doctest 2.5.3 and Google Benchmark 1.9.5 are included as official source archives. CMake verifies their SHA256 hashes and builds them locally, without downloading dependencies during configuration. See [dependency provenance and licenses](third_party/README.md).

Run from the project root:

~~~sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel 2
./build/bin/market_data --input data/sample_prices.csv --window 3 --output build/analysis.csv
~~~

The default SMA algorithm is rolling. To select the reference implementation:

~~~sh
./build/bin/market_data --input data/sample_prices.csv --window 3 --algorithm naive
~~~

Without --output, the CSV is written to stdout. --help explains all options. Exit codes are 0 for success, 2 for invalid arguments, and 1 for input, calculation, or output errors. The program refuses to overwrite its input file.

For --output, the program writes to a temporary directory beside the destination
and replaces the requested file only after writing and closing succeed. A
reported write or replacement failure preserves an existing result. POSIX file
permission bits are retained on Linux/macOS; Windows uses native same-volume
replacement and the directory's access-control rules. Output directories and
symbolic links are rejected. See the [platform notes](docs/platforms.md) for
filesystem behavior and test coverage.

## Input contract

The restricted CSV format has exactly two columns:

~~~text
date,close
2026-10-01,100
2026-10-02,110
2026-10-03,99
2026-10-04,108
~~~

- The case-sensitive header is date,close. Surrounding spaces/tabs, CRLF, and a leading UTF-8 BOM are accepted.
- Dates are valid Gregorian YYYY-MM-DD dates, years 0001–9999, strictly increasing and unique.
- Close is a complete decimal number, optionally using scientific notation; values must be finite and strictly positive.
- At least one observation is required. Blank records, extra columns, quoted fields, missing values, numeric suffixes, invalid dates, and duplicate/unsorted dates are rejected with a line number.
- Records are never silently sorted, dropped, or filled. Date gaps can be weekends or holidays; no exchange calendar is inferred.

The positive-price contract applies to the chosen kind of series, not all financial products. For real data, document the source, asset, currency, date range, and raw/adjusted price basis. The tool does not perform split or dividend adjustments. See [sample data notes](data/README.md).

## Indicators and output alignment

The simple price return attached to record i is p[i]/p[i-1]-1. It is a fraction, so 0.10 means 10%. It spans adjacent observations, which need not be one day apart, and is not automatically a dividend-inclusive total return.

The SMA window counts observations. A valid window satisfies 1 <= window <= record count. Each SMA uses the current and previous window-1 observations. Output columns are:

~~~text
date,close,simple_return,sma
~~~

For the four sample prices, the returns are approximately 0.10, -0.10, and 0.09090909. Window 3 produces 103 and 105.66666667. The first return and first two SMA cells are empty; unknown warm-up values are not written as zero. Output preserves all input rows and uses enough significant digits to round-trip a double.

## Reflection & Analysis

### Two SMA algorithms

For `N` prices and a window of size `W`, there are `N - W + 1` complete
windows.

- **Direct recomputation (`sma_naive`).** Add `W` values for each complete
  window. Including input validation, this takes
  `O(N + (N - W + 1) * W)` time, with an `O(N * W)` upper bound.
- **Rolling queue (`sma_rolling`).** Keep aggregate sums in two stacks. Each
  price is pushed once, transferred between stacks at most once, and removed at
  most once. This gives `O(N)` total time and `O(W)` extra space for the queue.
  An individual transfer can still take `O(W)` time.

Both use compensated summation to reduce rounding loss. The queue removes old observations without subtracting a large value from the total; neither method promises exact arithmetic or a universal error bound. Nonfinite intermediate sums or results cause an error, even when an exact mathematical mean would be finite. Default compiler settings do not use fast-math.

[Algorithm details](docs/algorithms.md) describe the formulas, alignment, numerical limitations, and benchmark method. The [user guide](docs/usage.md) explains the program with the same small example.
The [implementation walkthrough](docs/algorithm-walkthrough.md) traces every
stack operation, explains the rounding correction, and answers reviewer questions.

### Fair performance comparison

~~~sh
cmake --build build --config Release --target run_benchmarks
~~~

The 2026-12-09 local Release run used Apple Clang 21 and Google Benchmark 1.9.5
on macOS arm64. It compared 1,024, 16,384 and 65,536 synthetic prices at windows
1, 2, 3, 5, 10, 20 and 100. Each price stands for one data row. The table shows
median CPU seconds for one calculation over the full series, based on three
repetitions per case. Both methods timed input validation, SMA computation and
result allocation and cleanup. CSV reading, CSV writing and input generation
were outside the timed section.

| Input prices | Window size | Direct CPU time (s) | Rolling CPU time (s) |
| ---: | ---: | ---: | ---: |
| 1,024 | 100 | 0.000392718 | 0.000017984 |
| 16,384 | 100 | 0.006843750 | 0.000295436 |
| 65,536 | 2 | 0.000327679 | 0.000679122 |
| 65,536 | 3 | 0.000427612 | 0.000773135 |
| 65,536 | 5 | 0.000627721 | 0.000895767 |
| 65,536 | 10 | 0.001334048 | 0.001049296 |
| 65,536 | 20 | 0.003323625 | 0.001138042 |
| 65,536 | 100 | 0.027430000 | 0.001172708 |

With 65,536 prices and `W = 2`, direct recomputation was about twice as fast.
Adding two prices again costs less than keeping two stacks, moving values
between them and updating their saved sums. For a fixed small `W`, both
methods grow linearly with `N`, so the cost of each step matters. At
`W = 100`, the direct method repeats most of the additions from the previous
window, and the rolling method was about 23 times as fast in this run.

I would keep direct recomputation as a reference and the rolling method as the
default because its total work stays linear even when the window grows. In
this run the faster method changed between the measured windows 5 and 10. I
would measure 6 through 9 and try a second machine before using a fixed rule
to switch methods automatically.

To compare the complete program, I would run both methods on the same CSV
and time each run from opening the input to closing the finished report.
That measurement would include the file handling costs that this benchmark
leaves out.

Set `-DCOURSE_BENCHMARK_REPETITIONS=5` during CMake configuration to collect more repetitions. The measurement command and JSON validator use the same configured count.

The complete run validated 42 workloads and 126 raw measurements. Raw and
aggregate results go to `build/benchmark.json`. The
[earlier local snapshot](docs/benchmark-results.md) records a separate run and
describes the benchmark method in more detail.

### CSV output failures

A daily analysis can fail after writing only the first few rows of its output.
If the program overwrote the previous result directly, an interrupted write
could destroy the last complete report. A later program might even read the
partial CSV as a valid but shorter series and continue using incomplete
financial data.

The tool writes to a temporary file beside the destination and replaces the
old result only after writing, flushing and closing succeed. One test starts
with a complete `result.csv`, writes part of a replacement, and injects a write
failure. It checks that `result.csv` still contains exactly the old text and
that the temporary output was cleaned up. A failed run returns a nonzero
exit code. A downstream job should check that code, since the preserved file
still contains the previous run's results and may be out of date.

If I were starting again, I would write down this failure case and its
acceptance check before implementing export. That would make it clear from
the start why a complete old result is preferable to a partial new one.

## Tests

~~~sh
ctest --test-dir build -C Release --output-on-failure --no-tests=error
~~~

doctest cases cover CSV and calendar rules, independent hand-computed values, invalid prices/windows, arithmetic overflow, mixed numerical scales, algorithm agreement, output alignment, and safe file replacement. Command-line tests check exact exit codes, diagnostic text, empty stdout on failure, and preservation of existing input/output files. Benchmark-validator regression tests reject incomplete or malformed measurement sets. An empty test configuration is an error.

The real-data integration test validates the frozen ECB source and normalization,
then checks both CLI algorithms against 50-digit Decimal calculations for all
22 observations, including warm-up alignment. It needs no network access.

## Documentation and complete local verification

~~~sh
cmake --build build --config Release --target docs
bash scripts/verify.sh
~~~

Doxygen creates build/docs/html/index.html and API pages. Static menus keep member navigation usable across Doxygen versions, including 1.18.0's short-member-list case. The docs target then checks every generated HTML page's local href/src references and target HTML anchors; a missing file or anchor fails the build. The checker is read-only and does not rewrite generated pages or request external websites.

The verification scripts run configuration, build, 32 CTest entries, performance comparison, JSON checks, and documentation with link validation, stopping on failure. The documentation-checker regression test rejects missing assets and anchors, including the short-member-list failure. To check an existing HTML directory separately, run `python3 scripts/check_docs.py build/docs/html`.

**Published documentation:** [Market Data Toolkit API and project guide](https://xinrui-dong.github.io/market-data-toolkit-cpp/).

## Structure and automation

~~~text
include/course/       Price record and public API contracts
src/core.cpp          CSV validation and output
src/indicators.cpp    Returns and both SMA algorithms
src/atomic_output.cpp Safe replacement of output files
src/main.cpp          Command-line application
tests/                doctest, command-line and benchmark-validator tests
benchmarks/           Fair SMA performance comparison
data/                 Synthetic fixtures and frozen ECB data with provenance
cmake/                Benchmark JSON validation
docs/                 Algorithms, usage, and GitHub setup
third_party/          Pinned archives, hashes, and licenses
scripts/verify.sh     Complete local verification
scripts/verify.ps1    Complete Windows PowerShell verification
scripts/check_market_example.py  Independent real-data result checks
scripts/check_docs.py Local HTML file and anchor validation
.github/workflows/    Build, test, benchmark, docs, optional Pages
AGENTS.md             Actual commands and coding-agent constraints
~~~

GitHub Actions runs on pushes, pull requests, and manual runs. Each platform
saves its own benchmark JSON and HTML artifacts. Pages uses Ubuntu-generated
documentation after all three platform jobs pass. Publication is enabled in
this repository with the ENABLE_PAGES repository variable. See
[GitHub setup and the initial verification record](docs/github-setup.md).

The [first verified push run](https://github.com/xinrui-dong/market-data-toolkit-cpp/actions/runs/38650139416) completed the build, tests, benchmark, Doxygen generation, and Pages deployment for commit [d63f6d4](https://github.com/xinrui-dong/market-data-toolkit-cpp/commit/d63f6d43063192c686cc360565a17de514eeacfc) on 2026-10-14. Check the corresponding Actions run and deployment for later commits before treating them as verified.

See [extension notes](docs/extension.md) for future changes to data adapters or indicators.
