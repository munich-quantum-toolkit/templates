<!--- This file has been generated from an external template. Please do not modify it directly. -->
<!--- Changes should be contributed to https://github.com/munich-quantum-toolkit/templates. -->

# MQT {{name}} Agent Guide

Follow the repository's AI usage policy in `docs/ai_usage.md`. Where available,
consult `docs/contributing.md` for the workflow and `docs/tooling.md` for the
toolchain. Check supported versions in the project's configuration. Existing
code may follow older conventions.

Do not edit files marked as generated from an external template. Contribute
changes to [MQT Templates](https://github.com/munich-quantum-toolkit/templates).

## Scope and design

- Inspect the working tree and preserve local changes. Keep reviews and audits
  read-only unless the user asks for changes. Complete authorized work through
  validation. Ask only about consequential ambiguity or work outside scope. If
  blocked, finish independent work and explain the constraint.
- Trace a real input through the public API to the code that uses the result.
  Check error paths and resource lifetimes. Preserve released APIs, explicit
  commitments and deliberate limits unless authorized to change them. Check
  which constraints come only from a mock, example or unreleased design.
- Before adding a check, adapter or cleanup pass, try preventing the problem
  where it first arises. Use existing language and library facilities when they
  simplify the code. Check each consumer of shared code in isolation for
  unnecessary dependencies.
- After a substantial change, identify what became redundant and what still
  accounts for most of the cost or complexity. Try the strongest simpler
  alternative with a real caller. Continue within scope while a feasible check
  could materially change the decision. Keep the current design when the
  alternatives offer no clear benefit.

## Implementation and tests

- Fix Ruff and ty findings at the source. Keep workarounds and suppressions
  narrow, explain why they remain necessary and remove obsolete ones. Keep
  optional dependencies out of unrelated imports.
- Use Google-style docstrings. Explain defaults, ownership, side effects and
  failures that callers cannot infer from the signature.
- Cover features and bug fixes with tests of observable behavior. If coverage is
  missing, extend a small existing test before adding a new one. Do not add
  tests solely for routine maintenance, formatting or documentation changes.
- Check results independently of the implementation. Assert exact intermediate
  steps, output representations or resource bounds only when the contract
  requires them. Before removing tests, identify the surviving assertions that
  catch each distinct regression.
- Keep tests and fixtures in the owning test tree. Reserve subprocesses for
  behavior only the CLI exposes or cases requiring isolation. Do not enable
  optional tools in the default build solely for subprocess tests.

{%- if project_type == "c++-python" %}

## C++ and Python bindings

- Use C++20, direct includes and `#pragma once`. Use `///` for Doxygen and `//`
  for implementation comments. Follow `.clang-format` and `.clang-tidy`.
- Test native behavior once with GoogleTest in `test/`. Use `test/python/` for
  binding conversions, lifetimes, exceptions and Python integration.
- For native builds, run `cmake --preset release`,
  `cmake --build --preset release` and `ctest --preset release`. Use `debug` for
  debug builds. Check `CMakePresets.json` for other configurations.
- For editable Python builds, install development dependencies with
  `uv sync --locked --only-group dev`, then run
  `uv sync --inexact --no-dev --no-build-isolation-package mqt-{{ package }}`.
  Run focused tests with `uv run --no-sync pytest <path>`.
- Edit nanobind declarations and docstrings in `bindings/`. After binding
  changes, run `uvx nox -s stubs` and check the affected signatures and
  documentation, including constructors, in `python/mqt/{{ package }}/`. Never
  edit generated `.pyi` files by hand.

{%- else %}

## Python package

The package lives in `src/mqt/{{ package }}/` and its tests in `tests/`. Install
the package and development dependencies with `uv sync`. Run focused tests with
`uv run pytest <path>`.

{%- endif %}

## Validation

- Prefer one Python version during development. Choose a session from
  `uvx nox --list`. Run `uvx nox -s tests` for the supported versions or
  `uvx nox -s minimums` for minimum dependencies.
- Before handoff, run `uvx nox -s lint`. Check new untracked files separately
  with `uvx prek run --files <paths>`. Inspect the final diff and status. Rerun
  affected checks after edits. All hooks must pass before submission. Report
  what ran on the final version and any gaps.

Measure performance when requested or needed for a decision. For an
optimization, identify which inputs should benefit. Check a workload outside the
tuning set and a case that could regress. Compare end-to-end cost and output
quality under equivalent conditions. Report revisions, workloads, variation and
limits. Treat noisy differences as inconclusive. Keep ad hoc experiments outside
the repository unless requested.

## Documentation

Write “MQT {{name}}” in full in documentation, comments and public text. Use
established terminology consistently. Explain unfamiliar terms once. Write for
someone new to the task. Integrate changes into the existing explanation and
keep prompts, review history and abandoned designs out of code and public text.

Apply
[Orwell's writing rules](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/)
and [Simplified Technical English](https://www.asd-ste100.org/) principles. Use
plain words, active verbs and one term per concept. Preserve precision and
natural flow.

Edit MyST sources in `docs/`. Check examples and generated API references with
`uvx nox --non-interactive -s docs`. Use
`uvx nox --non-interactive -s docs -- -b linkcheck` to check external links.

{%- if has_changelog_and_upgrade_guide %}

Add `CHANGELOG.md` entries for noteworthy changes to behavior, compatibility,
security or performance. Omit routine maintenance. Link the PR and every
contributing author, e.g. `([#123]) ([**@username**])`, and define the links at
the end of the file. Update `UPGRADING.md` for required migrations and explain
significant new workflows there when useful.

{%- endif %}

## Reviews and public contributions

- Focus reviews on correctness, contracts, maintainability, tests,
  documentation, licensing and validation. Separate defects from preferences.
- Require explicit authorization before pushing, posting public text or changing
  remote state. One authorization covers the agreed scope. Obtain fresh
  authorization outside it. Never publish secrets or personal data.
- Follow the repository's PR template. Explain the change, its motivation,
  dependencies and any migration steps. Leave routine validation commands,
  counts and results to CI. Mention tests when they explain behavior or a
  regression.
- Start every agent-authored or agent-edited public text body with
  `🤖 *AI text below* 🤖` on its first line, including comments, reviews and
  replies. Titles are exempt. Preserve human-authored content when editing.
- Describe AI assistance in the PR description. Preserve human co-authorship.
  The recommended AI credit is `Assisted-by: [Model Name] via [Tool Name]`.
  Never list AI as a co-author. Do not flag a missing optional trailer or
  rewrite history solely to add it.
- Humans must review and understand AI-assisted work and test the code before
  acceptance or merge. Do not work on `good first issue` tasks or post
  unsolicited, repetitive or low-quality contributions.
