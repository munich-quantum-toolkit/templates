<!-- Entries in each category are sorted by merge time, with the latest PRs appearing first. -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on a mixture of [Keep a Changelog] and [Common Changelog].
This project adheres to [Semantic Versioning], with the exception that minor
releases may include breaking changes.

## [Unreleased]

### Changed

- 🤖 Streamline the generated agent guide and correct the test paths and Nox
  session guidance for Python projects ([#576]) ([**@burgholzer**])

## [1.8.2] - 2026-12-30

### Changed

- 📝 Show how to create and activate a virtual environment in the Python
  installation guide ([#572]) ([**@simon1hofmann**])
- 📝 Use tool names consistently across all guides ([#573])
  ([**@simon1hofmann**])
- 📝 Document the post-release development version bump in the contribution
  guide ([#563]) ([**@denialhaag**])
- 🔧 Add gitmojis to Renovate's CMake dependency updates ([#562])
  ([**@denialhaag**])

### Fixed

- 🐛 Preserve the link to the uv tip in the Markdown installation guide ([#571])
  ([**@simon1hofmann**])

## [1.8.1] - 2026-12-18

### Changed

- 🔧 Adjust Renovate's grouping and auto-merge rules ([#548])
  ([**@denialhaag**])

## [1.8.0] - 2026-12-04

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#180)._

### Changed

- 📝 Document the new release workflow in the contribution guide ([#538])
  ([**@denialhaag**])
- 📝 Update the installation guide to use `importlib.metadata` to verify
  successful package installation ([#535]) ([**@denialhaag**])

### Removed

- 🔥 Drop support for synchronizing the Release Drafter configuration ([#538])
  ([**@denialhaag**])

## [1.7.1] - 2026-12-01

### Changed

- 📝 Remove platform-specific virtual environment setup from the `uv`
  installation example ([#531]) ([**@denialhaag**])
- ⬆️ Update prek to 0.6.0 ([#525]) ([**@denialhaag**])
- 📝 Link contribution guide to the default documentation version ([#524])
  ([**@denialhaag**])

## [1.7.0] - 2026-11-24

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#170)._

### Added

- ✨ Add a `package` input for package names and source paths that differ from
  the repository name ([#498]) ([**@denialhaag**])

### Changed

- 🔧 Enable Renovate updates for PEP 723 scripts and annotated CMake dependency
  pins, with separate PRs for CMake updates ([#508], [#512], [#513], [#514])
  ([**@burgholzer**], [**@denialhaag**])
- 🤖 Clarify testing and PR description guidance in agent instructions ([#510])
  ([**@denialhaag**])
- 📝 Clarify documentation build instructions in the contribution guide ([#509])
  ([**@denialhaag**])
- 🔧 Use cron for Renovate's weekend schedule and limit version automerge to
  explicit patch and minor update groups ([#508]) ([**@burgholzer**])
- 🔧 Exclude bot co-authors in the Release Drafter template ([#501])
  ([**@denialhaag**])
- 📝 Clarify changelog guidance in agent instructions and contribution guides to
  focus on noteworthy user impact ([#491]) ([**@simon1hofmann**])

### Fixed

- 📝 Document virtual environment creation and activation, and use `uvx nox` in
  Python setup and contribution guides ([#490]) ([**@simon1hofmann**])
- 🐛 Correct the SSH clone URL in generated installation guides ([#488])
  ([**@simon1hofmann**])

## [1.6.0] - 2026-10-24

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#160)._

### Changed

- 🔧 Update Release Drafter template to credit co-authors and first-time
  contributors ([#482]) ([**@denialhaag**])
- 📝 Update agent instructions to require full project names in documentation,
  code comments, and public text ([#477]) ([**@simon1hofmann**])
- 📝 Document Ubuntu 26.04 CI runners for x64 and ARM ([#453])
  ([**@denialhaag**])

### Removed

- 🔥 Remove support for the `c++-mlir-python` project type ([#452])
  ([**@denialhaag**])

## [1.5.3] - 2026-09-11

### Changed

- 📝 Document shared Ninja CMake presets for all platforms ([#444])
  ([**@denialhaag**])

## [1.5.2] - 2026-09-11

### Changed

- 📝 Document LLVM/MLIR installation before the first package build ([#438])
  ([**@burgholzer**])
- 📝 Correct documentation build and link-check commands, explain executable
  notebooks and system prerequisites, and document MQT Core's native Doxygen
  HTML integration ([#438]) ([**@burgholzer**])

## [1.5.1] - 2026-09-06

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#151)._

### Added

- ✨ Synchronize `.gitignore` for repositories with `project-type: other`
  ([#427]) ([**@denialhaag**])

### Changed

- 📝 Document CMake 3.28 requirement ([#433]) ([**@burgholzer**])

## [1.5.0] - 2026-09-03

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#150)._

### Added

- ✨ Synchronize `.gitignore` file ([#415], [#417]) ([**@denialhaag**])

### Changed

- 📝 Document `nanobind` 3 split-mode wheels ([#423]) ([**@denialhaag**])
- 📝 Document LLVM 23.1 for MLIR projects ([#422]) ([**@denialhaag**])
- 📝 Document Python 3.11+ and Apple silicon support ([#416])
  ([**@denialhaag**])

### Fixed

- 🐛 Keep release drafts branch-specific and shorten change entries with GitHub
  autolinks ([#424]) ([**@burgholzer**])

## [1.4.3] - 2026-08-26

### Added

- 🔒️ Set up `zizmor` to check the action for security issues ([#405], [#406])
  ([**@denialhaag**])

### Changed

- 📝 Document reduced test matrix for draft pull requests ([#411])
  ([**@denialhaag**])
- 📝 Link contribution guide to stable documentation ([#410])
  ([**@denialhaag**])
- 📝 Remove mention of extensive tests from contribution guide ([#404])
  ([**@denialhaag**])
- 🤖 Improve prose, terminology, and test guidance in AGENTS.md ([#399])
  ([**@denialhaag**])

## [1.4.2] - 2026-07-29

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#142)._

### Changed

- 🔧 Migrate Release Drafter configuration to the current category schema, and
  group CI and tooling changes together ([#386]) ([**@burgholzer**])
- 📝 Require LLVM/MLIR for `c++-mlir-python` projects and remove the obsolete
  instructions for disabling MLIR ([#384]) ([**@burgholzer**])
- 🤖 Require disclosure of AI assistance in the PR description and recommend
  commit-level `Assisted-by` attribution ([#383]) ([**@burgholzer**])
- 🤖 Improve test guidance in AGENTS.md ([#383]) ([**@burgholzer**])

## [1.4.1] - 2026-07-24

### Fixed

- 🩹 Remove hidden Unicode characters in contribution guide ([#377])
  ([**@denialhaag**])

## [1.4.0] - 2026-07-15

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#140)._

### Changed

- 🤖 Permit AI agents to perform explicitly authorized coding and GitHub tasks
  while requiring human review, visible disclosure on public text, and commit
  attribution ([#369]) ([**@burgholzer**])
- 🤖 Clarify that repositories with project-specific agent instructions can
  disable `AGENTS.md` synchronization without disabling the shared AI usage
  policy ([#369]) ([**@burgholzer**])

## [1.3.3] - 2026-07-01

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#133)._

### Added

- ✨ Add input for specifying the base branch of the templating PRs ([#362])
  ([**@denialhaag**])

## [1.3.2] - 2026-06-30

### Changed

- 🔧 Configure `rumdl` to use `reflow-mode = "normalize"` ([#351])
  ([**@denialhaag**])

## [1.3.1] - 2026-06-17

### Fixed

- 🐛 Run `prek` from root of target repository ([#344]) ([**@denialhaag**])

## [1.3.0] - 2026-06-16

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#130)._

### Added

- 📝 Update CodeRabbit instructions in contribution guide ([#327])
  ([**@denialhaag**])
- 📝 Update contribution and installation guides to reference `prek` instead of
  `pre-commit` ([#326]) ([**@denialhaag**])
- 📝 Update contribution guide with details on `AGENTS.md` ([#323])
  ([**@denialhaag**])
- 📝 Update contribution guide with details on CMake presets ([#310], [#323])
  ([**@denialhaag**])

### Changed

- ✨ Format rendered templates with `prek` to ensure they satisfy all checks
  ([#338]) ([**@denialhaag**])
- 🔧 Set up `rumdl` for linting and formatting Markdown files ([#322], [#328],
  [#332]) ([**@denialhaag**])
- 💚 Update templating workflow to use `client-id` instead of `app-id` ([#311])
  ([**@burgholzer**])
- 🎨 Improve Release Drafter configuration to use GitHub's native author links
  ([#303], [#316]) ([**@denialhaag**])
- 📝 Update link to license file in AI usage guidelines ([#283])
  ([**@denialhaag**])
- 📝 Update default macOS runners in contribution guide ([#282])
  ([**@denialhaag**])

## [1.2.0] - 2026-03-12

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#120)._

### Added

- 🤖 Synchronize `AGENTS.md` file ([#247]) ([**@denialhaag**])
- 🤖 Add a dedicated page on the use of AI ([#237]) ([**@ystade**],
  [**@burgholzer**])

### Changed

- 📝 Update contribution guide to encourage contributors to apply suggestions
  ([#241]) ([**@denialhaag**])
- 🔧 Update Renovate configuration to remove `nanobind` from group of minor
  updates ([#238]) ([**@denialhaag**])
- 📝 Update PR template with AI-related information ([#237]) ([**@ystade**],
  [**@burgholzer**])
- 📝 Update AI section in the contribution guide ([#237]) ([**@ystade**],
  [**@burgholzer**])

## [1.1.13] - 2026-03-03

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#1113)._

### Added

- 📝 Synchronize `docs/tooling.md` page ([#223]) ([**@mhmohona**],
  [**@burgholzer**])
- 📝 Add documentation for setting up MLIR and add `c++-mlir-python` as possible
  `project-type` ([#223]) ([**@mhmohona**], [**@burgholzer**])
- 🔧 Add exclude labels to Release Drafter configuration ([#196])
  ([**@burgholzer**])

### Changed

- 📝 Update list of runners in contribution guide ([#210]) ([**@denialhaag**])
- 👷 Create templating PRs only when the action runs on `main` ([#203])
  ([**@denialhaag**])
- 🔧 Tweak Renovate configuration ([#197]) ([**@burgholzer**])

### Fixed

- 🐛 Remove empty section title from Release Drafter template ([#201])
  ([**@denialhaag**])
- 🐛 Use unique branch names for templating PRs ([#190]) ([**@denialhaag**])

## [1.1.12] - 2026-01-09

### Changed

- 📝 Add documentation for setting up dev environment with `uv` ([#182])
  ([**@adnathanail**])
- 🔧 Remove instructions to install `nox` as it is installed by default ([#182])
  ([**@adnathanail**])
- 🔧 Replace recommendation to use `pre-commit` with `prek` ([#182])
  ([**@adnathanail**])

## [1.1.11] - 2025-12-06

### Changed

- 🔧 Group all patch version updates into a single Renovate PR ([#160])
  ([**@burgholzer**])
- 🔧 Use more Renovate presets ([#160]) ([**@burgholzer**])

## [1.1.10] - 2025-11-20

### Fixed

- 🐛 Fix broken link in `CONTRIBUTING.md` ([#126]) ([**@Ectras**])

## [1.1.9] - 2025-10-13

### Fixed

- 🐛 Fix working directory of action ([#102]) ([**@denialhaag**])

## [1.1.8] - 2025-10-13

### Fixed

- 🐛 Fix call of templating script in action ([#100]) ([**@denialhaag**])

## [1.1.7] - 2025-10-11

### Added

- ✅ Add tests checking that templates render correctly ([#67])
  ([**@denialhaag**])

### Changed

- 👷 Use `pep440` versioning for all `pre-commit` dependencies ([#90])
  ([**@denialhaag**])
- 📝 Mention `macos-15-intel` runner in contribution guide ([#79])
  ([**@denialhaag**])

## [1.1.6] - 2025-09-08

### Changed

- 🎨 Use `pinGitHubActionDigestsToSemver` helper in Renovate configuration
  ([#66]) ([**@denialhaag**])
- 🎨 Improve wording in installation guide ([#66]) ([**@denialhaag**])

## [1.1.5] - 2025-09-02

### Changed

- 🎨 Improve Renovate configuration ([#59]) ([**@denialhaag**])

## [1.1.4] - 2025-09-02

### Fixed

- 🐛 Allow `name` to contain whitespace character ([#58]) ([**@denialhaag**])

### Changed

- 🎨 Improve wording in issue templates ([#57]) ([**@denialhaag**])

## [1.1.3] - 2025-09-02

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#113)._

### Added

- 🎨 Add `has_changelog_and_upgrade_guide` flag to make templates more generic
  ([#55]) ([**@denialhaag**])
- 🎨 Add `other` as possible `project-type` ([#54]) ([**@denialhaag**])

### Changed

- 🎨 Add `hpca` key to `lit_header.bib` ([#53]) ([**@denialhaag**])

## [1.1.2] - 2025-09-01

### Fixed

- 🐛 Fix whitespace in installation guide ([#51]) ([**@denialhaag**])

## [1.1.1] - 2025-09-01

### Fixed

- 🐛 Fix whitespaces in rendered templates ([#50]) ([**@denialhaag**])

## [1.1.0] - 2025-08-28

_If you are upgrading: please see [`UPGRADING.md`](UPGRADING.md#110)._

### Added

- ✨ Synchronize documentation utilities such as `page.html` and `custom.css`
  ([#45]) ([**@denialhaag**])
- ✨ Synchronize contribution guide ([#31]) ([**@denialhaag**],
  [**@burgholzer**])
- ✨ Synchronize installation guide ([#31]) ([**@denialhaag**],
  [**@burgholzer**])
- ✨ Synchronize Renovate config ([#25]) ([**@denialhaag**])
- ✨ Synchronize Release Drafter template ([#24]) ([**@denialhaag**])
- ✨ Synchronize support resources ([#23]) ([**@denialhaag**])
- ✨ Synchronize issue templates ([#21]) ([**@denialhaag**])

### Changed

- 🚚 Rename `support.md` to `SUPPORT.md` ([#31]) ([**@denialhaag**])

### Fixed

- 🐛 Fix emojis in Renovate config ([#32]) ([**@denialhaag**])

## [1.0.0] - 2025-07-09

### Added

- 👷 Add initial version of action ([#1]) ([**@denialhaag**])

### Removed

- 🔥 Drop support for custom changes ([#13]) ([**@denialhaag**])

<!-- Version links -->

[unreleased]: https://github.com/munich-quantum-toolkit/templates/compare/v1.8.2...HEAD
[1.8.2]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.8.2
[1.8.1]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.8.1
[1.8.0]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.8.0
[1.7.1]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.7.1
[1.7.0]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.7.0
[1.6.0]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.6.0
[1.5.3]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.5.3
[1.5.2]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.5.2
[1.5.1]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.5.1
[1.5.0]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.5.0
[1.4.3]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.4.3
[1.4.2]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.4.2
[1.4.1]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.4.1
[1.4.0]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.4.0
[1.3.3]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.3.3
[1.3.2]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.3.2
[1.3.1]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.3.1
[1.3.0]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.3.0
[1.2.0]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.2.0
[1.1.13]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.13
[1.1.12]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.12
[1.1.11]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.11
[1.1.10]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.10
[1.1.9]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.9
[1.1.8]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.8
[1.1.7]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.7
[1.1.6]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.6
[1.1.5]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.5
[1.1.4]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.4
[1.1.3]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.3
[1.1.2]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.2
[1.1.1]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.1
[1.1.0]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.1.0
[1.0.0]: https://github.com/munich-quantum-toolkit/templates/releases/tag/v1.0.0

<!-- PR links (sorted by PR number in descending order) -->

[#576]: https://github.com/munich-quantum-toolkit/templates/pull/576
[#573]: https://github.com/munich-quantum-toolkit/templates/pull/573
[#572]: https://github.com/munich-quantum-toolkit/templates/pull/572
[#571]: https://github.com/munich-quantum-toolkit/templates/pull/571
[#563]: https://github.com/munich-quantum-toolkit/templates/pull/563
[#562]: https://github.com/munich-quantum-toolkit/templates/pull/562
[#548]: https://github.com/munich-quantum-toolkit/templates/pull/548
[#538]: https://github.com/munich-quantum-toolkit/templates/pull/538
[#535]: https://github.com/munich-quantum-toolkit/templates/pull/535
[#531]: https://github.com/munich-quantum-toolkit/templates/pull/531
[#525]: https://github.com/munich-quantum-toolkit/templates/pull/525
[#524]: https://github.com/munich-quantum-toolkit/templates/pull/524
[#514]: https://github.com/munich-quantum-toolkit/templates/pull/514
[#513]: https://github.com/munich-quantum-toolkit/templates/pull/513
[#512]: https://github.com/munich-quantum-toolkit/templates/pull/512
[#510]: https://github.com/munich-quantum-toolkit/templates/pull/510
[#509]: https://github.com/munich-quantum-toolkit/templates/pull/509
[#508]: https://github.com/munich-quantum-toolkit/templates/pull/508
[#501]: https://github.com/munich-quantum-toolkit/templates/pull/501
[#498]: https://github.com/munich-quantum-toolkit/templates/pull/498
[#491]: https://github.com/munich-quantum-toolkit/templates/pull/491
[#490]: https://github.com/munich-quantum-toolkit/templates/pull/490
[#488]: https://github.com/munich-quantum-toolkit/templates/pull/488
[#482]: https://github.com/munich-quantum-toolkit/templates/pull/482
[#477]: https://github.com/munich-quantum-toolkit/templates/pull/477
[#453]: https://github.com/munich-quantum-toolkit/templates/pull/453
[#452]: https://github.com/munich-quantum-toolkit/templates/pull/452
[#444]: https://github.com/munich-quantum-toolkit/templates/pull/444
[#438]: https://github.com/munich-quantum-toolkit/templates/pull/438
[#433]: https://github.com/munich-quantum-toolkit/templates/pull/433
[#427]: https://github.com/munich-quantum-toolkit/templates/pull/427
[#424]: https://github.com/munich-quantum-toolkit/templates/pull/424
[#423]: https://github.com/munich-quantum-toolkit/templates/pull/423
[#422]: https://github.com/munich-quantum-toolkit/templates/pull/422
[#417]: https://github.com/munich-quantum-toolkit/templates/pull/417
[#416]: https://github.com/munich-quantum-toolkit/templates/pull/416
[#415]: https://github.com/munich-quantum-toolkit/templates/pull/415
[#411]: https://github.com/munich-quantum-toolkit/templates/pull/411
[#410]: https://github.com/munich-quantum-toolkit/templates/pull/410
[#406]: https://github.com/munich-quantum-toolkit/templates/pull/406
[#405]: https://github.com/munich-quantum-toolkit/templates/pull/405
[#404]: https://github.com/munich-quantum-toolkit/templates/pull/404
[#399]: https://github.com/munich-quantum-toolkit/templates/pull/399
[#386]: https://github.com/munich-quantum-toolkit/templates/pull/386
[#384]: https://github.com/munich-quantum-toolkit/templates/pull/384
[#383]: https://github.com/munich-quantum-toolkit/templates/pull/383
[#377]: https://github.com/munich-quantum-toolkit/templates/pull/377
[#369]: https://github.com/munich-quantum-toolkit/templates/pull/369
[#362]: https://github.com/munich-quantum-toolkit/templates/pull/362
[#351]: https://github.com/munich-quantum-toolkit/templates/pull/351
[#344]: https://github.com/munich-quantum-toolkit/templates/pull/344
[#338]: https://github.com/munich-quantum-toolkit/templates/pull/338
[#332]: https://github.com/munich-quantum-toolkit/templates/pull/332
[#328]: https://github.com/munich-quantum-toolkit/templates/pull/328
[#327]: https://github.com/munich-quantum-toolkit/templates/pull/327
[#326]: https://github.com/munich-quantum-toolkit/templates/pull/326
[#323]: https://github.com/munich-quantum-toolkit/templates/pull/323
[#322]: https://github.com/munich-quantum-toolkit/templates/pull/322
[#316]: https://github.com/munich-quantum-toolkit/templates/pull/316
[#311]: https://github.com/munich-quantum-toolkit/templates/pull/311
[#310]: https://github.com/munich-quantum-toolkit/templates/pull/310
[#303]: https://github.com/munich-quantum-toolkit/templates/pull/303
[#283]: https://github.com/munich-quantum-toolkit/templates/pull/283
[#282]: https://github.com/munich-quantum-toolkit/templates/pull/282
[#247]: https://github.com/munich-quantum-toolkit/templates/pull/247
[#241]: https://github.com/munich-quantum-toolkit/templates/pull/241
[#238]: https://github.com/munich-quantum-toolkit/templates/pull/238
[#237]: https://github.com/munich-quantum-toolkit/templates/pull/237
[#223]: https://github.com/munich-quantum-toolkit/templates/pull/223
[#210]: https://github.com/munich-quantum-toolkit/templates/pull/210
[#203]: https://github.com/munich-quantum-toolkit/templates/pull/203
[#201]: https://github.com/munich-quantum-toolkit/templates/pull/201
[#197]: https://github.com/munich-quantum-toolkit/templates/pull/197
[#196]: https://github.com/munich-quantum-toolkit/templates/pull/196
[#190]: https://github.com/munich-quantum-toolkit/templates/pull/190
[#182]: https://github.com/munich-quantum-toolkit/templates/pull/182
[#160]: https://github.com/munich-quantum-toolkit/templates/pull/160
[#126]: https://github.com/munich-quantum-toolkit/templates/pull/126
[#102]: https://github.com/munich-quantum-toolkit/templates/pull/102
[#100]: https://github.com/munich-quantum-toolkit/templates/pull/100
[#90]: https://github.com/munich-quantum-toolkit/templates/pull/90
[#79]: https://github.com/munich-quantum-toolkit/templates/pull/79
[#67]: https://github.com/munich-quantum-toolkit/templates/pull/67
[#66]: https://github.com/munich-quantum-toolkit/templates/pull/66
[#59]: https://github.com/munich-quantum-toolkit/templates/pull/59
[#58]: https://github.com/munich-quantum-toolkit/templates/pull/58
[#57]: https://github.com/munich-quantum-toolkit/templates/pull/57
[#55]: https://github.com/munich-quantum-toolkit/templates/pull/55
[#54]: https://github.com/munich-quantum-toolkit/templates/pull/54
[#53]: https://github.com/munich-quantum-toolkit/templates/pull/53
[#51]: https://github.com/munich-quantum-toolkit/templates/pull/51
[#50]: https://github.com/munich-quantum-toolkit/templates/pull/50
[#45]: https://github.com/munich-quantum-toolkit/templates/pull/45
[#32]: https://github.com/munich-quantum-toolkit/templates/pull/32
[#31]: https://github.com/munich-quantum-toolkit/templates/pull/31
[#25]: https://github.com/munich-quantum-toolkit/templates/pull/25
[#24]: https://github.com/munich-quantum-toolkit/templates/pull/24
[#23]: https://github.com/munich-quantum-toolkit/templates/pull/23
[#21]: https://github.com/munich-quantum-toolkit/templates/pull/21
[#13]: https://github.com/munich-quantum-toolkit/templates/pull/13
[#1]: https://github.com/munich-quantum-toolkit/templates/pull/1

<!-- Contributor -->

[**@burgholzer**]: https://github.com/burgholzer
[**@denialhaag**]: https://github.com/denialhaag
[**@Ectras**]: https://github.com/Ectras/
[**@adnathanail**]: https://github.com/adnathanail
[**@mhmohona**]: https://github.com/mhmohona
[**@ystade**]: https://github.com/ystade
[**@simon1hofmann**]: https://github.com/simon1hofmann

<!-- General links -->

[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
[Common Changelog]: https://common-changelog.org
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
