# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- towncrier -->
## 3.2.0 (2027-01-02)

### Features

- The plan now lists movies with no TMDb match in a separate section, and confirms when every movie matched.
- When some movies have no TMDb match, the confirmation prompt lets you move only the matched movies (`y`) or all of them (`a`).


## 3.1.0 (2027-01-02)

### Features

- Planned moves are now marked in colour to show whether each movie was matched on TMDb.

### Misc

- Bump typer from 0.27.3 to 0.29.3. (#92)
- Bump filelock from 4.2.6 to 4.3.2. (#93)
- Bump ty from 0.0.95 to 1.0.0. (#94)
- Bump ruff from 0.17.3 to 0.17.6. (#95)


## 3.0.1 (2026-12-30)

### Misc

- Bump pytest from 9.1.1 to 9.2.0. (#87)
- Bump ruff from 0.16.10 to 0.17.3. (#88)
- Bump ty from 0.0.84 to 0.0.95. (#89)
- Bump typer from 0.27.2 to 0.27.3. (#90)
- Bump filelock from 4.0.9 to 4.2.6. (#91)


## 3.0.0 (2026-11-12)

### Features

- Running `movie-renamer` now shows the plan and asks `Apply these changes? [y/N]` before moving anything; `--apply` is replaced by `--dryrun` (preview only), and `--json` and `--confirm` are removed.
- The TMDb lookup now reports progress (`[3/12] Looking up on TMDb: ...`) instead of appearing to hang.


## 2.0.0 (2026-11-11)

### Features

- Titles and years now come from a TMDb lookup by default, which requires a TMDb API key; pass `--filename-only` to keep parsing release names without one. (#76)
- Add `--json` to print the plan and summary as JSON on stdout, for use in scripts.
- Add `--preset` (and `preset` in `config.json`) to choose the naming format: plex (default), jellyfin, emby or kodi.
- Recognize more movie editions: Final Cut, IMAX, Ultimate, Special Edition, Collector's Edition and 3D.

### Documentation

- Add a link to episode-renamer in the README.
- Make `config.json` the expected way to set up the tool; command-line options still work and override it.


## 1.0.1 (2026-11-07)

### Misc

- Bump ruff from 0.16.5 to 0.16.10. (#59, #63, #68, #71, #73)
- Bump towncrier from 25.8.0 to 26.9.0. (#60)
- Bump filelock from 3.32.4 to 4.0.9. (#61, #65, #67, #69, #72)
- Bump ty from 0.0.75 to 0.0.84. (#62, #64, #66, #70)


## 1.0.0 (2026-09-30)

### Features

- Add --confirm to prompt for approval before each copy or move when applying changes.
- Handle subtitle files inside `Subs/` folders and recognize forced/SDH language tokens (e.g. `Forced.eng.srt`, `SDH.eng.HI.srt`).
- Improve skipped-file logging: list all files under each movie folder recursively (including nested subdirectories) without per-file skip metadata so it’s easier to spot missed files.
- Initial MVP: scan release-style movie folders and organise them into a Plex/Jellyfin-friendly `Title (Year)` layout, with dry-run and --apply.
- Load `config.json` automatically when present in the working directory (with a notice on stdout), remove `--config`, and replace positional source/target paths with `--source-dir` and `--target-dir`.
- Maps "DC" edition alias to "Director's Cut".
- Print the target directory once in the planned-operations list, and show each move as a path relative to it.
- Record rename batches under the target directory and support listing and undoing them via --list-batches/--history and --undo (last) / --undo <id> (specific).
- Removes copy functionality, as copying was significantly slower than moving.
- Store rename history (`batches.json`) in the current project directory (`./batches.json`) instead of under each `target_dir`.

### Bug Fixes

- Keep regular language subtitles when a forced track is also present. Forced/SDH files are renamed with `.forced`/`.sdh` suffixes instead of replacing `Movie (Year).en.srt`.
- Map common ISO 639-2/B subtitle language tokens (e.g. `por`, `ger`, `dut`, `gre`) to ISO 639-1 codes instead of truncating them to two letters.
- Pick up standalone video files sitting directly in the source directory, not only movies nested in subfolders.
- Use default subtitle language when the `.srt` basename matches the primary video (e.g. release-name.srt), instead of mis-parsing release tokens like `YIFY` as a language code.

### Misc

- Bump actions/checkout from 4 to 7. (#3)
- Bump actions/setup-python from 5 to 7. (#4)
- Bump softprops/action-gh-release from 2 to 3. (#5)
- Bump typer from 0.12.0 to 0.27.1. (#6)
- Bump towncrier from 24.8.0 to 25.8.0. (#7)
- Bump pytest-cov from 0.0.0 to 7.1.0. (#8)
- Bump ruff from 0.0.0 to 0.16.2. (#9)
- Bump codecov/codecov-action from 4 to 7. (#17)
- Bump filelock from 3.13.0 to 3.29.7. (#19)
- Adds webm support. (#20)
- Bump filelock from 3.29.7 to 3.31.0. (#31)
- Bump filelock from 3.31.2 to 3.32.2. (#33)
- Bump ty from 0.0.70 to 0.0.72. (#35)
- Bump filelock from 3.32.2 to 3.32.3. (#36)
- Bump ruff from 0.16.2 to 0.16.3. (#37)
- Bump ty from 0.0.72 to 0.0.74. (#38)
- Bump ruff from 0.16.3 to 0.16.4. (#39)
- Split `cli.py` into `cli_config`, `cli_history`, and `cli_plan` modules. (#48)
- Bump ruff from 0.16.4 to 0.16.5. (#53)
- Bump typer from 0.27.1 to 0.27.2. (#54)
- Bump ty from 0.0.74 to 0.0.75. (#55)
- Bump filelock from 3.32.3 to 3.32.4. (#56)
- Add Towncrier-based changelog fragment workflow for releases.
