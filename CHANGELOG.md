# Changelog

All notable changes to Easy CI are documented in this file (French version: [CHANGELOG.fr.md](CHANGELOG.fr.md), to be kept in sync).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.7] - 2026-12-01

### Changed

- Interface dependencies updated, including the new major versions of i18next (27) and react-i18next (18), along with TanStack Query, CodeMirror, React Router, Lucide, Vite…

## [0.6.6] - 2026-11-10

### Changed

- Interface dependencies updated (TanStack Query, TanStack Virtual, i18next, Lucide, Tailwind CSS, Vite…).

## [0.6.5] - 2026-11-03

### Changed

- Interface dependencies updated (TanStack Query, i18next, React Router, CodeMirror, Lucide, Vite…).

## [0.6.4] - 2026-10-24

### Security

- certifi 2026.10.19 or later is now required: earlier releases trusted the emSign roots, eight of whose intermediate authorities have compromised private keys ([GHSA-6q48-6c7w-9gw2](https://github.com/advisories/GHSA-6q48-6c7w-9gw2)). The standalone apps bundle the fixed certificate store.

## [0.6.3] - 2026-10-19

### Changed

- Interface dependencies updated (Radix UI, React, TanStack Query, i18next, Lucide…), checked in the app: windows and the command palette still return focus to the element that opened them.

## [0.6.2] - 2026-10-14

### Fixed

- Accessibility: closing a window (add a repository, publish, settings…) or the command palette now returns focus to the element that opened it, instead of the top of the page. Keyboard navigation resumes where it left off.

### Changed

- Interface dependencies updated (Radix UI, CodeMirror, TanStack Query, Vite, Lucide…), checked in the app: windows, menus, tooltips, the YAML editor and logs behave the same.

## [0.6.1] - 2026-09-18

### Fixed

- Online demo (in the browser): real-time detection did not work, because the engine started threads that the browser does not provide. In demo mode, repositories are now checked without threads; the desktop app was not affected.

### Changed

- The Linux app is now built on Ubuntu 24.04 explicitly instead of the moving `ubuntu-latest` label, which switches to Ubuntu 26 on October 19, 2026: the binary keeps running on current distributions.

## [0.6.0] - 2026-09-18

### Added

- **Real-time detection**: a run that starts (push, pull request, schedule, re-run from the platform) now shows up in the app within seconds instead of waiting for the next refresh (up to 1 minute by default). Easy CI regularly compares a fingerprint of each repository's latest runs and only rescans the repositories that changed; the overview, the repository's run list and an open run page update on their own. The check reuses the scan request, so on GitHub it uses no quota as long as nothing changes; its pace adapts to the number of repositories and each platform's quota (slower on Bitbucket) and pauses below 20% of remaining quota. Can be turned off in *Settings › Synchronization*.

### Changed

- Smoother interface: the arrival of a scan no longer blocks the window (it froze for about 100 ms per repository scanned); pages are redrawn in the background and only when data actually changes, no longer at the start and end of every request.
- “x minutes ago” labels and durations of finished runs are no longer redrawn every second: a label is refreshed at the pace of what it displays (seconds, then every 10 s, then every minute).
- Faster startup: the CI editor, pipeline generator, run comparison and documentation are loaded on first visit (about 30% less code to load at launch).

## [0.5.1] - 2026-09-16

### Fixed

- Preferences could be lost entirely: if the app was interrupted while saving (crash, battery), `settings.json` was left truncated and the next start silently reset favorites, tracked repositories, local folder links, roots and theme. Settings are now written atomically, and an unreadable file is logged.
- CI editor: a YAML file whose anchor references itself (`jobs: &j` / `build: *j`) reported “Unexpected error” instead of a diagnosis, and deeply nested aliases froze validation for several seconds on every keystroke (14 s for 22 levels, now instant).
- Runs were ordered by comparing timestamps as text, which is wrong as soon as the UTC offset changes — on a self-hosted GitLab across a daylight-saving switch, the comparison baseline and the statistics chart came out in the wrong order.
- Adding a repository from an SSH URL carrying a port (`ssh://git@host:2222/group/project.git`) derived a wrong repository name, on all three platforms; the platforms' SSH mirrors (`ssh.github.com`, `altssh.gitlab.com`, `altssh.bitbucket.org`) are now recognized, as they already were for local remotes.
- Engine texts that stayed in French in the English interface: the prefix of every YAML syntax error in the editor, network and “unknown provider” errors, and the *Installation script* label in the update dialog.
- The update check kept its result for six hours including its already-translated texts: switching language left the previous language's wording until the cache expired.
- Memory: the API response cache grew without limit over a long session, and cache entries keyed by object identity could survive a disconnection and be served to the next account.

## [0.5.0] - 2026-09-15

### Added

- **Run comparison**: a *Compare* button on every completed run shows what changed since a baseline — by default the last successful run of the same workflow (same branch, otherwise default branch), or the previous run when it succeeded; any other run can be picked. Broken, fixed, still failing, new and removed jobs, the failing step (GitHub), total and per-job duration changes, then the commits and changed files in between with a link to the platform diff. CI configuration changes and failures on the same commit (likely flaky) are pointed out. Works on GitHub, GitLab, Bitbucket and in demo mode.

### Changed

- *Settings › Tracked repositories*: the *Added manually* and *Hidden* lists collapse when they hold more than 5 repositories.

## [0.4.1] - 2026-09-15

### Added

- Troubleshooting documentation (app and READMEs): why macOS asks twice for the keychain password at startup, and how to clear the interface cache on earlier versions.

### Fixed

- After an update, the app could keep showing the previous version's interface (for example no *Notifications* section in 0.4.0 settings): the web engine cache served the old page. The interface address now changes with every installed version.

## [0.4.0] - 2026-09-15

### Added

- **Desktop notifications** when a watched pipeline fails or gets back to green: in-app message with a *View* button, and a system notification when the window is in the background (AppleScript on macOS, PowerShell toast on Windows, `notify-send` or D-Bus on Linux, web notification in the browser). *Settings › Notifications* chooses failures and/or recoveries, all repositories or favorites only, and sends a test notification; `--test-notification` does the same from a terminal.
- **Run statistics** in a new *Statistics* tab of each repository: success rate, median and P90 durations with their trend, run durations chart, and per-job success rate, durations and history over the last 20, 50 or 100 completed runs, for one or all workflows and all branches or the default branch.
- **Unstable (flaky) jobs** detection: a job that failed then passed on the same commit (job or pipeline retry) or that often alternates between success and failure is flagged, using every attempt of each run (GitHub `filter=all`, GitLab retried jobs).
- Demo mode: varying run durations, a slowing workflow and flaky tests to explore statistics, and a failing pipeline that triggers a notification.
- Links to the website and the live demo (https://easy-ci.netlify.app) in the READMEs.
- The release workflow redeploys the website so its live demo runs the new version (Netlify build hook in the `NETLIFY_BUILD_HOOK` secret, skipped with a warning when absent).
- Bilingual release notes: each GitHub Release takes the version's section from `CHANGELOG.md` and `CHANGELOG.fr.md`, and the update dialog shows them in the interface language.

### Changed

- Release notes no longer include the pull request list generated by GitHub (which listed, among others, the Homebrew cask update of the previous version).

### Fixed

- In run lists, the author no longer overlaps the branch and commit when the window is narrow: metadata is truncated and the author is shown only when the row is wide enough.

## [0.3.0] - 2026-09-14

### Added

- English interface: the app follows the system language (French or English, English otherwise) and can be switched in *Settings › Appearance* or from the sign-in screen. Built-in documentation, error messages, validation results and generated pipeline comments are translated too.
- `npm run i18n:check` (run in CI) flags hard-coded interface text and catalog mismatches.

## [0.2.0] - 2026-09-14

### Added

- One-command install and update scripts: macOS and Linux (`curl … | bash`), Windows (`irm … | iex`), with options for a specific version, a private repository or a local archive.
- Homebrew tap: `brew tap rodolphe37/easy-ci && brew install --cask easy-ci`.
- New version detection: checks the latest GitHub release at startup and every 6 hours, shows release notes and the upgrade command matching the install method (Homebrew, script, PowerShell), with *Skip this version*, a sidebar reminder and a *Settings › Updates* section.
- Windows executable version metadata.
- About section in Settings with links to the source code, issue tracker and changelog.
- Open source project files: MIT license, English and French README, contributing guide, code of conduct, security policy, support guide, issue and pull request templates, Dependabot configuration, architecture documentation.

### Changed

- Install scripts are tested in CI on the archive built for each platform, followed by a self-check of the installed app.
- The *Package* workflow no longer stores build archives (they can be kept on demand from a manual run); releases keep them for one day before publishing them.
- A failure to open the Homebrew cask pull request no longer fails the release.

### Fixed

- Homebrew cask uses the current `depends_on macos:` syntax and default URL verification (no deprecation warnings with Homebrew 7).

## [0.1.0] - 2026-09-14

First public version.

### Added

- **Monitoring** of GitHub Actions, GitLab CI/CD (including self-managed instances) and Bitbucket Pipelines, with one account per platform, automatic repository and pipeline discovery, manual additions, hidden repositories and favorites.
- **Live statuses**, overview dashboard (failing workflows, running pipelines, success rate, repository health) and command palette.
- **Run details**: jobs grouped by stage, steps, logs with ANSI colors, collapsible sections, search and timestamps, live logs on GitLab and Bitbucket, annotations, error excerpt and jump to the failing line; re-run (all or failed jobs) and cancel.
- **Local projects**: detection of Git clones in root folders, manual link or clone, branch and remote status, fetch and fast-forward pull (manual or automatic), CI file states and diffs, open in file manager, editor or terminal.
- **CI file editing** in the local clone: CodeMirror YAML editor with keyword completion, live per-platform validation with positioned errors, official GitLab CI Lint, job preview, diff, conflict protection, local commit on a new branch, push and pull/merge request creation on explicit action.
- **Pipeline generation** from the detected stack (Node.js, Python, Go, Rust, Java/Kotlin, Android, PHP, Ruby, .NET, monorepos): five-step wizard with live validated preview — steps, version matrix, cache, triggers, Docker image and deployment — written to the local clone. Deterministic templates, no AI.
- **Demo mode** with simulated repositories, running pipelines and local clones.
- Built-in documentation, light and dark themes, native window with app icons for macOS, Windows and Linux.
- Project CI/CD: lint and tests on Linux, macOS and Windows, standalone PyInstaller apps for macOS (Apple Silicon and Intel), Windows and Linux, automated GitHub Releases with SHA-256 checksums.

[Unreleased]: https://github.com/rodolphe37/easy-ci/compare/v0.6.7...HEAD
[0.6.7]: https://github.com/rodolphe37/easy-ci/compare/v0.6.6...v0.6.7
[0.6.6]: https://github.com/rodolphe37/easy-ci/compare/v0.6.5...v0.6.6
[0.6.5]: https://github.com/rodolphe37/easy-ci/compare/v0.6.4...v0.6.5
[0.6.4]: https://github.com/rodolphe37/easy-ci/compare/v0.6.3...v0.6.4
[0.6.3]: https://github.com/rodolphe37/easy-ci/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/rodolphe37/easy-ci/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/rodolphe37/easy-ci/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/rodolphe37/easy-ci/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/rodolphe37/easy-ci/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/rodolphe37/easy-ci/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/rodolphe37/easy-ci/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/rodolphe37/easy-ci/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/rodolphe37/easy-ci/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/rodolphe37/easy-ci/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/rodolphe37/easy-ci/releases/tag/v0.1.0
