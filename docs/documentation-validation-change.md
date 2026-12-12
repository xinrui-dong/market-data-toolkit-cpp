# Verify SVG assets in generated documentation

- **Requirement** NFR-06 in the [technical specification](technical-specification.md)
- **Reported** 2026-12-10
- **Baseline** [Ubuntu Doxygen artifact for commit 90929c9](https://github.com/xinrui-dong/market-data-toolkit-cpp/actions/runs/48571787216)

Older Doxygen versions can emit the project data-flow diagram as
`<object type="image/svg+xml" data="data-flow.svg"></object>`. The baseline
checker reads `href` and `src` attributes. In a copy of the generated Ubuntu
artifact, the checker returned zero both with the diagram present and after
the SVG was removed. A generated page could therefore pass verification with
an empty diagram.

## Acceptance criteria

| Case | Expected result |
| --- | --- |
| A generated HTML page loads an existing local SVG through `object[data]`. | The checker counts the reference and exits with status 0. |
| The same page references a missing local SVG through `object[data]`. | The checker exits with status 1 and identifies the HTML page, the attribute and the missing file. |
| An object points to an external URL. | The checker skips the reference under the existing external URL policy. Ordinary `data` attributes on other elements are outside this check. |
| The regular documentation build runs with the SVG available. | The `docs` target generates navigable HTML and passes validation. The existing local file and anchor tests still pass. |

## Implementation boundaries for Codex

The acceptance criteria above and the first two SVG regression tests were
committed in [de479f3](https://github.com/xinrui-dong/market-data-toolkit-cpp/commit/de479f36ac652fe626bc18f10c26acffb058b83f)
before the checker fix in [db2db35](https://github.com/xinrui-dong/market-data-toolkit-cpp/commit/db2db35e3d97a8dfdd6cd65514ad6b3a753c2609).
This section records the implementation boundaries added for final review
after the fix. The implementation changes belong in `scripts/check_docs.py`
and `tests/test_docs_validation.py`. The review documents record the evidence.
Reuse the existing reference-resolution and error-reporting path for
`object[data]`. Keep the C++ application, benchmark settings, workflow and
existing `href` and `src` checks intact. The same rule must apply to local
object references with any filename.

## How to check the change

Run the focused test suite and the generated-documentation target from the
repository root.

~~~sh
python3 -B tests/test_docs_validation.py
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --target docs
~~~

CTest runs the same Python suite as `documentation_link_validation`. For a
manual smoke check on generated HTML that uses an `object` element, make a copy
of the HTML directory, remove `data-flow.svg` in the copy, and run
`scripts/check_docs.py` against that copy. A newer Doxygen version can emit an
`img` element instead. The HTML test fixtures cover the `object` case on every
platform.
