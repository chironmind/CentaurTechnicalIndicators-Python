---
type: backlog
summary: The one list of open work on the Python bindings. Each entry has a priority, a status, what is known and what is still missing. docs/ROADMAP.md puts the entries in release order.
---

# Backlog

[`ROADMAP.md`](ROADMAP.md) orders these entries into releases.

- **Priority.** Now: in the next release. Next: in the two releases after it. Later:
  everything else.
- **Numbers.** An entry keeps its number and never moves. A finished entry is removed; git
  history keeps it.
- **Sources.** Two things named under Source were never committed: a release roadmap
  drafted in July 2026, and a local branch from May 2026. Their open items were carried
  into this file on 2026-12-08, after each was checked against `main`.
- **Decisions.** A line under "What is still missing" that names the maintainer is a
  decision nobody has made yet. Do not assume its answer.
- **The core.** "The core" is the `centaur_technical_indicators` crate. Its repository has
  its own `docs/BACKLOG.md` and a `docs/2_0_PLAN.md`.

## B1 · Core 1.4.0, with tests for the fixes it brings

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: the July draft; the core's `docs/2_0_PLAN.md` → "NaN/inf audit", sites 1, 2 and 9

### What is known
- The binding depends on core `1.3.0`.
- Core 1.4.0 is planned to change three results: the stochastic oscillator and Williams %R
  on flat input, and the bulk `log` on a non-positive price.
- 1.3.0 set the pattern for a fix that arrives through the core: a Python regression test
  for each one, and a changelog entry that states the change a caller sees.

### What is still missing
- Core 1.4.0.
- Which of the three a Python caller can see. The bulk `log` is in `basic_indicators`, which
  this binding does not expose.

## B2 · A `DeprecationWarning` on the deprecated wrappers

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0, only if the maintainer approves it
- Source: the July draft; `docs/technical_decisions/2.0.0.md`, item 3; the May branch

### What is known
- Seven wrappers call core functions that are deprecated: `signal_line`, `slow_stochastic`
  and `slowest_stochastic`, each in `single` and `bulk`, and the bulk `volatility_system`.
- They compile under `#[allow(deprecated)]`, and a Python caller gets no signal.
- `2.0.0.md` leaves the choice between warning and dropping to 2.0 and calls it not
  actionable in 1.x, because even a warning changes observable behaviour.
- The July draft recommended warning in 1.4.0 and removing in 2.0.0: PEP 387 expects a
  release that warns before one that removes.
- The May branch did it with one helper that calls `warnings.warn(msg, DeprecationWarning)`,
  a `.. deprecated::` directive in each docstring, and `tests/test_deprecations.py`.
- Python's default filter hides `DeprecationWarning`, so a caller who has not turned
  warnings on sees no change.
- The core's `2_0_PLAN.md` describes the warning and its test file as already present. They
  are not on `main`.

### What is still missing
- The maintainer's approval to warn in 1.4.0, as an exception to `2.0.0.md`, item 3.

## B3 · The placeholder email out of the package metadata

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: the July draft

### What is known
- `pyproject.toml` gives `your@email.com` as the email of both the author and the
  maintainer. The package metadata on PyPI is built from it.

### What is still missing
- The maintainer's choice: an address to publish, or no email field.

## B4 · Enum drift tests against the core

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: the July draft; the May branch

### What is known
- `src/lib.rs` holds four hand-written mirrors of core enums: `PyConstantModelType`,
  `PyDeviationModel`, `PyMovingAverageType` and `PyPosition`.
- Nothing checks that a mirror has the same unit variants as the core enum. A variant the
  core adds or removes goes unnoticed.
- The May branch added a test module to `src/lib.rs` with two checks for each mirror:
  - an exhaustive `match` on the core enum, so a new core variant stops the tests compiling
  - a conversion of every mirror variant to its core counterpart, which catches a rename
- The core's parameterised variants are named in the `match` and deliberately not mirrored
  (B11).

### What is still missing
- What runs the tests. No pre-PR gate and no CI job runs `cargo test` today.

## B5 · Core 1.5.0

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: the July draft

### What is known
- The binding's minor version follows the core's.
- Core 1.5.0 is planned to add `FromStr` on the public enums, which B6 uses.

### What is still missing
- Core 1.5.0.

## B6 · String matching handed to the core's `FromStr`

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: the July draft

### What is known
- `src/lib.rs` has four `from_string` matchers, written by hand. They accept aliases such as
  `"ma"`, `"sma"` and `"ema"` that are not the core's own names.
- With `FromStr` in the core, each matcher shrinks to three steps: turn an alias into the
  core's name, call the core's parser, map its error to a Python exception.
- The aliases stay in this repository. `tests/test_string_aliases.py` pins the accepted set,
  so a caller sees no change.
- Changing what `"sma"` means waits for 2.0 (B9).

### What is still missing
- `FromStr` in the core. The core's backlog makes it conditional on a confirmed use.

## B7 · A CI job that builds against the core's 2.0 release candidate

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: the July draft; the core's `docs/2_0_PLAN.md` → "Cross-repo coordination checklist"

### What is known
- The job builds and tests the binding against core `2.0.0-rc.1`. It may fail without
  blocking; it shows early what 2.0 breaks.
- The core tags 2.0 only after this binding passes against the candidate.

### What is still missing
- The release candidate.
- How the job points the dependency at a pre-release.
- The maintainer's approval: CI files are changed only on request (`AGENTS.md` → "Change
  boundaries").

## B8 · Core 2.0, and the deprecated wrappers removed

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: the July draft; the core's `docs/2_0_PLAN.md`; `docs/technical_decisions/2.0.0.md`,
  item 3

### What is known
- Core 2.0 removes the functions behind the seven wrappers in B2, so the wrappers go too.
- The core dependency moves to 2.0.
- If B2 added a warning and its tests, they are removed with the wrappers.
- The core's plan gives the replacement: apply a moving average to the output of the
  underlying indicator. `volatility_system` has no direct replacement.

### What is still missing
- Core 2.0.

## B9 · `"sma"` means Simple

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/technical_decisions/2.0.0.md`, item 1; the July draft

### What is known
- `PyConstantModelType.from_string` maps `"sma"` to Smoothed and `"ma"` to Simple. Everywhere
  else, SMA means simple moving average.
- 1.3.0 documented the mapping and pinned it with tests. Changing it is a breaking change.

### What is still missing
- The maintainer's choice: map `"sma"` to Simple and drop or reuse `"ma"`, or remove the
  two- and three-letter aliases altogether.

## B10 · One argument order for the true strength index

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/technical_decisions/2.0.0.md`, item 2; the July draft

### What is known
- `single.true_strength_index` takes `(prices, first_period, first_constant_model,
  second_constant_model)`.
- `bulk.true_strength_index` takes `(prices, first_constant_model, first_period,
  second_constant_model, second_period)`. The period and the model swap places.
- Both call the core correctly. The mismatch is in the Python signatures only.
- The decision record recommends model then period, as the core has it.

### What is still missing
- The maintainer's confirmation of the order.

## B11 · Constructor objects for the parameterised variants

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/technical_decisions/2.0.0.md`, item 4; the July draft

### What is known
- Five core variants cannot be reached from Python, because a string cannot carry their
  parameters:
  - `PersonalisedMovingAverage` (constant model type)
  - `Personalised` (moving average type)
  - `CustomAbsoluteDeviation`, `StudentT` and `EmpiricalQuantileRange` (deviation model)
- The proposal is structured constructor objects beside the string shorthands.

### What is still missing
- The design.

## B12 · A migration guide

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: the July draft

### What is known
- A README section, and a Compatibility section in the changelog that lists every call whose
  shape changes in 2.0 (B8 to B11).

### What is still missing
- Its content, which follows from the decisions in B9 to B11.

## B13 · NumPy arrays accepted without a copy

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.1.0
- Source: the July draft

### What is known
- Every call copies a Python list into a Rust `Vec<f64>`. For the bulk functions the July
  draft expected the copy to dominate the run time; nothing has measured it.
- The proposal accepts `numpy.ndarray` through the `numpy` crate on the hot paths and keeps
  accepting lists.
- The package has no NumPy dependency today.

### What is still missing
- The maintainer's choice: NumPy as an optional dependency (the draft's recommendation) or a
  required one.
- A measurement of the copy, and the list of functions that count as hot paths.

## B14 · The benchmarks refreshed, with a comparison table

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.1.0
- Source: the July draft

### What is known
- The documentation site has a benchmarks page, linked from the README.
- The proposal reruns it on the NumPy path and adds a table against `pandas-ta` and TA-Lib
  for the indicators all three have.

### What is still missing
- B13.
- The list of shared indicators.

## B15 · A wheel matrix audit: abi3 and free-threaded builds

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.1.0
- Source: the July draft

### What is known
- `CI.yml` builds wheels for Linux (manylinux and musllinux), Windows and macOS, and the
  classifiers declare Python 3.10 to 3.15.
- PyO3 supports abi3 wheels (one wheel for each platform, for every Python version) and
  builds for free-threaded CPython.
- B26 covers a nearer question: the wheels CI already builds for interpreters that nothing
  tests.

### What is still missing
- The audit: which platform and Python version pairs have a wheel.
- The maintainer's choice between abi3 and a wheel for each version. The draft asked for the
  call overhead to be measured first.

## B16 · Streaming bindings

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.2.0
- Source: the July draft

### What is known
- Core 2.2 is planned to add stateful indicators that update in O(1) per bar. This entry
  exposes them as Python classes.

### What is still missing
- The core's API, which needs its own plan first.

## B17 · A conda-forge feedstock

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the July draft

### What is known
- The package is published to PyPI only.

### What is still missing
- Who maintains the feedstock.

## B18 · Jupyter tutorial notebooks

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the July draft

### What is known
- The tutorials are pages on the documentation site: pandas, Plotly, advanced use and
  connecting to an API.
- The proposal adds notebooks, linked from the README and the site.

### What is still missing
- Where the notebooks live. The documentation site is built from another repository.

## B19 · A cookbook page

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the July draft

### What is known
- A page of recipes that compose indicators, mirroring the cookbook in the core's backlog.

### What is still missing
- The core's cookbook, which does not exist yet.

## B20 · A pandas accessor, as a separate package

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the July draft

### What is known
- A `Series` and `DataFrame` accessor. It would be its own package, so this one keeps its
  short dependency list.

### What is still missing
- Whether it is wanted at all. The draft said "if ever".

## B21 · One place that maps core errors to Python exceptions

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the May branch

### What is known
- Each call site maps a core error by hand, with
  `.map_err(|e| PyValueError::new_err(e.to_string()))`.
- The May branch replaced 86 of them with one `pub(crate) fn into_py_err` in `src/lib.rs`. A
  free function is needed because Rust's orphan rule forbids a `From` impl between two
  foreign types.
- A caller sees the same exception type and message.
- B22 builds on it.

### What is still missing
- The maintainer's request. It is a refactor, and `AGENTS.md` allows one only when asked.

## B22 · An exception subclass for each kind of error

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the May branch

### What is known
- The May branch added five subclasses of `ValueError`, one for each core error variant:
  `EmptyDataError`, `MismatchedLengthError`, `InvalidPeriodError`, `InvalidValueError` and
  `UnsupportedTypeError`. The core's `Custom` variant stayed a plain `ValueError`.
- An unknown model string raised `UnsupportedTypeError` as well.
- Because each subclasses `ValueError`, `except ValueError` keeps working.
- `AGENTS.md` → "Coding expectations" says to surface all errors as `PyValueError`.

### What is still missing
- The maintainer's decision, since it changes that convention.
- B21.
- The new names in the `.pyi` stubs.

## B23 · `pytest.approx` for float comparisons

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the May branch

### What is known
- The tests compare floats with `==`.
- The May branch moved nine test files to `pytest.approx`, so a result that differs in the
  last bits on another platform does not fail a test.

### What is still missing
- The tolerance.
- Whether any test must stay exact, to hold bit-for-bit parity with the core.

## B24 · One CI workflow in place of two

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the May branch

### What is known
- `CI.yml` runs its `verify` job on Python 3.12 only. `python-package.yml` runs the tests on
  Python 3.10 to 3.15.
- The release job in `CI.yml` needs `verify`, not the other workflow. A failure on another
  Python version does not block a release.
- The May branch moved the five-version matrix into `verify` and deleted
  `python-package.yml`.

### What is still missing
- The maintainer's approval: CI files are changed only on request (`AGENTS.md` → "Change
  boundaries").

## B25 · A scheduled watch for new core releases

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the May branch

### What is known
- The May branch added a workflow that asks crates.io once a day for a newer core version
  and opens a pull request that bumps the pin. The pull request carries a reviewer's
  checklist.
- It uses shell, `curl`, `jq` and `gh`, and no third-party Action. A run that finds its pull
  request already open does nothing.
- Since 2026-12-08 Dependabot checks the cargo dependencies once a month, the core
  included. Its pull request carries no reviewer's checklist.

### What is still missing
- The maintainer's approval of the workflow, and of pull requests opened by a bot.

## B26 · Wheels are built for interpreters nothing tests or declares

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: the CI failure on `main` of 2026-12-08

### What is known
- The wheel jobs in `CI.yml` pass `--find-interpreter`, so they build a wheel for every
  interpreter the build image carries. The list changes when the image does.
- On 2026-12-08 the Linux images carried CPython 3.10 to 3.15, free-threaded 3.14t and
  3.15t, PyPy 3.11 and, on most targets, PyPy 3.12. In October they stopped at 3.14, 3.14t
  and PyPy 3.11.
- PyPy 3.12 arriving in the images broke eight Linux wheel jobs, because PyO3 0.29.0 does
  not compile for it. PyO3 0.30.1 does, and the test suite passes under PyPy 3.12 on Linux
  x86_64.
- The release job needs every wheel job, so one interpreter that fails to build blocks the
  whole release.
- The tests run on CPython 3.10 to 3.15, and the classifiers declare the same range. A
  release would also publish the free-threaded and PyPy wheels, which no CI job imports or
  tests.
- Python 3.10 reached end of life on 2026-10-01. `requires-python` is still `>=3.10`.
- B15 is the wider audit of the wheel matrix.

### What is still missing
- The maintainer's choice: a fixed interpreter list in `CI.yml`, or keep following the
  image.
- The maintainer's choice of which of the free-threaded and PyPy wheels to publish, and
  whether CI must test a wheel before it is published.
- The maintainer's choice of when to drop Python 3.10.

## B27 · Release-job actions are behind

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: a dependency audit on 2026-12-08

### What is known
- Three actions run only in the `release` job of `CI.yml`, which starts on a tag or a manual
  run: `actions/download-artifact` at v6 (newest v8), `actions/attest-build-provenance` at
  v3 (newest v4) and `astral-sh/setup-uv` at v7 (newest v10.4.2).
- A pull request's CI never runs that job, so a bump there cannot be proven before a
  release. A failure on a tag means cutting the tag again.
- `setup-uv` has published no major tag since v8. It is pinned by a full version tag or a
  commit hash.
- From v4, `attest-build-provenance` is a wrapper around `actions/attest`.
- From v8, `download-artifact` fails on a hash mismatch, where it used to warn.
- The other actions moved to their newest majors on 2026-12-08. The release job now
  downloads artifacts that `upload-artifact` v7 uploaded, and no release has run since.
- `.github/dependabot.yml` ignores these three, so Dependabot opens no pull request for
  them.

### What is still missing
- The bump, at the next release cut, with the three `ignore` entries removed from
  `.github/dependabot.yml`.
- The maintainer's choice of proof: trust the first tag run, or first start the workflow by
  hand on a branch. A manual run publishes nothing, but it writes public build
  attestations.
