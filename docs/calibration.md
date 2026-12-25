# How often the rules are right

Measured with ruleset 2.5.0 on 25 December 2026, on 221 public projects. The older measurements are further down.

## What ruleset 2.5.0 changed

- **Release notes** (`RELEASE_HISTORY`). This point could never be earned. A project now earns it with a `CHANGELOG.md` that has a heading for each version, or with one file per version in `docs/releases`. Without release notes the part is left out of the score, so no project loses points.
- **Secrets behind a name** (`HARDCODED_SECRET`). A value stored under a name such as `token` or `password` is now a finding only when it looks like a secret: letters and digits mixed, not an address, a path or a plain number. Before, most of these findings were wrong.
- **Private keys.** The first line of a private key is no longer enough. The key has to follow it.
- **Test data.** A value found only by its name counts as low when it is in a folder named `test`, `tests`, `testdata` or `fixtures`. Keys with a fixed format, such as an AWS access key, still count as high there.

## What was scanned for 2.5.0

| Group | Projects | How they were chosen |
| --- | --- | --- |
| First | 157 | Public projects with a `package.blood` file from a GitHub code search, and projects proposed for a public list |
| Second | 64 | A random pick from other searches for Blood files, with no project of the first group |

Forks and large repositories were left out. Our own projects and the Blood compiler were left out too. The secret rule was changed while looking at the first group. The second group was picked after that and changed nothing, so it is the fairer test.

| | First, 2.4.0 | First, 2.5.0 | Second, 2.4.0 | Second, 2.5.0 |
| --- | --- | --- | --- | --- |
| A / B / C / D / F | 5 / 23 / 36 / 75 / 14 | 27 / 36 / 25 / 63 / 2 | 0 / 6 / 20 / 28 / 9 | 4 / 25 / 7 / 26 / 1 |
| No score, because the scan was partial | 4 | 4 | 1 | 1 |
| Needs review | 79 | 62 | 34 | 27 |
| High `HARDCODED_SECRET` findings | 1,158 | 18 | 265 | 54 |

No score went down. All 221 projects gave the same `resultHash` when scanned a second time.

## High findings with 2.5.0

| Rule | First | Second | What we saw |
| --- | --- | --- | --- |
| `UNSAFE_CODE` | 7,742 | 1,579 | Every line uses `Unsafe` outside a comment. A script checked this. |
| `HIDDEN_TEXT` | 633 | 0 | All in one project, which keeps hostile text as test data. |
| `SHELL_WRAPPER` | 163 | 31 | Second group: 27 start a shell, 3 are install instructions written as text, 1 is wrong (a list of shell names). The first group has the same two kinds of mistake. |
| `HARDCODED_SECRET` | 18 | 54 | All have the form of a real secret. Most are examples, and 41 of the second group are in one project that finds secrets itself. |

We did not try any of the values, so we cannot say whether one of them still works.

## What ruleset 2.3.0 changed

`NATIVE_BINARY_COMMITTED` counted WebAssembly test files as compiled code a project ships. A WebAssembly file in the top `tests/` or `test/` folder that nothing outside it names is now listed at low severity and costs no points.

## What ruleset 2.4.0 changed

Calling a native library used to be a high finding, so the score could not go above 69 and the project needed a review. Most of the projects this held back had nothing else against them: a binding to an operating system library has to call native code. Calling native code is now a medium finding, and the report says "Uses native code".

These still need a review:

- Native code in a project that also holds a compiled file, because nobody can read that file.
- Native code that is new since the version given with `--diff-base`.
- Unsafe code, shell commands, secrets and every other high finding, as before.

On 25 December 2026 we scanned 239 folders in five public repositories with both rulesets. Packages of the compiler used `--profile first-party` where it fits.

| Folders | Count | Needs review, before | Needs review, now | A / B / C / D / F, before | A / B / C / D / F, now |
| --- | --- | --- | --- | --- | --- |
| Packages of the Blood compiler, under `pkg/` | 119 | 34 | 2 | 60 / 24 / 1 / 34 / 0 | 60 / 54 / 3 / 2 / 0 |
| Other folders of the Blood repository | 67 | 42 | 5 | 6 / 6 / 3 / 41 / 11 | 6 / 16 / 12 / 22 / 11 |
| Other public projects | 53 | 6 | 0 | 0 / 3 / 0 / 50 / 0 | 0 / 3 / 2 / 48 / 0 |

No score went down.

| Project | Commit |
| --- | --- |
| [anomalyco/blood](https://github.com/anomalyco/blood) | `f028655c07915cdb37bf2ae92bde3141fe8c306f` |
| [anomalyco/tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) | `53868306130cb4039580b2d12bf9d57684f93ab8` |
| [anomalyco/blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) | `0e90979cd3e180ba52350dc0aea21c9154237f90` |
| [orhun/batatui](https://github.com/orhun/batatui) | `148b86ce2f21cf4f38402358762f7bb8d625d682` |
| [rvcas/spatter](https://github.com/rvcas/spatter) | `62c4d0ad771fa731d41704a90346138b4850315e` |

## Measured with ruleset 2.2.0

This part is from 24 December 2026.

### What was scanned

122 scans of public code, each pinned to a commit:

| Project | Commit | Scans |
| --- | --- | --- |
| [anomalyco/blood](https://github.com/anomalyco/blood) | `0d07ddcf89721ce27cff19f8a346029fc0f28937` | The whole repository, and each package under `pkg/` |
| [hashgraph-online/awesome-blood](https://github.com/hashgraph-online/awesome-blood) | `bad4390a` | 1 |
| [hashgraph-online/blood-scanner](https://github.com/hashgraph-online/blood-scanner) | `7f86f760` | 1 |
| batatui | `148b86ce` | 1 |
| blood-benchmarks | `0e90979c` | 1 |
| tree-sitter-blood | `53868306` | 1 |

Every project was scanned twice. All 122 pairs had the same `resultHash`.

### High findings

There were 169 different places with a high finding and none with a critical one. Each was compared with the source line it points at.

| Rule | Places | Right | Wrong |
| --- | --- | --- | --- |
| `UNSAFE_CODE` | 76 | 76 | 0 |
| `FFI_SELF` | 59 | 59 | 0 |
| `FFI_DEP` | 26 | 26 | 0 |
| `SHELL_WRAPPER` | 8 | 7 | 1 |
| Total | 169 | 168 | 1 (0.6%) |

"Right" means that the line does what the rule says. It does not mean the project has a security problem: an operating system wrapper has to use native code. The wrong one is a line in the compiler that writes a shell script to a file for the reader to run.

## Limits of this measurement

- The comparison was done by a script and by reading the shell findings. No independent person has labelled the findings.
- Six fake tokens such as `ghp_aaaa…` were found at first. The rule now ignores values that repeat one character twelve times, and the numbers above are from after that change. A fresh set of projects may do worse.
- Most of the code measured with ruleset 2.2.0 is the compiler and its official packages.
- `HIDDEN_TEXT`, `LOOKALIKE_NAME`, `DEP_NAME_IMPERSONATES`, `STORE_COMMITTED` and `LOCKFILE_MISMATCH` found nothing in the projects scanned with ruleset 2.2.0. That shows they stay quiet on ordinary code. Only the tests show that they find anything.
- Nobody knows how many problems the scanner missed.

## Known misses

`src/evasion_tests.blood` keeps these as tests, so a change shows up.

- A key put together from several strings.
- A password made only of words, or only of digits, stored under a name such as `password`.
- A program that writes code to a file and runs it later. The scanner reports the call that starts a program and cannot tell what it starts.

The scanner also cannot see:

- A tag that was moved after the lock file was written. The lock file still names the old commit; the scan does not ask the server.
- What a dependency's code does. It reports the powers a dependency is given, not its source.
- Files that are too large, not text, or behind a link. The report counts them, and the scan is partial when they could matter.
