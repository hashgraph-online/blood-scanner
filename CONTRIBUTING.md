# Contributing

## Development setup

Install the pinned Blood toolchain (see `toolchain:` in `package.blood`):

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh &&
  sh install.sh --version 0.0.20
export PATH="$HOME/.blood/bin:$PATH"
```

## Before opening a pull request

```sh
blood check --all-errors   # must be clean
blood test                 # the whole suite
```

If the PR touches public-facing output, run the self-scan:

```sh
blood build blood_scanner.main -o ./blood-scanner.exe
./blood-scanner.exe scan . --baseline .blood-scanner-baseline
```

## Rules of the road

- All implementation is Blood (`*.blood` + `package.blood`) — no new shell/python tooling in this repo.
- Keep `*.exe`, `*.dll`, `.blood/` stores and other build outputs out of git (`.gitignore` covers them).
- Checks are pure over the `Snapshot`: no `needs` on check functions, no reading the filesystem during scoring — scan inputs only in `snapshot.blood`/`scan.blood`.
- New findings get a `RULE_ID` in `SCREAMING_SNAKE` plus a category that matches an existing category name.
- Tests: `*_tests.blood` next to the code; fixture secrets in tests must be obviously fake (doc-example values).
