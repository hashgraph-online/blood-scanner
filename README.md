<h1 align="center">HOL Blood Scanner</h1>

<p align="center">Checks a Blood project for the things a reviewer would want to know before using it.</p>

<p align="center">
  <a href="https://hol.org/blood-lang">
    <img src="https://raw.githubusercontent.com/hashgraph-online/blood-scanner/main/assets/blood-scanner-hol.png" alt="Blood Scanner by HOL" width="960">
  </a>
</p>

<p align="center">
  <a href="https://github.com/hashgraph-online/blood-scanner/releases"><img src="https://img.shields.io/github/v/release/hashgraph-online/blood-scanner?filter=v*&label=Release&color=dc1f3a" alt="Latest release"></a>
  <a href="https://github.com/marketplace/actions/hol-blood-scanner"><img src="https://img.shields.io/badge/GitHub_Marketplace-HOL_Blood_Scanner-dc1f3a?logo=github" alt="HOL Blood Scanner on GitHub Marketplace"></a>
  <a href="https://github.com/hashgraph-online/blood-scanner/actions/workflows/ci.yml"><img src="https://github.com/hashgraph-online/blood-scanner/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI status"></a>
  <a href="https://github.com/anomalyco/blood/releases/tag/v0.0.28"><img src="https://img.shields.io/badge/Blood-0.0.28-dc1f3a" alt="Blood 0.0.28"></a>
  <a href="https://hol.org/blood-lang"><img src="https://img.shields.io/badge/Browse-Registry-green" alt="Browse the HOL Blood registry"></a>
  <a href="https://github.com/hashgraph-online/blood-scanner/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache 2.0"></a>
</p>

<p align="center">
  <a href="#github-action"><strong>Add the Action</strong></a>
  &nbsp;·&nbsp;
  <a href="#install">Install</a>
  &nbsp;·&nbsp;
  <a href="#what-it-checks">What it checks</a>
  &nbsp;·&nbsp;
  <a href="#the-result">The result</a>
  &nbsp;·&nbsp;
  <a href="#scanned-projects">Scanned projects</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/hashgraph-online/blood-scanner/blob/main/docs/rules.md">All rules</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/hashgraph-online/blood-scanner/issues">Report an issue</a>
</p>

It finds committed secrets, dependencies that can change, native code, risky workflows, missing tests and more in projects written in [Blood](https://github.com/anomalyco/blood), and gives a gate, a score out of 100 and every finding. The scanner is written in Blood too.

The scanner only reads files. It never builds or runs the project it checks, never downloads anything, and writes nothing into the project's folder unless you ask for `lint --fix`.

[HOL's Blood registry](https://hol.org/blood-lang) shows its results on each project's trust page, and [Awesome Blood](https://github.com/hashgraph-online/awesome-blood) runs it on every submission.

> [!IMPORTANT]
> A clear result means these checks found nothing. It is not a security audit. Blood itself is pre-alpha, and its cryptography and TLS packages have not been audited.

## GitHub Action

The Action is on the [GitHub Marketplace](https://github.com/marketplace/actions/hol-blood-scanner). Save this as `.github/workflows/blood-scan.yml`:

```yaml
name: Blood scan

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  scan:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
        with:
          persist-credentials: false
      - uses: hashgraph-online/blood-scanner@46b0fc7077a2ec99d04011615de7c6bc2465c62d # action-v0.21.1
        with:
          plugin_dir: .
          min_score: 0
          fail_on_severity: high
```

It fails on a high or critical finding. Raise `min_score` once you know your project's score.

For the other choices, follow [Add the scan to your project](docs/add-to-your-project.md).

The Action downloads one released scanner file, checks it against the digest in [`scanner-release.json`](scanner-release.json) at the commit you pinned, and scans once. The same pinned commit always runs the same file. It works on Linux (x86-64 and arm64) and macOS (arm64) runners, and stops if the digest is wrong or there is no file for the runner. If your project has [agent files](#agent-files) or literal shell commands, it also downloads HOL Guard.

### Reports only by default

Without a limit the step reports and passes, whatever it finds. It fails when the scan cannot run, and when a limit you set is not met. `min_score`, `fail_on_severity`, `strict` and any `profile` other than `default` are limits. With a limit set, a partial scan or a `blocked` gate also fails the step.

### Inputs

| Input | Default | |
| --- | --- | --- |
| `plugin_dir` | `.` | Folder to scan |
| `min_score` | | Fail below this score |
| `fail_on_severity` | | Fail on a finding of this severity or higher |
| `strict` | `false` | Fail on any finding |
| `profile` | | [Rules that must pass](#profiles) |
| `config` | | [File with your limits](#configuration-file). Inputs win over it |
| `baseline` | | [Accepted findings](#accepting-a-finding) |
| `compare_with_base` | `false` | On a pull request, list the powers and native code that are new since the base commit |
| `pr_comment` | `false` | Keep one short comment with the result on the pull request. The job needs `pull-requests: write`. Pull requests from forks get no comment |
| `write_step_summary` | `true` | Add the report to the job summary |
| `listing_link` | `true` | In a public repository, link to the project's page on hol.org in that summary. Makes no request |
| `agent_check` | `auto` | `auto` or `off`. Check [agent files](#agent-files) with HOL Guard |
| `require_guard` | `false` | Require full Guard folder coverage on every scan and an agent report when agent files are present. Use with `agent_check: auto` |
| `format`, `output` | `text` | Report in the log, and a file to write it to |
| `upload_sarif`, `sarif_file` | `false`, `scan.sarif` | Send findings to GitHub code scanning. The job needs `security-events: write` |
| `report_to_hol` | `false` | Send the result to hol.org, see below |
| `known_problems` | `false` | Compare `package.lock` with HOL's list of known problems. Downloads the list from hol.org, sends nothing about the project |
| `submit`, `submit_token` | `false` | [Submit the project](#submit-your-project) to Awesome Blood when you start the workflow by hand |

### Outputs

| Output | |
| --- | --- |
| `result` | `passed`, `failed`, `partial` or `error`. It says what the scan concluded, also when the step passes because no limit is set |
| `gate`, `score`, `grade` | See [the result](#the-result). Score and grade are empty when a scan has none, so read `result` and `gate` first |
| `findings`, `highest_severity` | Number of findings, and the worst severity among them |
| `agent_files` | Number of [agent files](#agent-files) found |
| `guard_folder` | Folder and command coverage. One of `complete`, `partial`, `unavailable`, `disabled` or `not-needed` |
| `guard_agents` | `reported` when both agent passes produced a report, otherwise `unavailable`, `disabled` or `not-needed` |
| `guard_report` | Path to the folder and command report on the runner, when available |
| `report_path` | The file named in `output` |
| `submit_url` | The pull request that `submit` opened, or the one already open |

### Behavior and agent files

The report names private file reads and full environment snapshots that may reach another program or a network call. It gives both locations and marks test code. It also checks native startup calls, linker settings, compiler pins and package layout. See [published compiler notices](blood-advisories.json) for the affected versions and fixes. Use `--diff-base DIR` to put new behavior first.

The scanner lists editor tasks, hooks, skills, plugins, instructions and tool server settings. The Action checks those files and literal shell commands with [HOL Guard](https://github.com/hashgraph-online/hol-guard). It verifies the runtime against [the pinned hashes](hol-guard-release.json) on Linux x86-64, Linux arm64 and macOS arm64. The additional skill and plugin scan is available on Linux x86-64 and macOS arm64.

The Action downloads a runtime wheel for the runner. For the extra skill and plugin check it uses Guard Core. It downloads one published file, about 120 MB on Linux and 100 MB on macOS, and checks it against the pinned digest. The HOL Guard version there is 3.64.0a80, an alpha preview. A project without agent files or literal shell commands skips both downloads by default.

Guard receives command text as data. It runs locally with an empty environment and a separate working directory. The report gives its version and coverage. At most 200 literal commands are checked per project. Computed commands can be missed. Guard findings never change the score, gate or job outcome. Set `agent_check: off` to skip Guard.

Set `require_guard: 'true'` to run the folder and command check even if the scanner found no scripts or agent files. This covers projects whose only commands are in `package.json`. The Action fails if a required download, verification or report fails, if Guard reports partial folder coverage, or if you also set `agent_check: off`. A computed command can make coverage partial. The `result` output still describes the Blood scan alone. A completed agent report can contain findings. On a runner without Guard Core, a project with agent files will fail this requirement.

On your own computer, the scanner downloads and starts nothing. When a project has agent files, its report links the HOL Guard desktop app and names the commands for a separate check in a terminal.

### Send your result to HOL

For a listed package, include version tags in your workflow's push filters. A report from a tag such as `v1.2.3` asks HOL to check the release. HOL resolves the tag, scans the package and tests the install independently. The publisher's report cannot set the package result.

Set `report_to_hol: true` and give the job `id-token: write`. After a push, the Action scans again as JSON and sends that report to hol.org: file paths, line numbers and findings, never file contents. It uses a short-lived GitHub token that names your repository and the digest of that one report, so there is no secret to store. Pull requests and private repositories are never sent, and a failed send does not fail your job.

HOL shows it as "Reported by the project". It does not change HOL's own result.

### Submit your project

The Action can open the pull request that adds your project to [Awesome Blood](https://github.com/hashgraph-online/awesome-blood). It takes the entry from [`blood-resource.json`](blood-resource.json) in your scanned folder. Nothing is sent unless you start the workflow by hand and turn `submit` on:

```yaml
on:
  workflow_dispatch:
    inputs:
      submit:
        description: Submit this project to Awesome Blood
        type: boolean
        default: false
```

Then add two inputs to the scan step:

```yaml
submit: ${{ inputs.submit }}
submit_token: ${{ secrets.AWESOME_BLOOD_TOKEN }}
```

The token is your own, saved as a repository secret. A classic token with only the `public_repo` scope is enough. The job's own token cannot open a pull request in another repository. The pull request comes from your fork, in your name, and a second run finds it again instead of opening another. Delete the token when you are done.

The same step without the Action: `blood-scanner-online submit . --open-pr`, see [Checks that go online](#checks-that-go-online).

### Show the result in your README

```markdown
[![Blood scan](https://github.com/OWNER/REPO/actions/workflows/blood-scan.yml/badge.svg)](https://github.com/OWNER/REPO/actions/workflows/blood-scan.yml)
```

## Scanned projects

[Browse the Blood projects on HOL](https://hol.org/blood-lang?utm_source=github&utm_medium=readme&utm_campaign=blood&utm_content=scanner_projects). Each one has a page with its latest nightly result, its findings and a badge. To add yours, [open a pull request on Awesome Blood](https://github.com/hashgraph-online/awesome-blood/blob/main/CONTRIBUTING.md). A listing is free, and so is claiming its page as the owner.

For example, these badges link to [Blood Scanner’s listing](https://hol.org/registry/blood-lang/awesome-blood-scanner). The project score covers the repository. The version badge shows the scan result for the latest checked release of the main package.

| Project score | Latest checked release |
| --- | --- |
| [![Blood Scanner project score](https://img.shields.io/endpoint?url=https%3A%2F%2Fhol.org%2Fapi%2Fregistry%2Fbadges%2Fblood%2Fawesome-blood-scanner)](https://hol.org/registry/blood-lang/awesome-blood-scanner) | [![Blood Scanner version and scan result](https://img.shields.io/endpoint?url=https%3A%2F%2Fhol.org%2Fapi%2Fregistry%2Fbadges%2Fblood%2Fawesome-blood-scanner%3Fversion%3Dlatest)](https://hol.org/registry/blood-lang/awesome-blood-scanner) |

## What it checks

Every rule is in [docs/rules.md](docs/rules.md), with its severity, its weight, how to fix a finding, and a dangerous and a safe example.

| Area | Checks |
| :--- | :--- |
| **Security behaviour** | Committed credentials, invisible characters, unsafe workflows, shell commands, starting programs, unaudited cryptography |
| **Package conformance** | A readable manifest, a pinned compiler, a version, tests, a valid `blood-resource.json` |
| **Dependencies** | Pinned sources, a lock file that matches, look-alike names, a committed `.blood` folder |
| **Powers and native code** | Unsafe code, native libraries, dependencies with more powers than they use, compiled files |
| **Transparency** | README, licence, security policy |

`blood-scanner lint DIR` prints one line per finding. `lint --explain RULE` shows one rule and `lint --list-rules` shows all of them. `lint --fix` makes only changes that cannot break anything; today that is adding `.blood/` to `.gitignore`.

`blood-scanner verify DIR` runs only the package and dependency checks, and exits 1 when one fails.

Blood code is split into code, comments and text before the rules run, so naming `std.Unsafe` in a comment is not a finding. Findings in test code are shown at low severity and cost no points. The checks that follow private files, environment values and downloads to where they go are different: they also ask for a review of test code, because `blood test` runs it. A file only counts as test code when it holds tests and no shipped file uses it; its name alone is not enough.

Documentation can explain a finding. It never lowers its severity.

If a check is wrong about your code, [report the wrong finding](https://github.com/hashgraph-online/blood-scanner/issues/new?template=wrong-finding.yml).

[How often the rules are right](docs/calibration.md) lists the projects they were measured on, the one wrong high finding, and what the scanner is known to miss.

## Install

### Add it to a Blood project

```sh
blood pkg add github:hashgraph-online/blood-scanner@v0.21.1 --name blood_scanner --caps Fs
```

`--caps Fs` lets the library read files, which is all it asks for. See [Use it as a library](#use-it-as-a-library).

### Get the command

Files for Linux (x86-64 and arm64) and macOS (arm64) are on the [releases page](https://github.com/hashgraph-online/blood-scanner/releases). This gets the one for macOS and checks that this repository's release workflow built it:

```sh
gh release download v0.21.1 --repo hashgraph-online/blood-scanner --pattern blood-scanner-macos-arm64
gh attestation verify blood-scanner-macos-arm64 --repo hashgraph-online/blood-scanner
install -m 755 blood-scanner-macos-arm64 ./blood-scanner
```

### Build it yourself

The scanner is built and tested with one exact Blood version: `0.0.28`. Get it from the [Blood releases page](https://github.com/anomalyco/blood/releases/tag/v0.0.28), then:

```sh
git clone --branch v0.21.1 https://github.com/hashgraph-online/blood-scanner
cd blood-scanner
blood pkg fetch
blood build blood_scanner_cli.main --release -o ./blood-scanner
```

There is no ready-made file for Windows, and CI does not test the scanner there. It has been built and used on Windows 11 x64 with Blood `0.0.28` and [LLVM](https://github.com/llvm/llvm-project/releases) 23.1.7. In PowerShell, in the cloned folder:

```powershell
$env:BLOOD_CC = "C:\Program Files\LLVM\bin\clang.exe"
blood pkg fetch
blood build blood_scanner_cli.main --release -o blood-scanner.exe
```

If Blood says `git executable not found`, add Git to `PATH` or set `BLOOD_GIT` to the full path of `git.exe`.

## Use

```sh
./blood-scanner scan <folder>
```

This is version 0.5.0's result for its own code:

```console
$ ./blood-scanner scan .
Blood scan: 95/100 (A)
Gate: Clear. Confidence: high. Checked 94 of 95 files.

  Security behaviour: 44 of 51 points, weight 30
  Package conformance: 23 of 23 points, weight 20
  Source and dependency provenance: 25 of 25 points, weight 15
  Authority and native boundary: 24 of 24 points, weight 15
  Maintenance reliability: 1 of 1 points, weight 10
  Transparency: 10 of 10 points, weight 10

Powers:
  package blood_scanner_cli: Fs, Env, Stdio, Clock
  package scan_example: Fs, Stdio, Clock
  package blood_scanner_online: Process, Fs, Env, Stdio
  package blood_scanner: Fs
  ...

Findings: 22
  [medium] UNAUDITED_CRYPTO_USE cli/src/action.blood:136
      Uses `std.crypto`.
  [medium] UNAUDITED_CRYPTO_USE cli/src/settings.blood:42
      Uses `std.crypto`.
  [medium] PROCESS_EXEC online/src/programs.blood:25
      Uses a `std.sys.Process` call.
  ...
```

It loses points for `std.crypto`, which it uses to fingerprint files, and for the separate `blood-scanner-online` command, which starts `git` and `gh`.

### Flags

| Flag | Default | What it does |
| --- | --- | --- |
| `--format` | `text` | `text`, `json`, `markdown`, `sarif` or `cyclonedx` |
| `--output`, `-o` | | Also write that report to a file |
| `--report FMT=FILE` | | Write one more report. Can be given several times, all from the same scan |
| `--min-score` | `0` | Fail below this score |
| `--fail-on-severity` | `none` | Fail on a finding of this severity or higher: `critical`, `high`, `medium`, `low` or `info` |
| `--strict` | off | Fail on any finding |
| `--baseline FILE` | | Accepted findings, see below |
| `--diff-base DIR` | | Folder with an earlier version. Powers that are new since then come first in the report |
| `--profile` | `default` | Rules that must pass, see below |
| `--config FILE` | | Read limits from a file, see below |
| `--trust-project-config` | off | Use the `.blood-scanner.toml` of the project you scan |
| `--repository`, `--commit`, `--package-path` | | What you scanned, recorded in the report |
| `--tool-commit` | | Commit the scanner was built from, recorded in the report |

### Profiles

| Profile | Requires |
| --- | --- |
| `default` | Nothing. The score and gate depend on the findings alone |
| `public-registry` | No credentials, hidden text or committed `.blood` folder; a readable manifest, pinned dependencies and a licence |
| `strict-security` | All of that, plus safe and pinned workflows, no shell commands, a matching lock file, no look-alike names, no compiled files, and no outside dependency that can read data and send it |
| `first-party` | Nothing more. It leaves out two rules that do not fit packages inside the Blood compiler's own repository |

A required rule that could not run counts as failed. Compare scores only between reports with the same profile; the report names it.

### Configuration file

```toml
[scanner]
profile = "public-registry"
min_score = 80
fail_on_severity = "high"
strict = false
baseline = "accepted.toml"
```

Pass it with `--config`. Flags win over the file, and `baseline` is read from the file's own folder. An unknown key is an error, and no key turns a rule off.

A `.blood-scanner.toml` inside the project you scan is ignored unless you add `--trust-project-config`, so a project cannot relax its own check. The report records which file was used and whether it came from the project.

### Exit codes

| Code | Meaning |
| --- | --- |
| 0 | The scan finished and every limit you set was met |
| 1 | A limit you set failed, or the gate is `blocked` |
| 2 | A flag, the folder, the configuration or the baseline file is wrong |
| 3 | Partial scan: something that matters could not be read, or there was nothing to check |
| 4 | The scanner itself failed, or could not write a report |

A partial scan never counts as a pass.

### Accepting a finding

List accepted findings in a TOML file and pass it with `--baseline`:

```toml
[[suppress]]
rule = "PROCESS_EXEC"
path = "src/runner.blood"
reason = "Starts the formatter the user configured"
owner = "tools team"
expires = "2027-06-30"
```

Every field is required, the path names one file, and the entry stops working after its date. A missing or invalid file is an error.

An accepted finding no longer fails your own run. It keeps its effect on the score, and every report shows it with the reason, owner and date, so a project cannot raise its public score by excusing itself.

### Describe the packages

Run `blood-scanner resource .` to print a draft of `blood-resource.json`. Use `-o draft.json` to save it. Check the name, summary, address and package folders. Fill in each empty reason.

Version 1.2.0 adds an optional `packages` list. Each entry gives the folder containing `package.blood` (`.` for the root), a tag pattern with one `{version}` and the reasons for access.

```json
{
  "path": "cli",
  "releaseTag": "v{version}",
  "access": [{ "kind": "Fs", "reason": "Reads the file named on the command line." }]
}
```

Reports distinguish what the author says from what the scanner found. Package notes do not affect the score or select which folders to scan. The scanner still reads versions 1.0.0 and 1.1.0. It skips newer versions it does not recognize.

## The result

**Gate** is the short answer.

| Gate | Meaning |
| --- | --- |
| `clear` | No high or critical finding, and nothing that matters was skipped |
| `review` | At least one high finding, or native code next to a compiled file: the score cannot be above 69. Also when `--diff-base` shows native code that is new |
| `blocked` | A critical finding, or a rule your profile requires failed or did not run. The score is 0 |
| `unknown` | Part of the project could not be checked. There is no score |

**Score** adds up six parts. A failed rule loses its points once, however many findings it has. A part with no rule that applies is left out.

| Part | Weight |
| --- | --- |
| Security behaviour | 30 |
| Package conformance | 20 |
| Source and dependency provenance | 15 |
| Authority and native boundary | 15 |
| Maintenance reliability | 10 |
| Transparency | 10 |

`score = floor(100 × sum(weight × earned / possible) / sum(weight))`

Grades: A from 90, B from 80, C from 70, D from 60, F below 60. The maintenance part looks for release notes, such as a `CHANGELOG.md` with a heading for each version. Without them it is left out, so a project does not lose points for having no releases yet.

**Confidence** says how much the scanner could see. The report lists everything it skipped, and why.

## Checks that go online

`blood-scanner` cannot reach a network or start a program; its manifest does not allow either. Checks that need to are a second command:

```sh
blood build blood_programs.online.main --release -o ./blood-scanner-online
```

| Command | What it does |
| --- | --- |
| `verify DIR` | Asks each Git host whether the tags in `package.lock` still lead to the locked commits |
| `verify DIR --known-problems` | Downloads HOL's signed list of known problems, checks its signature and compares it with `package.lock`. Nothing about the project is sent |
| `verify-release FILE --repo OWNER/NAME --tag TAG --workflow PATH` | Checks GitHub's attestation that this workflow built the file from the tagged commit, and that the release builds on the one before |
| `submit DIR` | Prints the [Awesome Blood](https://github.com/hashgraph-online/awesome-blood) entry from `blood-resource.json`. Sends nothing. With `--open-pr` it forks the list and opens the pull request |
| `doctor DIR` | Names what stops a project from being checked on your machine, with a fix for each |

It starts `git`, `gh`, `blood`, `curl` and `openssl` directly, without a shell. Tag checks use https only and none of your Git settings or sign-ins. `verify-release` and `submit --open-pr` use your `gh` sign-in. Exit code 1 means a check failed, 2 a wrong argument, and 3 that something could not be checked.

## Change versions

`blood-fixes` is a separate program that moves a project to another version of Blood or of a package, checks the types and runs the tests before it keeps the change. Unlike the scanner, it downloads packages and runs your project's tests. [How it works, on your computer or in a workflow](docs/repair-a-project.md).

## Powers

Blood code can only reach files, the network or other programs when its manifest allows it. The report lists what each package names in its code and what each dependency is given:

```text
Powers:
  package app: Fs
  app > http: Net, Fs, Clock (declared)
  app > http > tls: Net (granted)
```

| Word | Meaning |
| --- | --- |
| `declared` | `caps` in the manifest lists them |
| `granted` | A `Grant` passes them to something the dependency brings along |
| `inferred` | A package in the same project without `caps`, so this is what its code names |
| `none` | Fetched without `caps`, so the compiler gives it nothing |
| `unstated` | The manifest gives no `caps` and the scanner cannot tell what is needed |

A program whose `main` provides `std.sys.Host` shows all ten powers.

The JSON report also lists every place with unsafe code, native libraries, direct operating system calls or a compiled file, and whether a comment explains it.

To see what an update can do that the old version could not, scan the new one and point at a checkout of the old one:

```console
$ ./blood-scanner scan ./new --diff-base ./old
New powers since the base version: 1
  + dependency http of app now has Net (use the network) (package.blood:7)
```

New powers do not change the score. The code of dependencies from other repositories is not fetched, so the scanner can list what they are given but not say whether they need it.

## Reports

- `text` and `markdown` show the first 50 findings and say when there are more.
- `json` holds everything and follows [this schema](schemas/blood-scan-result.v2.schema.json). `integrity.resultHash` is the same for the same files, rules and options.
- `sarif` works with GitHub code scanning. Fingerprints do not depend on line numbers, so moving code does not reopen an alert.
- `cyclonedx` writes a CycloneDX 1.6 JSON software bill of materials (SBOM).

The SARIF invocation sets `executionSuccessful` to false for a partial scan or one with no applicable checks. Its notifications explain missing coverage. A complete scan that fails policy still ran successfully. The Action skips the code scanning upload if the scan has no grade, including a blocked scan with missing input.

### Export an inventory

Save the reports outside the project so the next scan sees the same files.

```sh
blood-scanner scan . --report cyclonedx=../bom.json --report sarif=../scan.sarif
```

Each readable package manifest and each lock entry, including transitive ones, gets its own component. Check `blood:source` to tell a manifest from a lock entry. Names can repeat across workspaces. The export includes full locked commits and BLAKE3 hashes when present. It omits source addresses, paths and any name or version matching a credential pattern. It does not resolve dependencies, verify downloads or infer a build graph.

The inventory records the scan's tree digest, gate, lock finding count and coverage in `metadata.properties`. Names and versions accept up to 1024 ASCII letters, digits, underscores, dots, plus signs and hyphens, starting with a letter, digit or underscore. Check `blood:omitted` for skipped names and `blood:unversioned` for missing or unsupported versions. These gaps, lock findings, missing input or an empty inventory mark the composition `incomplete`. Otherwise it stays `unknown` because the build has not been observed.

No report holds a credential the scanner found, or the path of the folder on your computer.

Moving from the first format? See [what changed in version 2](docs/version-2.md).

## Use it as a library

`collect_snapshot` reads a folder and `scan_snapshot` judges what was read. The second one touches no files, so you can test your own code with a snapshot you made up. This program is in [`example/`](example/main.blood):

```blood
/// Uses the scanner as a library: scans the current folder and prints what was found.
namespace scan_example

pub fn main() -> u8 needs { std.sys.Fs, std.sys.Stdio, std.sys.Clock } fails { std.sys.IoError } {
    let snapshot = try { blood_scanner.collect_snapshot(".")? } catch {
        std.sys.IoError { .. } => {
            std.sys.Stdio.eprintln("cannot read this folder")
            return 2
        },
    }
    let now = std.sys.Clock.wall().ns
    let options = blood_scanner.ScanOptions { now_ns: if now < 0 { 0 } else { now.to_u64() } }
    let report = try { blood_scanner.scan_snapshot(move snapshot, options)? } catch {
        blood_scanner.ScanFault { why } => {
            std.sys.Stdio.eprintln(why)
            return 4
        },
    }
    for f in report.findings { std.sys.Stdio.write_out("${f.severity.label()} ${f.rule_id} ${f.file}:${f.line}\n")? }
    let gate = report.decision.gate.label()
    match report.decision.score {
        .Some(score) => std.sys.Stdio.write_out("$gate, $score/100\n")?,
        .None => std.sys.Stdio.write_out("$gate, no score\n")?,
    }
    0
}
```

A report also has `json()`, `markdown()`, `sarif()`, `cyclonedx()` and `text()`. To see every public name, run `blood map --sig "blood_scanner.*"`. Until version 1.0 a minor release may change the library.

## Development

The `blood_scanner` library is at the root and has no system service but files. The command is in `cli/`, the commands that go online are in `online/`, and the library example is in `example/`. `list/` holds the commands that check and update the [Awesome Blood](https://github.com/hashgraph-online/awesome-blood) list. `fixes/` holds the program that [changes versions](docs/repair-a-project.md). `programs/` holds only the start of the programs whose code other packages use. `repo_rules/` checks workflow files for it. Neither the library nor the command asks for the network or for starting programs, and CI checks that adding either one stops the build.

```sh
blood pkg fetch
blood check --all-errors
blood test
```

If linking fails on macOS with the 27.x SDK, set `SDKROOT` to an older SDK, `BLOOD_CC` to a Homebrew LLVM `clang`, or both.

[CONTRIBUTING.md](CONTRIBUTING.md) explains how to report a wrong finding, change a rule and send a pull request.

## License

Apache-2.0, see [LICENSE](LICENSE).
