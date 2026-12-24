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
blood build blood_scanner_cli.main -o ./blood-scanner
./blood-scanner scan . --baseline .blood-scanner-baseline
```

## Rules of the road

- All implementation is Blood (`*.blood`) — no new shell/python tooling in this repo.
- Keep `*.exe`, `*.dll`, `.blood/` stores and other build outputs out of git (`.gitignore` covers them).
- Checks are pure over the `Snapshot`: no `needs` on check functions, no reading the filesystem during scoring — scan inputs only in `snapshot.blood`/`scan.blood`.
- New findings get a `RULE_ID` in `SCREAMING_SNAKE` plus a category that matches an existing category name.
- Tests: `*_tests.blood` next to the code; fixture secrets in tests must be obviously fake (doc-example values).
