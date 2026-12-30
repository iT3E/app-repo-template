# Changelog

Notable changes to this repository, newest first. Each PR adds a Changie
fragment under `.changes/unreleased/`; merging to `main` releases them.

## v0.24.0 - 2026-12-30

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.19.0 to v1.20.0 (https://github.com/iT3E/github-workflows/releases/tag/v1.20.0).

## v0.23.2 - 2026-12-21

### Fixed

* Dependency updates: feat(github-release): update it3e/github-workflows to v1.19.0 (#64)

## v0.23.1 - 2026-12-21

### Fixed

* Dependency updates: fix(github-release): update astral-sh/ruff-pre-commit to v0.17.8 (#63)

## v0.23.0 - 2026-12-21

### Added

* A new repository starts with a tier file for the merge check and a CODEOWNERS file for the same owner-only paths (design 0011 of tnwks-coe). Both are created once and then owned by the repository, so copier update never overwrites the paths a repository adds.

## v0.22.0 - 2026-12-21

### Added

* A tier file for the merge check and a CODEOWNERS file with the same owner-only paths, so that the reviewer App can review the agent pull requests here and a review ruleset can require the review of the owner on those paths (design 0011 of tnwks-coe).

## v0.21.0 - 2026-12-20

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.17.4 to v1.18.3 (https://github.com/iT3E/github-workflows/releases/tag/v1.18.3).

## v0.20.3 - 2026-12-19

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.17.0 to v1.17.4 (https://github.com/iT3E/github-workflows/releases/tag/v1.17.4).

## v0.20.2 - 2026-12-19

### Fixed

* Release: the caller passes RELEASE_APP_PRIVATE_KEY by name again, so the release job in the environment release gets its key.

### Security

* The generated release.yaml takes RELEASE_APP_PRIVATE_KEY from the environment release, which deploys from main only, instead of a repository secret; github_workflows defaults to v1.17.0.

## v0.20.1 - 2026-12-18

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.16.0 to v1.16.1 (https://github.com/iT3E/github-workflows/releases/tag/v1.16.1).

## v0.20.0 - 2026-12-18

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.15.0 to v1.16.0 (https://github.com/iT3E/github-workflows/releases/tag/v1.16.0).

## v0.19.0 - 2026-12-17

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.14.0 to v1.15.0 (https://github.com/iT3E/github-workflows/releases/tag/v1.15.0).

## v0.18.0 - 2026-12-16

### Changed

* The copier question privacy_environment defaults to true, so a new public repo reads PRIVACY_TERMS from the environment privacy; a private repo answers false and keeps the repository secret. The render cases pin the answer, go and none true and go-lib and node false, so CI renders both paths.

## v0.17.1 - 2026-12-16

### Fixed

* The header comment of bin/privacy-check gives its whole-word example with synthetic words (the term foo does not match foobar), so the comment itself holds no real term.

## v0.17.0 - 2026-12-16

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.13.3 to v1.14.0 (https://github.com/iT3E/github-workflows/releases/tag/v1.14.0).

## v0.16.4 - 2026-12-14

### Fixed

* Dependency updates: fix(github-release): update astral-sh/ruff-pre-commit to v0.17.7 (#50); feat(github-release): update golangci/golangci-lint to v2.16.0 (#51)

## v0.16.3 - 2026-12-11

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.13.2 to v1.13.3 (https://github.com/iT3E/github-workflows/releases/tag/v1.13.3).

## v0.16.2 - 2026-12-11

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.13.1 to v1.13.2 (https://github.com/iT3E/github-workflows/releases/tag/v1.13.2).

## v0.16.1 - 2026-12-08

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.13.0 to v1.13.1 (https://github.com/iT3E/github-workflows/releases/tag/v1.13.1).

## v0.16.0 - 2026-12-07

### Added

* The question privacy_environment (default false; public repositories only): PRIVACY_TERMS comes from the environment privacy, which only main and v* tags deploy to. privacy.yaml checks a push with it and a PR on pull_request with no secret (allow-missing-terms); the new privacy-pr.yaml runs from main on workflow_run of that run, checks the PR head as data only with the list and posts the status privacy / pr, which a ruleset should require. The first copier update PR adds privacy-pr.yaml and so cannot show privacy / pr yet. The image job takes the environment on runs of main and tags; privacy-text.yaml keeps issue_comment and issues only, so reviews are not checked. The template and its own callers move to github-workflows v1.13.0, which has privacy-pr.yaml

## v0.15.0 - 2026-12-07

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.12.0 to v1.13.0 (https://github.com/iT3E/github-workflows/releases/tag/v1.13.0).

## v0.14.0 - 2026-12-07

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.11.5 to v1.12.0 (https://github.com/iT3E/github-workflows/releases/tag/v1.12.0).

## v0.13.2 - 2026-12-07

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.11.3 to v1.11.5 (https://github.com/iT3E/github-workflows/releases/tag/v1.11.5).

## v0.13.1 - 2026-12-05

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.11.2 to v1.11.3 (https://github.com/iT3E/github-workflows/releases/tag/v1.11.3).

## v0.13.0 - 2026-12-03

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.10.2 to v1.11.2 (https://github.com/iT3E/github-workflows/releases/tag/v1.11.2).

## v0.12.0 - 2026-12-01

### Changed

* release.yaml passes app-client-id (the variable RELEASE_APP_CLIENT_ID) and the secret RELEASE_APP_PRIVATE_KEY to the reusable release workflow: a repository whose main has a ruleset pushes its release with the release GitHub App, a bypass actor of it. With the variable empty, GITHUB_TOKEN pushes, as before. The template repository releases the same way

## v0.11.4 - 2026-11-30

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.10.1 to v1.10.2 (https://github.com/iT3E/github-workflows/releases/tag/v1.10.2).

## v0.11.3 - 2026-11-30

### Security

* template/bin/privacy-check fails on AI attribution in commit messages, a commit range, the PR title and body, and `--text` (so comments, through privacy-text): a Claude or Anthropic co-author trailer (also in the form a GitHub squash merge writes), a "generated with" line for the tool, its claude-code link, or the noreply address of the vendor. Files are not checked for it, and a human co-author passes. The check of tnwks-ops, ported; the same script as iT3E/github-workflows.

## v0.11.2 - 2026-11-24

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.10.0 to v1.10.1 (https://github.com/iT3E/github-workflows/releases/tag/v1.10.1).

## v0.11.1 - 2026-11-23

### Fixed

* Dependency updates: fix(github-release): update astral-sh/ruff-pre-commit to v0.17.6 (#30)

## v0.11.0 - 2026-11-22

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.9.8 to v1.10.0 (https://github.com/iT3E/github-workflows/releases/tag/v1.10.0).

## v0.10.7 - 2026-11-20

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.9.7 to v1.9.8 (https://github.com/iT3E/github-workflows/releases/tag/v1.9.8).

## v0.10.6 - 2026-11-19

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.9.6 to v1.9.7 (https://github.com/iT3E/github-workflows/releases/tag/v1.9.7).

## v0.10.5 - 2026-11-18

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.9.5 to v1.9.6 (https://github.com/iT3E/github-workflows/releases/tag/v1.9.6).

## v0.10.4 - 2026-11-16

### Fixed

* Dependency updates: fix(github-release): update astral-sh/ruff-pre-commit to v0.17.5 (#23); fix(github-release): update betterleaks/betterleaks to v1.10.1 (#24)

## v0.10.3 - 2026-11-15

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.9.3 to v1.9.5 (https://github.com/iT3E/github-workflows/releases/tag/v1.9.5).

## v0.10.2 - 2026-11-14

### Security

* template/bin/privacy-check reads the denylist in two forms: the plain list, and one opaque line that `bin/privacy-check --encode` makes from it. A value that reads as neither stops the check with exit 2. Hits print as "hit: <where>" with every term in it replaced by "[term]", case is ignored outside ASCII too whatever the locale, paths print as they are rather than as escapes, no term number and no count, and a failed search stops the check instead of passing it. The same script as iT3E/github-workflows.

## v0.10.1 - 2026-11-14

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.9.2 to v1.9.3 (https://github.com/iT3E/github-workflows/releases/tag/v1.9.3).

## v0.10.0 - 2026-11-13

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.8.1 to v1.9.2 (https://github.com/iT3E/github-workflows/releases/tag/v1.9.2).

## v0.9.2 - 2026-11-09

### Fixed

* Dependency updates: feat(github-release): update betterleaks/betterleaks to v1.10.0 (#18)

## v0.9.1 - 2026-11-09

### Fixed

* Dependency updates: fix(github-release): update astral-sh/ruff-pre-commit to v0.17.4 (#16)

## v0.9.0 - 2026-11-08

### Added

* language: none renders a docs-only repo with no build.yaml, no image and no language Renovate preset; privacy, secret scan, changelog, release, labels and actionlint are the same as in every other repo. Repos on go, python or node render exactly as before

## v0.8.0 - 2026-11-08

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.4.2 to v1.8.1 (https://github.com/iT3E/github-workflows/releases/tag/v1.8.1).

## v0.7.1 - 2026-11-06

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.4.1 to v1.4.2 (https://github.com/iT3E/github-workflows/releases/tag/v1.4.2).

## v0.7.0 - 2026-11-05

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.3.0 to v1.4.1 (https://github.com/iT3E/github-workflows/releases/tag/v1.4.1).

## v0.6.0 - 2026-11-03

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.2.1 to v1.3.0 (https://github.com/iT3E/github-workflows/releases/tag/v1.3.0).

## v0.5.1 - 2026-11-03

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.2.0 to v1.2.1 (https://github.com/iT3E/github-workflows/releases/tag/v1.2.1).

## v0.5.0 - 2026-11-03

### Added

* language: node, for npm app repos such as an Angular frontend. CI calls github-workflows node.yaml (npm ci, then the package's lint, prettier --check, test and build scripts), with the Node version from .nvmrc unless node_version pins one, and node_lint / node_format_check to turn the first two off. A prettier hook using the repo's own prettier, node labels, editorconfig, .gitignore, Taskfile (test, format, lint) and the renovate/node.json5 preset.

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.1.0 to v1.2.0 (https://github.com/iT3E/github-workflows/releases/tag/v1.2.0).

## v0.4.0 - 2026-11-03

### Changed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.0.2 to v1.1.0 (https://github.com/iT3E/github-workflows/releases/tag/v1.1.0).
* Releases and template updates no longer need a hand step. The rendered release.yaml (repos with an image) runs on every push to main with auto-fragment "Dependency updates": a Renovate merge that changed what goes into the image releases a patch by itself, while template and CI-only updates release nothing. Template update PRs automerge once green (iT3E/github-workflows v1.1.0 presets). This repo releases a patch when a Renovate merge changes template/ or copier.yml.

## v0.3.1 - 2026-11-03

### Fixed

* Rendered workflow callers and Renovate presets: iT3E/github-workflows v1.0.0 to v1.0.2 (https://github.com/iT3E/github-workflows/releases/tag/v1.0.2).

## v0.3.0 - 2026-11-03

### Changed

* The reusable workflows and Renovate presets moved to iT3E/github-workflows (v1.0.0, same names, inputs and jobs), and this repo is now iT3E/app-repo-template with only the Copier template. Rendered callers pin iT3E/github-workflows and the rendered renovate.json5 extends its presets, both at the release in copier.yml's github_workflows. A github-workflows release now reaches app repos as a template release (Renovate bumps the pin here, and merging it releases the template).

## v0.2.1 - 2026-11-03

### Fixed

* renovate/default.json5: the renovate-config manager no longer opens its own PR for the #vX.Y.Z on the app-template presets; the copier update PR moves them.

## v0.2.0 - 2026-11-03

### Added

* image.yaml: postgres and postgres-version inputs start a throwaway Postgres service for test-command ($TEST_POSTGRES_URL). Copier question image_test_postgres turns it on, and task test starts a matching container on 127.0.0.1:55432.

## v0.1.1 - 2026-11-03

### Fixed

* Taskfile.yml: a blank line again between the template:update task and the next one.

## v0.1.0 - 2026-11-03

### Added

* First release: reusable workflows (Go, Python, image, privacy, secret scan, actionlint, changelog, labels, release), the Copier template for app repos, and Renovate presets.
