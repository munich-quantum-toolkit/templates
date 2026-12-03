# Upgrade Guide

This document describes breaking changes and how to upgrade. For a complete list
of changes, including minor and patch releases, please refer to the
[changelog](CHANGELOG.md).

## [Unreleased]

When updating MQT Templates, remove the `synchronize-release-drafter-template`
and `release-drafter-categories` inputs from your templating workflow. If you
call `mqt-templates` directly, remove the corresponding CLI options
(`--synchronize_release_drafter_template` and `--release_drafter_categories`).
After switching to the new release workflow, delete the existing
`.github/release-drafter.yml` and the workflow that runs Release Drafter from
your repository.

## [1.7.0]

This release adds an optional `package` input to the templating action. Set it
when your Python package name differs from the repository name. Otherwise, no
workflow change is needed. For example, the `legacy-core` repository provides
`mqt.core`, so its workflow needs `package: core`.

## [1.6.0]

The `c++-mlir-python` project type is no longer supported. Change the action's
`project-type` input to `c++-python`. Maintain MLIR-specific installation,
development, and tooling guidance locally. Disable synchronization for guides
with project-specific content.

## [1.5.1]

Rendered guidance for C++ projects now requires CMake 3.28 or newer. Upgrade
CMake before applying the updated installation, contribution, or agent guide.

The `synchronize-gitignore` flag remains enabled by default and now also applies
to repositories with `project-type: other`. Repositories with project-specific
ignore rules must explicitly set `synchronize-gitignore: false`.

## [1.5.0]

This release adds a new `synchronize-gitignore` flag that controls whether the
`.gitignore` file is synchronized. The flag is enabled by default and ignored if
the project type is `other`. Repositories with project-specific ignore rules
should set `synchronize-gitignore: false` until those rules are incorporated
into the shared template.

Release Drafter now keeps drafts and comparison baselines scoped to their target
branch. Change entries use GitHub's native pull request and user autolinks to
keep large release notes within GitHub's release body limit.

## [1.4.2]

Release Drafter configuration now uses category-based matching, exclusion, and
version resolution. The CI category is now named `CI & Tooling` and matches both
the `continuous integration` and `tooling` labels.

The installation guide for `c++-mlir-python` projects now treats LLVM/MLIR as a
mandatory source-build dependency. It no longer documents a generated
`BUILD_MQT_<NAME>_MLIR` CMake option for disabling MLIR.

AI assistance must still be disclosed in the pull request description, and
agent-authored public text still requires the visible disclosure described in
the AI usage guidelines. We recommend adding
`Assisted-by: [Model Name] via [Tool Name]` trailers to commits prepared with AI
assistance.

The agent guide now requires tests to remain in the corresponding test tree,
organized by the component that owns the behavior. Subprocess tests remain
appropriate for irreducible driver-level contracts, but they belong in the test
tree rather than a production tool directory.

This policy change is not retroactive. A consuming repository's existing rules
remain in force until it adopts the files rendered by v1.4.2. Repositories that
set `synchronize-agents-md: false` should update their locally maintained
`AGENTS.md` consistently.

## [1.4.0]

This release updates the shared AI usage policy. AI agents may now perform
coding and GitHub workflow tasks within a scope explicitly authorized by a
human. The authorization may cover the whole scoped task; approval is not
required for each individual message. The human remains accountable and must
review the resulting code and public text before merging or accepting it.

Every agent-authored or agent-edited public text body must begin with
`🤖 *AI text below* 🤖`; issue and pull request titles are exempt. Every commit
prepared with AI assistance must include an
`Assisted-by: [Model Name] via [Tool Name]` trailer. The prohibition on using AI
for contributions to issues labeled `good first issue` remains in place.

Repositories whose operational agent instructions are too project-specific for
the generic template should set `synchronize-agents-md: false` and maintain
`AGENTS.md` locally. This opt-out affects only `AGENTS.md`; the centrally
managed AI usage policy remains synchronized through the contribution guide or
pull request template options.

## [1.3.3]

This release adds a new `base-branch` input to the templating action. It
determines the base branch of the templating pull request. The input is not a
required input and defaults to `main`.

## [1.3.0]

All Markdown templates have been linted and reformatted with
[`rumdl`](https://rumdl.dev/). In line with [MD013](https://rumdl.dev/md013/),
we are strictly enforcing a line length of 80. This makes the raw files more
readable and easier to edit. Consuming repositories can enable `rumdl` with a
configuration similar to the one of this repository.

## [1.2.0]

This release adds a new `synchronize-agents-md` flag that controls whether the
`AGENTS.md` file is synchronized. The flag is ignored if the project type is
`other`.

Furthermore, this release adds a `docs/ai_usage.md` page. When upgrading, this
page should be linked to on the `docs/index.md` page.

## [1.1.13]

This release includes two non-breaking changes:

- With this release, the action will only create a templating pull request once
  it runs on `main`. On all other branches, the action outputs `git diff` to the
  terminal.
- `c++-mlir-python` has been added as a `project-type`.

## [1.1.3]

This release includes two non-breaking changes:

- A `has-changelog-and-upgrade-guide` flag has been added to make the templates
  more generic. If this flag is disabled, respective sections in templates such
  as `pull_request_template.md` are omitted.
- `other` has been added as a `project-type`. For this project type, the
  contribution and installation guides cannot be synchronized.

## [1.1.0]

With this release, the templating action has new required inputs:

- The `name` is the stylized name of the package (e.g., "Core" or "DDSIM").
- The `project-type` specifies whether the project has C++ components. The
  options are `c++-python` or `pure-python`.

The release adds support for templating several new files. By default, the
templating is enabled for all the added files. This behavior can be controlled
using the following flags:

- `synchronize-contribution-guide`: Whether to synchronize
  `.github/CONTRIBUTING.md` and `docs/contributing.md`
- `synchronize-documentation-utilities`: Whether to synchronize documentation
  utilities such as `docs/_templates/page.html` and `docs/_static/custom.css`
- `synchronize-installation-guide`: Whether to synchronize `docs/installing.md`
- `synchronize-release-drafter-template`: Whether to synchronize
  `.github/release-drafter.yml`
- `synchronize-renovate-config`: Whether to synchronize `.github/renovate.json5`
- `synchronize-support-resources`: Whether to synchronize `.github/SUPPORT.md`
  and `docs/support.md`

The categories of the Release Drafter can be configured using
`release-drafter-categories`. If not provided, the default categories are used.

See below for an exemplary action configuration:

```yaml
jobs:
  render-template:
    name: Render template
    runs-on: ubuntu-slim
    permissions:
      contents: write
      pull-requests: write
    steps:
      # ...
      - uses: munich-quantum-toolkit/templates@v1.1.0
        with:
          token: <...>
          name: Core
          organization: munich-quantum-toolkit
          project-type: c++-python
          repository: core
          # If desired, the default Release Drafter categories can be overwritten
          release-drafter-categories: <...>
          # If desired, templating a file can be disabled
          synchronize-renovate-config: false
```

<!-- Version links -->

[unreleased]: https://github.com/munich-quantum-toolkit/templates/compare/v1.7.0...HEAD
[1.7.0]: https://github.com/munich-quantum-toolkit/templates/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/munich-quantum-toolkit/templates/compare/v1.5.3...v1.6.0
[1.5.1]: https://github.com/munich-quantum-toolkit/templates/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/munich-quantum-toolkit/templates/compare/v1.4.3...v1.5.0
[1.4.2]: https://github.com/munich-quantum-toolkit/templates/compare/v1.4.1...v1.4.2
[1.4.0]: https://github.com/munich-quantum-toolkit/templates/compare/v1.3.3...v1.4.0
[1.3.3]: https://github.com/munich-quantum-toolkit/templates/compare/v1.3.0...v1.3.3
[1.3.0]: https://github.com/munich-quantum-toolkit/templates/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/munich-quantum-toolkit/templates/compare/v1.1.13...v1.2.0
[1.1.13]: https://github.com/munich-quantum-toolkit/templates/compare/v1.1.3...v1.1.13
[1.1.3]: https://github.com/munich-quantum-toolkit/templates/compare/v1.1.0...v1.1.3
[1.1.0]: https://github.com/munich-quantum-toolkit/templates/compare/v1.0.0...v1.1.0
