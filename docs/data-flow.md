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

The [project overview](final-project.md) explains why both SMA algorithms are
available and gives a short reproduction command.
