# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [0.4.2](https://github.com/morellodev/arbor/compare/v0.4.1...v0.4.2) - 2026-12-09

### Fixed

- ignore worktree_dir names that NTFS or HFS+ open as .git ([#40](https://github.com/morellodev/arbor/pull/40))
- ignore a repo's worktree_dir when it goes through a symlink

## [0.4.1](https://github.com/morellodev/arbor/compare/v0.4.0...v0.4.1) - 2026-10-09

### Fixed

- guard the macOS bash login line instead of guessing whether it sources bashrc
- keep queued zsh completions intact and detect bashrc sourcing precisely
- load bash integration in both login and non-login shells on macOS
- align picker columns around missing worktrees and count them in summaries
- find existing shell setups and defer zsh compinit to the first prompt
- keep a finished clone when its worktree folder is taken
- use a rebasing worktree's branch in every command
- read worktree lists NUL-separated so paths with newlines parse
- show plain picker text, aligned wide branch names and ~ for a symlinked HOME
- read config.toml only in commands that use it and reject ~user paths
- install shell integration where each shell reads it and load cleanly
- resolve add branches from any remote and validate them first
- list and fetch every repo with --all and flag missing worktrees
- let clone recover from failures and remotes without a default branch
- exit with an error when fetch --all, clean or rm -d partly fail
- find worktrees by branch during a rebase or bisect
- keep clean and rm from discarding work in progress

### Other

- simplify release workflows
- align release pipeline with release-plz docs

## [0.4.0](https://github.com/morellodev/arbor/compare/v0.3.4...v0.4.0) - 2026-10-09

### Fixed

- [**breaking**] skip the cloned repo's post_create hooks unless --hooks is passed
- [**breaking**] only honor a repo's worktree_dir when it stays inside the working tree
- escape terminal control characters in repo-supplied text
- treat only explicit local paths as clone sources and name them after their directory
- find the subcommand after global flags in the shell wrapper and completions
- leave dirty worktrees in place in clean unless --force is passed
- only list repos_dir entries that are repositories themselves in --all
- resolve relative paths in config.toml against the arbor config dir

### Other

- skip the control-character path test on windows

## [0.3.4](https://github.com/morellodev/arbor/compare/v0.3.3...v0.3.4) - 2026-10-09

### Fixed

- detect shell integration added without an explicit shell argument
- refuse to reuse a worktree path that belongs to another branch
- return the existing worktree when add targets a branch checked out elsewhere
- decide stdout colors from stdout instead of stderr
- keep flag completion in bash for commands with branch completion
- ignore trailing slashes when deriving the repo name from a clone url
- read worktree_dir from HEAD when adding a worktree in a bare repo
- keep only the default branch after a bare clone so later adds use fresh remote refs
- leave the current worktree before clean removes it
- resolve the innermost worktree when worktrees are nested in the main checkout

### Other

- replace demo gif with intro video

## [0.3.3](https://github.com/morellodev/arbor/compare/v0.3.2...v0.3.3) - 2026-10-09

### Fixed

- resolve home directory from USERPROFILE on windows

### Other

- update workflow actions and use pinned toolchain
- update rust toolchain to 1.99.0
- *(deps)* update dependencies
- gate unix-only test imports to fix windows warnings

## [0.3.2](https://github.com/morellodev/arbor/compare/v0.3.1...v0.3.2) - 2026-10-09

### Fixed

- pluralize worktree count in list summary

### Other

- *(ci)* align release-plz config with upstream docs
- revamp demo tape for clarity and impact

## [0.3.1](https://github.com/morellodev/arbor/compare/v0.3.0...v0.3.1) - 2026-03-18

### Added

- add interactive selection and '.' support to remove command

### Fixed

- chdir before removing worktree to fix Windows permission error

### Other

- split integration tests into per-command files
- consolidate shared patterns and fix inconsistencies

## [0.3.0](https://github.com/morellodev/arbor/compare/v0.2.6...v0.3.0) - 2026-03-17

### Added

- use structured output for `prune`
- add interactive fuzzy selection to `dir`
- [**breaking**] remove `--repo` flag from `add`
- print branch tip commit hash on `remove -d`
- add `--base` flag to `add` for specifying branch start-point
- warn when `add` creates a brand-new branch
- [**breaking**] absorb `status` into `list` with `--short` flag
- show `*` indicator next to current worktree in listings

### Fixed

- canonicalize both paths in `cwd_is_inside` for Windows compatibility

## [0.2.6](https://github.com/morellodev/arbor/compare/v0.2.5...v0.2.6) - 2026-03-17

### Added

- add `cd` alias for the `switch` command

### Fixed

- reset SIGPIPE to prevent broken pipe panic when piping stdout
- redirect help/version/error output to stderr

## [0.2.5](https://github.com/morellodev/arbor/compare/v0.2.4...v0.2.5) - 2026-03-16

### Added

- interactive fuzzy selection for `arbor switch`

## [0.2.4](https://github.com/morellodev/arbor/compare/v0.2.3...v0.2.4) - 2026-03-16

### Added

- per-project worktree directory override via .arbor.toml

### Other

- gate release PR on CI success

## [0.2.3](https://github.com/morellodev/arbor/compare/v0.2.2...v0.2.3) - 2026-03-16

### Added

- interactive shell init setup with --inject flag

## [0.2.2](https://github.com/morellodev/arbor/compare/v0.2.1...v0.2.2) - 2026-03-15

### Added

- add post-create hooks for worktrees

### Fixed

- enable git_only mode in release-plz config
- isolate git config in integration tests to fix Windows flakiness

### Other

- add diagnostic stderr to add_no_arbor_toml_succeeds_silently
- add tapes for arbor clean showcase
- move tapes to tapes/ directory and rewrite demo
- deduplicate conditions, add safeguards, fix SHA computation
- fix workflow conditions and improve release pipeline
- fix release workflow for merge commits from release PRs

## [0.2.1](https://github.com/morellodev/arbor/compare/v0.2.0...v0.2.1) - 2026-03-15

### Added

- auto-generate shell completions with clap_complete
- add aggregate summaries for --all batch operations
- use icons and compact notation in worktree tables
- add helpful suggestions to dir and remove error messages
- respect NO_COLOR env var and add --color global flag
- add `arbor clean` command and auto-cd out of removed worktrees

### Fixed

- skip remove-from-inside-worktree tests on Windows
- align columns in arbor clean worktree list
- enable ANSI-aware column alignment in tables

### Other

- reuse print_note in fetch summary and single-pass batch aggregation
- require fmt and clippy checks before every commit
- fix clippy print_with_newline warnings
- update CLAUDE.md for auto-generated completions
- update transitive dependencies
- reorder config fields to match struct declaration
- prevent duplicate release PR on release merge

## [0.2.0](https://github.com/morellodev/arbor/compare/v0.1.2...v0.2.0) - 2026-03-14

### Added

- [**breaking**] improve shell setup UX and consolidate display helpers

## [0.1.2](https://github.com/morellodev/arbor/compare/v0.1.1...v0.1.2) - 2026-03-14

### Added

- auto-cd and dynamic completions for shell init
- add switch command and --all flag for status and fetch

### Fixed

- resolve branch names in remove and force-delete with -f -d

### Other

- bump GitHub Actions to Node 22 versions
- add pre-built binaries install section to README
- add integration tests for new features
- add Windows binary to release pipeline
- add usage examples to help text, update README and CLAUDE.md
- extract shared helpers and clean up display
- split git module into submodules

## [0.1.1](https://github.com/morellodev/arbor/compare/v0.1.0...v0.1.1) - 2026-03-13

### Added

- fix repo detection from worktrees and improve CLI feedback

### Other

- clarify commit type conventions for version bumps

## [0.1.0] - 2026-03-13

### Added

- `arbor clone` — clone a repo as a bare repository with GitHub shorthand support (`user/repo`)
- `arbor add` — create worktrees for existing, remote, or new branches
- `arbor list` — list worktrees with table or JSON output
- `arbor remove` — remove worktrees with optional branch deletion
- `arbor status` — show dirty/clean state and ahead/behind counts
- `arbor dir` — print worktree path for a branch
- `arbor fetch` — fetch from origin
- `arbor prune` — remove stale worktree references
- `arbor init` — shell integration for bash, zsh, and fish
- `arbor completions` — generate shell completions
- Configuration via `~/.arbor/config.toml`
