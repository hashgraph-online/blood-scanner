# Contributing

Thanks for helping. Reports of wrong findings, missed findings, new rules, tests and better wording are all welcome. You do not need to be a security expert, and a small pull request is a good one.

By taking part you agree to the [code of conduct](CODE_OF_CONDUCT.md).

## Where to start

- **A finding is wrong.** Open a [wrong finding](https://github.com/hashgraph-online/blood-scanner/issues/new?template=wrong-finding.yml) report with a link to the code.
- **The scanner missed something.** Open a [missed finding](https://github.com/hashgraph-online/blood-scanner/issues/new?template=missed-finding.yml) report. If someone could use the gap to hide harmful code, follow [SECURITY.md](SECURITY.md) instead and do not open a public issue.
- **Something breaks.** Open a [bug report](https://github.com/hashgraph-online/blood-scanner/issues/new?template=bug.yml).
- **You want to write code.** Look at the [open issues](https://github.com/hashgraph-online/blood-scanner/issues), and at the open pull requests so that two people do not do the same work. You can send a fix without asking first. For a new rule or a change to the score, open an issue first so we can agree on what it should find.

## Development setup

Blood is still early, so the scanner is built and tested with one exact version: `0.0.28`. Get it from the [Blood releases page](https://github.com/anomalyco/blood/releases/tag/v0.0.28), then check that the download matches the signed release record:

```sh
gh release verify-asset v0.0.28 <downloaded-file> --repo anomalyco/blood
```

Fork the repository, make a branch from `main`, then:

```sh
blood pkg fetch
blood check --all-errors
blood test -k "special files"   # only the tests with this text in their name
```

On macOS with the 27.x SDK, linking can fail. Set `SDKROOT` to an older SDK, `BLOOD_CC` to the `clang` of a Homebrew LLVM, or both. On Windows, see [Build it yourself](README.md#build-it-yourself).

## Where things are

| Folder | What it holds |
| --- | --- |
| `src/` | The library: reading a project, the rules, the score and the reports |
| `cli/` | The `blood-scanner` command |
| `online/` | `blood-scanner-online`, the commands that ask a Git host |
| `list/` | The commands that check and update the Awesome Blood list |
| `fixes/` | `blood-fixes`, the program that changes versions in a project |
| `programs/` | The start of `blood-scanner-online` and of the list's commands, because Blood builds a program only from a package that no other one uses |
| `repo_rules/` | Checks for the workflow files of this repository |
| `example/` | A small program that uses the library |
| `docs/` | The rule guide, how often the rules are right, and release notes |

In `src/`, `collect.blood` reads the files, `source.blood` splits code from text and comments, the checks look at the result, and `score.blood` turns the findings into a score. `value_flow.blood` follows a value from where it is read to where it is sent.

## Change what a rule finds

1. Write a small piece of code that shows the problem, and add it as a test. The test must fail before your change.
2. Add a test for the opposite case. If the first one must be reported, add similar code that must not be, or the other way around.
3. Make the change. Ask yourself how someone could write harmful code so that your change skips it, and test that too.
4. Scan a real project or two before and after, and say in the pull request what changed.

A new rule goes in `rule_table()` in `src/rules.blood` with a severity, a reason and a fix, and gets an entry in `src/examples.blood`. After a change to that table, raise `RULESET_VERSION`, add the new version to the list in `src/report_tests.blood`, and write the rule guide again:

```sh
blood build blood_scanner_cli.main --release -o ./blood-scanner
./blood-scanner lint --list-rules --format markdown > docs/rules.md
```

## Before opening a pull request

```sh
blood check --all-errors   # must be clean
blood test                 # the whole suite
```

If the change touches what users see, also run the self-scan:

```sh
blood build blood_scanner_cli.main --release -o ./blood-scanner
blood build blood_programs.online.main --release -o ./blood-scanner-online
./blood-scanner scan .
```

If one of these does not work on your machine, open the pull request anyway and say which one.

## What happens to your pull request

- Keep it to one change, and name the issue it closes, for example `Closes #123`.
- If this is your first pull request here, a maintainer has to start the checks.
- A maintainer reviews every change. They may push a small fix to your branch or shorten the description so that you do not have to do another round. For that, leave "Allow edits by maintainers" on.
- It is merged as one commit in your name. Users get it with the next release. You do not have to raise the scanner's version.

## Rules of the road

- All implementation is Blood (`*.blood`) — no new shell/python tooling in this repo.
- Keep `*.exe`, `*.dll`, `.blood/` stores and other build outputs out of git (`.gitignore` covers them).
- Only `collect.blood` reads files. Rules work on the snapshot and need no capabilities.
- The scanner never runs, builds or imports the code it scans.
- The library and the `blood-scanner` command do not use the network and start no programs. CI stops a change that adds either.
- Tests: `*_tests.blood` next to the code; fixture secrets in tests must be obviously fake (doc-example values).

# For maintainers

## New Blood versions

[`update-blood.yml`](.github/workflows/update-blood.yml) looks once a day for a newer Blood release. When there is one, the job checks its files against the signed release record and opens a pull request that moves this repository to it. The `powers` package asks the new compiler what each official package needs and writes the answers to `src/official.blood`; do not edit that table by hand.

Before you merge, read the release's changes and see whether a scan rule should follow them. Users get the new table with the next scanner release.

## New HOL Guard versions

The Action checks [agent files](README.md#agent-files) with the version in `hol-guard-release.json`. [`update-guard.yml`](.github/workflows/update-guard.yml) looks once a day for a newer stable release. When there is one, the job verifies its files and opens a pull request that names them, raises the scanner's version and adds release notes. Merging it releases the scanner.

The job never takes a prerelease. To use one, download its two `hol-guard-core` files, run `gh attestation verify <file> --repo hashgraph-online/hol-guard` on each, and put the release tag, their names and their SHA-256 digests in that file. Say in the README that it is a prerelease.

## Releasing

1. In one pull request, raise the version in `package.blood`, `blood-resource.json`, `src/model.blood`, and the `package.blood` and `src/main.blood` files of `cli/`, `online/`, `list/` and `fixes/`, and `programs/package.blood`. Write `docs/releases/vX.Y.Z.md`.
2. Merge it. [`release.yml`](.github/workflows/release.yml) builds and publishes the files, tries the Action, makes it the latest release and pins it in the README and the workflow template.

Do not change the pin in the examples or `scanner-release.json` by hand. If a job fails, fix the cause and re-run the failed jobs.
