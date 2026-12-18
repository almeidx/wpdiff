# Changelog

All notable changes to this project will be documented in this file.


## [1.0.3] - 2026-12-18

- build: add a pacman package (#69)
- deps: Update patch/minor dependencies (#66)
- deps: Lock file maintenance (#68)
- deps: Lock file maintenance (#67)


## [1.0.2] - 2026-12-15

- build: include LICENSE in the release archive (#64)
- deps: Update Rust crate walkdir to v3 (#62)
- deps: Lock file maintenance (#63)
- deps: Update patch/minor dependencies (#61)
- deps: Lock file maintenance (#60)
- deps: Update Rust crate zip to 9.9.0 (#59)


## [1.0.1] - 2026-12-03

- docs: remove the tarball install instructions
- docs: drop the RHEL 8 note from the install instructions
- feat: publish .deb and .rpm packages to a signed package repository


## [1.0.0] - 2026-11-29

- chore(renovate): run on fridays and tidy config
- chore: clean up changelog and readme
- test: compare the created file's content instead of asserting is_empty
- fix: carry empty new files through an upgrade
- fix: keep line endings when resolving fuzzy matches interactively
- fix: report files that differ only in bytes that are not valid UTF-8
- fix: stop pointing at a deleted directory when an upgrade is declined
- docs: stop naming vendor/ as an example of a hidden artifact
- fix: number rejected hunks from one in the .rej file
- fix: discover plugins whose PHP files are not valid UTF-8
- fix: find the plugins directory the same way for --all and one plugin
- fix: always print the result line of an --all scan
- deps: Lock file maintenance (#56)
- deps: Update patch/minor dependencies (#55)
- fix: swap the upgraded plugin in with one atomic exchange
- ci: drop the macOS release target
- fix: reject options a subcommand cannot use when given before it
- fix: print one valid JSON document for --all --json
- fix: list the local changes an upgrade does not carry over
- fix: keep the final newline of files patched during upgrade
- fix: match artifact directories by whole name, not substring
- fix: reject the current release as a stand-in for another version
- fix: refuse zip entries that escape the extraction directory
- refactor: untangle CLI, diff, source, and upgrade modules
- deps: Lock file maintenance (#54)
- deps: Update patch/minor dependencies (#53)
- deps: Lock file maintenance (#52)
- deps: Update Rust crate zip to 9.5.1 (#51)
- deps: Lock file maintenance (#50)
- deps: Update patch/minor dependencies (#49)
- deps: Lock file maintenance (#48)
- deps: Update patch/minor dependencies (#47)
- deps: Lock file maintenance (#46)
- deps: Update Rust crate zip to 9.0.5 (#45)
- deps: Lock file maintenance (#44)
- deps: Update patch/minor dependencies (#43)
- deps: Lock file maintenance (#41)
- deps: Update Rust crate zip to v9 (#42)
- deps: Lock file maintenance (#40)
- deps: Lock file maintenance (#39)
- chore: delete CLAUDE.md symlink
- deps: Lock file maintenance (#38)
- deps: Update Rust crate clap to 4.6.7 (#37)
- deps: Lock file maintenance (#36)
- deps: Update Rust crate reqwest to 0.13.5 (#35)
- deps: Lock file maintenance (#34)
- deps: Lock file maintenance (#33)
- deps: Update Rust crate log to 0.4.34 (#32)
- deps: Lock file maintenance (#31)
- deps: Update Rust crate similar to 3.2.0 (#30)
- deps: Lock file maintenance (#29)
- deps: Lock file maintenance (#28)
- deps: Update patch/minor dependencies (#27)
- deps: Lock file maintenance (#26)
- chore: schedule Renovate updates for Saturday mornings
- deps: Lock file maintenance (#25)
- deps: Update Rust crate clap to 4.6.4 (#24)
- deps: Update patch/minor dependencies (#23)
- deps: Update Rust crate anyhow to 1.0.104 (#22)
- deps: Lock file maintenance (#21)
- deps: Update patch/minor dependencies (#20)
- deps: Lock file maintenance (#19)
- deps: Update Rust crate regex to 1.13.0 (#18)
- deps: Lock file maintenance (#17)
- deps: Update Rust crate indicatif to 0.18.6 (#16)
- deps: Update patch/minor dependencies (#15)
- deps: Update patch/minor dependencies to 0.4.33 (#14)
- deps: Lock file maintenance (#13)
- docs: prefer homebrew install


## [0.1.1-alpha.2] - 2026-06-18

- deps: Update actions/checkout action to v7 (#11)

## [0.1.1-alpha.1] - 2026-06-18

- deps: Update patch/minor dependencies (#8)
- deps: Update Rust crate zip to v8 (#4)
- deps: Update Rust crate similar to v3 (#3)
- chore: align cli infra
- Add Renovate configuration file
- fix: honor global CLI flags across subcommands
- Build(deps): Bump rand in the cargo group across 1 directory (#1)
- Add comprehensive test coverage across all modules
- Refactor: extract upgrade.rs, add tests, update docs
- Add latest version display, interactive conflict resolver, and code cleanup
- Fix CI: rustfmt and clippy compliance
- Add CI and release workflows
- Enable pedantic clippy and fix all warnings
- Add unit tests for pure functions
- Add AGENTS.md and CLAUDE.md symlink
- Add README with usage documentation
- Improve error messages for common user mistakes
- first commit

