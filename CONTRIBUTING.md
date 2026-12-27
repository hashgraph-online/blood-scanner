# Contributing

## Development setup

Blood is still early, so the scanner is built and tested with one exact version: `0.0.23`. Get it from the [Blood releases page](https://github.com/anomalyco/blood/releases/tag/v0.0.23), then check that the download matches the signed release record:

```sh
gh release verify-asset v0.0.23 <downloaded-file> --repo anomalyco/blood
```

## Before opening a pull request

```sh
blood check --all-errors   # must be clean
blood test                 # the whole suite
```

If the PR touches public-facing output, run the self-scan:

```sh
blood build blood_scanner_cli.main --release -o ./blood-scanner
blood build blood_scanner_online.main --release -o ./blood-scanner-online
./blood-scanner scan .
```

## New Blood versions

[`update-blood.yml`](.github/workflows/update-blood.yml) looks once a day for a newer Blood release. When there is one, the job checks its files against the signed release record and opens a pull request that moves this repository to it. The `powers` package asks the new compiler what each official package needs and writes the answers to `src/official.blood`; do not edit that table by hand.

Before you merge, read the release's changes and see whether a scan rule should follow them. Users get the new table with the next scanner release.

## New HOL Guard versions

The Action checks [agent files](README.md#agent-files) with the version in `hol-guard-release.json`. [`update-guard.yml`](.github/workflows/update-guard.yml) looks once a day for a newer stable release. When there is one, the job verifies its files and opens a pull request that names them, raises the scanner's version and adds release notes. Merging it releases the scanner.

The job never takes a prerelease. To use one, download its two `hol-guard-core` files, run `gh attestation verify <file> --repo hashgraph-online/hol-guard` on each, and put the release tag, their names and their SHA-256 digests in that file. Say in the README that it is a prerelease.

## Rules of the road

- All implementation is Blood (`*.blood`) — no new shell/python tooling in this repo.
- Keep `*.exe`, `*.dll`, `.blood/` stores and other build outputs out of git (`.gitignore` covers them).
- Only `collect.blood` reads files. Rules work on the snapshot and need no capabilities.
- A new rule goes in `rule_table()` in `rules.blood` with a severity, a reason and a fix, plus a test that finds the problem and one that does not. Then raise `RULESET_VERSION`; a test fails until you do.
- Tests: `*_tests.blood` next to the code; fixture secrets in tests must be obviously fake (doc-example values).

## Releasing

1. In one pull request, raise the version in `package.blood`, `blood-resource.json`, `src/model.blood`, and the `package.blood` and `src/main.blood` files of `cli/`, `online/` and `list/`. Write `docs/releases/vX.Y.Z.md`.
2. Merge it. [`release.yml`](.github/workflows/release.yml) builds and publishes the files, tries the Action, makes it the latest release and pins it in the README and the workflow template.

Do not change the pin in the examples or `scanner-release.json` by hand. If a job fails, fix the cause and re-run the failed jobs.
