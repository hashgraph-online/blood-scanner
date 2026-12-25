# How often the rules are right

Measured with ruleset 2.2.0 on 24 December 2026.

Ruleset 2.3.0 changed one rule, `NATIVE_BINARY_COMMITTED`. While checking public projects we found it wrong about [ryuzcorp/blade](https://github.com/ryuzcorp/blade): 17 WebAssembly files under `tests/` were counted as compiled code the project ships. They are test data. A WebAssembly file in the top `tests/` or `test/` folder that nothing outside it names is now listed at low severity and costs no points. The numbers below do not cover that rule and were not measured again.

Ruleset 2.4.0 changed how native code counts. The next section shows what that did to the scores. The sections after it are from ruleset 2.2.0.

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

## What was scanned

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

## High findings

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
- Most of this code is the compiler and its official packages. There are few other public Blood projects so far.
- `HIDDEN_TEXT`, `LOOKALIKE_NAME`, `DEP_NAME_IMPERSONATES`, `STORE_COMMITTED` and `LOCKFILE_MISMATCH` found nothing in these projects. That shows they stay quiet on ordinary code. Only the tests show that they find anything.
- Nobody knows how many problems the scanner missed.

## Known misses

`src/evasion_tests.blood` keeps these as tests, so a change shows up.

- A key put together from several strings.
- A program that writes code to a file and runs it later. The scanner reports the call that starts a program and cannot tell what it starts.

The scanner also cannot see:

- A tag that was moved after the lock file was written. The lock file still names the old commit; the scan does not ask the server.
- What a dependency's code does. It reports the powers a dependency is given, not its source.
- Files that are too large, not text, or behind a link. The report counts them, and the scan is partial when they could matter.
