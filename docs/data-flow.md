# Data flow and module boundaries

The CLI analyses one CSV at a time. The program reads the full series and
keeps it in memory. Dates stay paired with the original prices throughout
calculation and output, as specified in the
[technical requirements](technical-specification.md).

![Market Data Toolkit data flow, from validated CSV input to standard output or a staged file replacement](data-flow.svg)

## Follow one observation

1. The CLI checks the options and opens the input. The parser checks the CSV
   format, date order and price values before creating an ordered sequence of
   `PriceRecord` values.
2. The indicator functions receive only numeric prices. They calculate adjacent
   returns and either direct or rolling SMA. They work without access to
   files, so the application, unit tests and benchmarks can use the same code.
3. The formatter combines dates and prices from the original records with
   the new indicators. It writes one row per observation and leaves
   unavailable return and SMA values empty.
4. The CLI sends the formatted rows to standard output or passes the
   formatter to the file-output module. The file path is replaced only after
   the temporary file has been written, flushed and closed. A reported
   write or replacement failure preserves the previous result, as described
   in [ADR 0001](adr/0001-csv-file-replacement.md).

## Build targets and source dependencies

`CMakeLists.txt` builds `main.cpp` as the `market_data` executable and links
it to the `course_core` library. The executable owns the command-line options,
input paths, and exit codes. The library contains three source files.

| Source file | Interface or responsibility |
| --- | --- |
| `core.cpp` | Uses C++ input and output streams to parse and format CSV. The caller supplies the streams. |
| `indicators.cpp` | Calculates returns and SMA from numeric vectors. It includes the shared `course/core.hpp` interface and standard library headers. |
| `atomic_output.cpp` | Accepts a destination path and a write callback. It handles staging and filesystem replacement independently of CSV formatting. |

`course_tests` and `course_benchmark` also link to `course_core`, so both
exercise the same compiled code as the CLI. CTest covers stream parsing,
numeric calculations, and file replacement in isolation. The
`cli_end_to_end` test runs the executable to check these pieces together.
The build verifies that these targets link. To check the source-level
boundary within the shared library, review the includes and function
signatures in `indicators.cpp` and `include/course/core.hpp`.

### Source boundary acceptance criteria

Add a CTest check for the direct dependencies of `course_core`. Reject
direct file and stream I/O includes in `indicators.cpp`. Reject the CSV and
indicator interface and direct calls to its public operations in
`atomic_output.cpp`. The core target must exclude CLI, test and benchmark
sources, and its files must avoid including those paths. The existing
sources should pass. In a temporary copy, adding `#include <fstream>` to
`indicators.cpp` should make the check fail and name the file and include.

### Build the CLI from the core sources

The Ubuntu CI job builds the CLI from a fresh export of the core sources.
The export omits the test, benchmark, documentation and dependency archive
directories. After compiling and linking, CI checks both algorithms
against the 22-observation ECB reference using the verifier from the full
checkout. The matrix also exercises the full build on three systems.
Review the includes and function signatures to check source-level
boundaries inside `course_core`.

~~~sh
probe=$(mktemp -d)
mkdir "$probe/source"
git archive HEAD CMakeLists.txt cmake include src | tar -xf - -C "$probe/source"
cmake -S "$probe/source" -B "$probe/build" -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_TESTING=OFF -DCOURSE_BUILD_BENCHMARKS=OFF -DCOURSE_BUILD_DOCS=OFF
cmake --build "$probe/build" --config Release
python3 scripts/check_market_example.py --app "$probe/build/bin/market_data" --data-dir data
~~~

The [project overview](final-project.md) explains why both SMA algorithms are
available and gives a short reproduction command.
