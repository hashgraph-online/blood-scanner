# Contributing

## Development setup

Blood is still early, so the scanner is built and tested with one exact version: `0.0.22`. Get it from the [Blood releases page](https://github.com/anomalyco/blood/releases/tag/v0.0.22), then check that the download matches the signed release record:

```sh
gh release verify-asset v0.0.22 <downloaded-file> --repo anomalyco/blood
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

## Rules of the road

- All implementation is Blood (`*.blood`) — no new shell/python tooling in this repo.
- Keep `*.exe`, `*.dll`, `.blood/` stores and other build outputs out of git (`.gitignore` covers them).
- Only `collect.blood` reads files. Rules work on the snapshot and need no capabilities.
- A new rule goes in `rule_table()` in `rules.blood` with a severity, a reason and a fix, plus a test that finds the problem and one that does not. Then raise `RULESET_VERSION`; a test fails until you do.
- `src/v1/` is the old report format. It is frozen, so do not change it.
- Tests: `*_tests.blood` next to the code; fixture secrets in tests must be obviously fake (doc-example values).

## Releasing

1. In one pull request, raise the version in the three `package.blood` files, `src/model.blood`, `cli/src/main.blood` and `online/src/main.blood`, and write `docs/releases/vX.Y.Z.md`.
2. Merge it. [`release.yml`](.github/workflows/release.yml) builds and publishes the files, tries the Action, makes it the latest release and pins it in the README and the workflow template.

Do not change the pin in the examples or `scanner-release.json` by hand. If a job fails, fix the cause and re-run the failed jobs.
