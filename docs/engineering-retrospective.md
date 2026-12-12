# Engineering retrospective

## From a brief to acceptance criteria

I chose the topic, set the scope and defined what results to accept. The
initial brief asked for CSV validation, simple returns, two SMA methods,
tests, a performance comparison and documentation. Codex helped find data,
translate and edit documentation, and write parts of the code and tests.
Detailed acceptance cases were refined during implementation. The technical
specification consolidates those cases for final review. [Project overview](final-project.md) ·
[Technical specification](technical-specification.md)

## Two review decisions

**Windows benchmark.** All 32 CTest checks passed on the failed Windows job.
A benchmark repetition then reported a CPU time of `0.000 ns` and a
throughput of `inf/s`. The benchmark validator failed the job. I asked to
investigate the failure and preserve the homework release. The fix increased
the minimum benchmark time from `0.02` to `0.20` seconds on Windows only and
kept the same validator. The next run passed on all three platforms.
[Failed job](https://github.com/xinrui-dong/market-data-toolkit-cpp/actions/runs/48524712586/job/149076278637) ·
[Fix](https://github.com/xinrui-dong/market-data-toolkit-cpp/commit/3a489e69222dc05875f58a75c384094f23e5b550) ·
[Passing run](https://github.com/xinrui-dong/market-data-toolkit-cpp/actions/runs/48525377524)

**Doxygen diagram.** The Ubuntu artifact for `90929c9` embeds the diagram
through `object[data]`. The baseline checker collected only `href` and
`src`. On a local copy of that artifact, the baseline checker exited with
status 0 both with the SVG present and after its removal. The change brief
limits the fix to the checker, tests and review documentation. It requires a
missing SVG to produce status 1 and name the HTML page, attribute and file.
The positive case, the external URL case and the normal documentation build
protect the existing behavior. With the [task and tests committed first](https://github.com/xinrui-dong/market-data-toolkit-cpp/commit/de479f36ac652fe626bc18f10c26acffb058b83f),
the two new SVG cases failed on the old checker. After the fix, all 15
checker tests passed locally. On the same Ubuntu artifact copy, the fixed
checker exited with status 0 when the SVG was present and status 1 when it
was missing. The diagnostic identified `md_docs_2data-flow.html` and
`data-flow.svg`.
[Baseline parser](https://github.com/xinrui-dong/market-data-toolkit-cpp/blob/90929c9d7aa08a96070b4de01bbbfb7ef105cae9/scripts/check_docs.py#L19-L26) ·
[Change brief and verification commands](documentation-validation-change.md)

## What the SVG review checked

Codex implemented the checker change and executed the fixture and artifact
checks. The artifact came from a previous Ubuntu run and provided an input
independent of the new test fixtures. The review of the
[checker diff](https://github.com/xinrui-dong/market-data-toolkit-cpp/commit/db2db35e3d97a8dfdd6cd65514ad6b3a753c2609)
verified that its single changed condition adds `object[data]` to the
references passed to the existing validator. The condition depends on the
tag and attribute names, and location, URL and exit handling use the same
code as before. A local spot check used `figures/price%20report.svg` and
produced the expected exit statuses with the file present and absent.
The follow-up test `test_encoded_non_default_svg_object_filename` keeps
both outcomes in the CTest suite via `documentation_link_validation`.
The C++ sources, dependencies, benchmark configuration and CI workflow
were outside this change. The
[review run](https://github.com/xinrui-dong/market-data-toolkit-cpp/actions/runs/48656082413)
verified the implementation on clean Ubuntu, macOS and Windows runners.

The [build dependency check](data-flow.md) records the additional local
reduced-source build. It demonstrates that the CLI can run from that source
subset. A source-level architecture rule enforced in CI would be a
separate change. This review focused on the observed documentation failure.

## Review checklist for future changes

1. Write a representative input, expected result and allowed scope before
   asking Codex for a change.
2. Inspect the diff against that scope. Run a negative case that can fail and
   a positive case that confirms normal behavior.
3. Compare outputs with an independent reference where possible. Record the
   exact commit, commands and CI run used for acceptance.
