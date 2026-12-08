---
type: roadmap
summary: Open work on the Python bindings, as releases in priority order with no dates. The detail behind each line is its entry in docs/BACKLOG.md.
---

# Roadmap

In priority order. Each item is one release, and each line under it is an entry in
[`BACKLOG.md`](BACKLOG.md).

Each release follows the core crate's release of the same number: the core ships first. A
binding-only patch may move the patch digit alone, and a security patch ships at once
(`AGENTS.md` → "Core-crate version & source of truth").

1. 1.4.0: follows core 1.4
   - Core 1.4.0, with tests for the fixes it brings (B1)
   - A `DeprecationWarning` on the deprecated wrappers, if approved (B2)
   - The placeholder email out of the package metadata (B3)
   - Enum drift tests against the core (B4)
   - The interpreters the wheels are built for, decided (B26)
   - The release job's actions updated at the release cut (B27)
2. 1.5.0: follows core 1.5
   - Core 1.5.0 (B5)
   - String matching handed to the core's `FromStr` (B6)
   - A CI job that builds against the core's 2.0 release candidate (B7)
3. 2.0.0: follows core 2.0
   - Core 2.0, and the deprecated wrappers removed (B8)
   - `"sma"` means Simple (B9)
   - One argument order for the true strength index (B10)
   - Constructor objects for the parameterised variants (B11)
   - A migration guide (B12)
4. 2.1.0: NumPy and measured performance
   - NumPy arrays accepted without a copy (B13)
   - The benchmarks refreshed, with a comparison table (B14)
   - A wheel matrix audit: abi3 and free-threaded builds (B15)
5. 2.2.0: follows core 2.2
   - Streaming bindings (B16)
6. Unscheduled
   - A conda-forge feedstock (B17)
   - Jupyter tutorial notebooks (B18)
   - A cookbook page (B19)
   - A pandas accessor, as a separate package (B20)
   - One place that maps core errors to Python exceptions (B21)
   - An exception subclass for each kind of error (B22)
   - `pytest.approx` for float comparisons (B23)
   - One CI workflow in place of two (B24)
   - A scheduled watch for new core releases (B25)

## Not planned

Ask the maintainer before starting either of these.

- Binding the core's `basic_indicators` module, unless a user asks. The README's scope note
  gives the reason.
- A clippy gate. It is parked (`AGENTS.md` → "Pre-PR quality gates").
