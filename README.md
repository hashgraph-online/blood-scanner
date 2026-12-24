# blood-scanner

Checks a [Blood](https://github.com/anomalyco/blood) project for things a reviewer would want to know before using it: committed secrets, dependencies that can change, native code, risky workflows, missing tests and more. Written in Blood.

It only reads files. It never builds or runs the project it checks, never downloads anything, and never writes into the project's folder.

A clear result means these checks found nothing. It is not a security audit. Blood itself is pre-alpha, and its cryptography and TLS packages have not been audited.

## Install

The scanner is built and tested with one exact Blood version: `0.0.22`. Get it from the [Blood releases page](https://github.com/anomalyco/blood/releases/tag/v0.0.22), then check the download against the signed release record:

```sh
gh release verify-asset v0.0.22 <downloaded-file> --repo anomalyco/blood
```

Then build the scanner:

```sh
git clone https://github.com/hashgraph-online/blood-scanner
cd blood-scanner
blood pkg fetch
blood build blood_scanner_cli.main --release -o ./blood-scanner
```

## Use

```sh
./blood-scanner scan <folder>
```

This is the scanner's result for its own code:

```console
$ ./blood-scanner scan .
Blood scan: 88/100 (B)
Gate: Clear. Confidence: high. Checked 72 of 72 files.

  Security behaviour: 43 of 46 points, weight 30
  Package conformance: 23 of 23 points, weight 20
  Source and dependency provenance: 15 of 15 points, weight 15
  Authority and native boundary: 21 of 21 points, weight 15
  Maintenance reliability: 0 of 1 points, weight 10
  Transparency: 10 of 10 points, weight 10

Powers:
  package blood_scanner: Fs
  blood_scanner > regex: none (none)
  ...

Findings: 13
  [medium] UNAUDITED_CRYPTO_USE src/collect.blood:131
      Uses `std.crypto`.
  ...
```

It loses points for `std.crypto`, which it uses to fingerprint files, and for release history, which no scan of a folder can show.

### Flags

| Flag | Default | What it does |
| --- | --- | --- |
| `--format` | `text` | `text`, `json`, `markdown` or `sarif` |
| `--output`, `-o` | | Also write that report to a file |
| `--report FMT=FILE` | | Write one more report. Can be given several times, all from the same scan |
| `--min-score` | `0` | Fail below this score |
| `--fail-on-severity` | `none` | Fail on a finding of this severity or higher: `critical`, `high`, `medium`, `low` or `info` |
| `--strict` | off | Fail on any finding |
| `--baseline FILE` | | Accepted findings, see below |
| `--diff-base DIR` | | Folder with an earlier version. Powers that are new since then come first in the report |
| `--profile` | `default` | `first-party` is only for packages inside the Blood compiler's own repository, which share its version and release |
| `--repository`, `--commit`, `--package-path` | | What you scanned, recorded in the report |
| `--tool-commit` | | Commit the scanner was built from, recorded in the report |
| `--schema` | `v2` | `v1` writes the old report format until the next minor release |

### Exit codes

| Code | Meaning |
| --- | --- |
| 0 | The scan finished and every limit you set was met |
| 1 | A limit you set failed, or a critical finding blocks the project |
| 2 | A flag, the folder or the baseline file is wrong |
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

## The result

**Gate** is the short answer.

| Gate | Meaning |
| --- | --- |
| `clear` | No high or critical finding, and nothing that matters was skipped |
| `review` | At least one high finding. The score cannot be above 69 |
| `blocked` | A critical finding. The score is 0 |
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

Grades: A from 90, B from 80, C from 70, D from 60, F below 60. A scan of a folder has no release evidence, so the maintenance part earns nothing and 90 is the highest score today.

**Confidence** says how much the scanner could see. The report lists everything it skipped, and why.

## What it checks

| Rule | Severity | Finds |
| --- | --- | --- |
| `HARDCODED_SECRET` | high | Credential in a committed file |
| `HIDDEN_TEXT` | high | Invisible characters in code, scripts or workflows |
| `PRIVILEGED_UNTRUSTED_CHECKOUT` | high | Privileged workflow checks out code from a pull request |
| `WRITE_ALL_PERMISSIONS` | high | Workflow token can write to everything |
| `WORKFLOW_SCRIPT_INJECTION` | high | Workflow pastes outside text into a script |
| `ACTION_INPUT_IN_SCRIPT` | medium | Action pastes an input into a script |
| `GITHUB_ACTION_UNPINNED` | medium | Action is not pinned to a commit |
| `SHELL_WRAPPER` | high | Command text handed to a shell |
| `PROCESS_EXEC` | medium | Starts other programs |
| `ENCODED_BLOB` | low | Long encoded text in source |
| `ENV_FILE_COMMITTED` | medium | Environment file is committed |
| `UNAUDITED_CRYPTO_DEP` | medium | Depends on cryptography nobody has audited |
| `UNAUDITED_CRYPTO_USE` | medium | Uses cryptography nobody has audited |
| `MANIFEST_MISSING` | medium | No package manifest |
| `MANIFEST_INVALID` | medium | Package manifest cannot be read |
| `TOOLCHAIN_UNPINNED` | medium | Compiler version is not pinned |
| `VERSION_MISSING` | low | Package has no version |
| `TESTS_MISSING` | medium | No tests found |
| `DBG_LEFTOVER` | low | Debug print left in shipped code |
| `MERGE_CONFLICT_MARKER` | medium | Unresolved merge conflict |
| `RESOURCE_INVALID` | medium | `blood-resource.json` does not follow the specification |
| `DEP_UNPINNED` | high | Git dependency has no tag or commit |
| `DEP_BRANCH_PIN` | medium | Git dependency follows a branch |
| `LOCKFILE_MISSING` | medium | No `package.lock` |
| `BLOOD_STORE_NOT_IGNORED` | medium | `.blood` is not ignored by Git |
| `LOCKFILE_MISMATCH` | medium | `package.lock` does not match the manifests |
| `DEP_NAME_IMPERSONATES` | medium | Dependency from another repository has an official package's name |
| `LOOKALIKE_NAME` | medium | Name or address looks like another one |
| `STORE_COMMITTED` | high | Downloaded packages in `.blood` are committed |
| `UNSAFE_CODE` | high | Unsafe or native code |
| `FFI_SELF` | high | Package calls native libraries |
| `FFI_DEP` | high | Dependency may call native libraries |
| `LIBC_BYPASS` | medium | Direct operating system calls |
| `DEP_OVER_GRANTED` | medium | Dependency is given powers it does not use |
| `DEP_RISKY_CAPS` | medium | Dependency from another repository has the network next to files, variables or programs |
| `NATIVE_BINARY_COMMITTED` | medium | Compiled native code is committed |
| `README_MISSING` | low | No README |
| `LICENSE_MISSING` | low | No licence |
| `SECURITY_MD_MISSING` | low | No security policy |

Blood code is split into code, comments and text before the rules run, so naming `std.Unsafe` in a comment is not a finding. Findings in test code are shown at low severity and cost no points. A file only counts as test code when it holds tests and no shipped file uses it; its name alone is not enough.

Documentation can explain a finding. It never lowers its severity.

[How often the rules are right](docs/calibration.md) lists the projects they were measured on, the one wrong high finding, and what the scanner is known to miss.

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

No report holds a credential the scanner found, or the path of the folder on your computer.

Moving from the first format? See [what changed in version 2](docs/version-2.md).

## GitHub Action

```yaml
- uses: hashgraph-online/blood-scanner@<full-commit-sha>
  with:
    plugin_dir: .
    min_score: 80
    fail_on_severity: high
```

The Action installs Blood 0.0.22, checks its checksum, builds the scanner from the commit you pinned and scans once.

| Input | Default | |
| --- | --- | --- |
| `plugin_dir` | `.` | Folder to scan |
| `min_score` | `80` | Lowest score that passes |
| `fail_on_severity` | `high` | Severity that fails the step |
| `strict` | `false` | Fail on any finding |
| `format`, `output` | `text` | Report in the log, and a file to write it to |
| `baseline` | | Accepted findings |
| `write_step_summary` | `true` | Add the report to the job summary |
| `upload_sarif`, `sarif_file` | `false`, `scan.sarif` | Send findings to GitHub code scanning. The job needs `security-events: write` |

Outputs: `score`, `grade` and `gate`. Score and grade are empty when a scan has none, so read `gate` first.

## Development

The repository holds two packages: the `blood_scanner` library at the root, which has no system service but files, and the command in `cli/`. Neither manifest asks for the network or for starting programs, and CI checks that adding either one stops the build.

```sh
blood pkg fetch
blood check --all-errors
blood test
```

If linking fails on macOS with the 27.x SDK, set `SDKROOT` to an older SDK or `BLOOD_CC` to a Homebrew LLVM `clang`.

## License

Apache-2.0, see [LICENSE](LICENSE).
