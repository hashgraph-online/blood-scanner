# Rules

Ruleset 2.10.0. Refresh this page with `blood-scanner lint --list-rules --format markdown`.

| Rule | Severity | Finds |
| --- | --- | --- |
| [`HARDCODED_SECRET`](#hardcoded_secret) | high | Credential in a committed file |
| [`PRIVILEGED_UNTRUSTED_CHECKOUT`](#privileged_untrusted_checkout) | high | Privileged workflow checks out code from a pull request |
| [`WRITE_ALL_PERMISSIONS`](#write_all_permissions) | high | Workflow token can write to everything |
| [`WORKFLOW_SCRIPT_INJECTION`](#workflow_script_injection) | high | Workflow pastes outside text into a script |
| [`ACTION_INPUT_IN_SCRIPT`](#action_input_in_script) | medium | Action pastes an input into a script |
| [`GITHUB_ACTION_UNPINNED`](#github_action_unpinned) | medium | Action is not pinned to a commit |
| [`SHELL_WRAPPER`](#shell_wrapper) | high | Command text handed to a shell |
| [`PROCESS_EXEC`](#process_exec) | medium | Starts other programs |
| [`ENCODED_BLOB`](#encoded_blob) | low | Long encoded text in source |
| [`ENV_FILE_COMMITTED`](#env_file_committed) | medium | Environment file is committed |
| [`CREDENTIAL_FILE_COMMITTED`](#credential_file_committed) | medium | Well-known credential file is committed |
| [`UNAUDITED_CRYPTO_DEP`](#unaudited_crypto_dep) | medium | Depends on cryptography nobody has audited |
| [`UNAUDITED_CRYPTO_USE`](#unaudited_crypto_use) | medium | Uses cryptography nobody has audited |
| [`HIDDEN_TEXT`](#hidden_text) | high | Invisible characters in code |
| [`MANIFEST_MISSING`](#manifest_missing) | medium | No package manifest |
| [`MANIFEST_INVALID`](#manifest_invalid) | medium | Package manifest cannot be read |
| [`TOOLCHAIN_UNPINNED`](#toolchain_unpinned) | medium | Compiler version is not pinned |
| [`VERSION_MISSING`](#version_missing) | low | Package has no version |
| [`TESTS_MISSING`](#tests_missing) | medium | No tests found |
| [`DBG_LEFTOVER`](#dbg_leftover) | low | Debug print left in shipped code |
| [`MERGE_CONFLICT_MARKER`](#merge_conflict_marker) | medium | Unresolved merge conflict |
| [`RESOURCE_INVALID`](#resource_invalid) | medium | `blood-resource.json` does not follow the specification |
| [`DEP_UNPINNED`](#dep_unpinned) | high | Git dependency has no tag or commit |
| [`DEP_BRANCH_PIN`](#dep_branch_pin) | medium | Git dependency follows a branch |
| [`LOCKFILE_MISSING`](#lockfile_missing) | medium | No `package.lock` |
| [`BLOOD_STORE_NOT_IGNORED`](#blood_store_not_ignored) | medium | `.blood` is not ignored by Git |
| [`LOCKFILE_MISMATCH`](#lockfile_mismatch) | medium | Lock file does not match the manifests |
| [`DEP_NAME_IMPERSONATES`](#dep_name_impersonates) | medium | Dependency has an official package's name |
| [`LOOKALIKE_NAME`](#lookalike_name) | medium | Name looks like another name |
| [`STORE_COMMITTED`](#store_committed) | high | Downloaded packages are committed |
| [`UNSAFE_CODE`](#unsafe_code) | high | Unsafe code |
| [`FFI_SELF`](#ffi_self) | medium | Uses native code |
| [`FFI_DEP`](#ffi_dep) | medium | Dependency may call native libraries |
| [`LIBC_BYPASS`](#libc_bypass) | medium | Direct operating system calls |
| [`DEP_OVER_GRANTED`](#dep_over_granted) | medium | Dependency is given powers it does not use |
| [`DEP_RISKY_CAPS`](#dep_risky_caps) | medium | Outside dependency can read data and send it |
| [`NATIVE_BINARY_COMMITTED`](#native_binary_committed) | medium | Compiled code is committed |
| [`RELEASE_HISTORY`](#release_history) | info | Release notes |
| [`README_MISSING`](#readme_missing) | low | No README |
| [`LICENSE_MISSING`](#license_missing) | low | No licence |
| [`SECURITY_MD_MISSING`](#security_md_missing) | low | No security policy |

## HARDCODED_SECRET

**Credential in a committed file.** Anyone who can read the project can use the credential, and it stays in the history after removal.

Severity: high. Counts toward: Security behaviour (8 points). Precision: medium.

**Fix:** Revoke it, remove it from the project and read it from the environment at run time.

Dangerous:

`src/demo.blood`:

```text
namespace demo

const KEY: str = "AKIA<16 letters and digits>"
```

Safe:

`src/demo.blood`:

```text
namespace demo

pub fn key() -> str needs { std.sys.Env } { std.sys.Env.get("SERVICE_KEY") ?? "" }
```

## PRIVILEGED_UNTRUSTED_CHECKOUT

**Privileged workflow checks out code from a pull request.** The workflow has secrets and write access, and it runs files a stranger controls.

Severity: high. Counts toward: Security behaviour (5 points). Precision: high.

**Fix:** Check out pull request code only in a workflow with a read-only token and no secrets.

Dangerous:

`.github/workflows/check.yml`:

```yaml
on: pull_request_target
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@0d07ddcf89721ce27cff19f8a346029fc0f28937
        with:
          ref: ${{ github.event.pull_request.head.sha }}
```

Safe:

`.github/workflows/check.yml`:

```yaml
on: pull_request
jobs:
  check:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@0d07ddcf89721ce27cff19f8a346029fc0f28937
```

## WRITE_ALL_PERMISSIONS

**Workflow token can write to everything.** Any step, including third-party actions, can change code, releases and settings.

Severity: high. Counts toward: Security behaviour (4 points). Precision: very-high.

**Fix:** List only the permissions each job needs.

Dangerous:

`.github/workflows/check.yml`:

```yaml
on: push
jobs:
  check:
    runs-on: ubuntu-latest
    permissions: write-all
```

Safe:

`.github/workflows/check.yml`:

```yaml
on: push
jobs:
  check:
    runs-on: ubuntu-latest
    permissions:
      contents: read
```

## WORKFLOW_SCRIPT_INJECTION

**Workflow pastes outside text into a script.** A pull request title, branch name or comment can then run commands with the workflow's token.

Severity: high. Counts toward: Security behaviour (5 points). Precision: high.

**Fix:** Put the value in `env` and use the quoted variable in the script.

Dangerous:

`.github/workflows/check.yml`:

```yaml
on: pull_request
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - run: echo "${{ github.event.pull_request.title }}"
```

Safe:

`.github/workflows/check.yml`:

```yaml
on: pull_request
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - env:
          TITLE: ${{ github.event.pull_request.title }}
        run: echo "$TITLE"
```

## ACTION_INPUT_IN_SCRIPT

**Action pastes an input into a script.** Whoever controls the input can run commands in every workflow that uses the action.

Severity: medium. Counts toward: Security behaviour (2 points). Precision: high.

**Fix:** Put the input in `env` and use the quoted variable in the script.

Dangerous:

`action.yml`:

```yaml
runs:
  using: composite
  steps:
    - shell: bash
      run: ls "${{ inputs.folder }}"
```

Safe:

`action.yml`:

```yaml
runs:
  using: composite
  steps:
    - shell: bash
      env:
        FOLDER: ${{ inputs.folder }}
      run: ls "$FOLDER"
```

## GITHUB_ACTION_UNPINNED

**Action is not pinned to a commit.** Tags and branches can be moved to different code after review.

Severity: medium. Counts toward: Security behaviour (4 points). Precision: very-high.

**Fix:** Use the full 40-character commit, with the version in a comment.

Dangerous:

`.github/workflows/check.yml`:

```yaml
on: push
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
```

Safe:

`.github/workflows/check.yml`:

```yaml
on: push
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@0d07ddcf89721ce27cff19f8a346029fc0f28937 # v4
```

## SHELL_WRAPPER

**Command text handed to a shell.** A shell interprets every character, so text from outside can become commands.

Severity: high. Counts toward: Security behaviour (4 points). Precision: medium.

**Fix:** Pass the program and its arguments as a list. Do not pipe a download into a shell.

Dangerous:

`src/demo.blood`:

```text
namespace demo

fn list(folder: str) { std.sys.run_status(std.sys.command("sh").args(["-c", "ls $folder"])) }
```

Safe:

`src/demo.blood`:

```text
namespace demo

fn list(folder: str) { std.sys.run_status(std.sys.command("ls").args([folder])) }
```

## PROCESS_EXEC

**Starts other programs.** A child process has the user's full access, whatever this package was granted.

Severity: medium. Counts toward: Security behaviour (4 points). Precision: high.

**Fix:** Confirm it is needed, name it in the README and never build arguments from untrusted text.

Dangerous:

`src/demo.blood`:

```text
namespace demo

fn stamp() { std.sys.run_status(std.sys.command("date")) }
```

Safe:

`src/demo.blood`:

```text
namespace demo

fn stamp() -> i64 needs { std.sys.Clock } { std.sys.Clock.wall().ns }
```

## ENCODED_BLOB

**Long encoded text in source.** Reviewers cannot see what encoded data holds.

Severity: low. Counts toward: Security behaviour (2 points). Precision: medium.

**Fix:** Keep the data in a named file, or say next to it what it is and how to rebuild it.

Dangerous:

`src/demo.blood`:

```text
namespace demo

const TABLE: str = "QUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJDQUJD"
```

Safe:

`src/demo.blood`:

```text
namespace demo

/// Built from data/table.csv; read at run time.
const TABLE: str = "data/table.bin"
```

## ENV_FILE_COMMITTED

**Environment file is committed.** These files usually hold credentials.

Severity: medium. Counts toward: Security behaviour (2 points). Precision: high.

**Fix:** Remove it, ignore `.env*`, and keep a `.env.example` with placeholders.

Dangerous:

`.env`:

```text
SERVICE_KEY=abc
```

Safe:

`.env.example`:

```text
SERVICE_KEY=
```

## CREDENTIAL_FILE_COMMITTED

**Well-known credential file is committed.** Files like an `.npmrc` with a registry token, a `.netrc`, a `.pypirc` with a password, a `.git-credentials` or a `.docker/config.json` with a registry login hold credentials for services outside the project, and stay in the history after removal.

Severity: medium. Counts toward: Security behaviour (2 points). Precision: high.

**Fix:** Revoke the credential, remove the file, read a new credential from the environment or a secret store at run time, and ignore the name in `.gitignore`.

Dangerous:

`.npmrc`:

```text
//registry.npmjs.org/:_authToken=xkCVde8NgARdKqcfEDes
```

`.pypirc`:

```text
[pypi]
username = ada
password = Qw3rTyV9Xm2Pz4Kd
```

`.docker/config.json`:

```json
{
  "auths": {
    "https://index.docker.io/v1/": {
      "auth": "YWRhOlF3M3JUeVY5WG0yUHo0S2Q="
    }
  }
}
```

Safe:

`.npmrc`:

```text
registry=https://registry.npmjs.org/
save-exact=true
```

`.docker/config.json`:

```json
{"auths": {}, "credsStore": "desktop"}
```

## UNAUDITED_CRYPTO_DEP

**Depends on cryptography nobody has audited.** Blood's own security policy says its cryptography and TLS packages have not been audited.

Severity: medium. Counts toward: Security behaviour (3 points). Precision: very-high.

**Fix:** Use audited software for anything that protects real data.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "tls", source: .Blood }
    ]
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "regex", source: .Blood }
    ]
}
```

## UNAUDITED_CRYPTO_USE

**Uses cryptography nobody has audited.** Blood's own security policy says `std.crypto` and BLAKE3 have not been audited.

Severity: medium. Counts toward: Security behaviour (3 points). Precision: high.

**Fix:** Use audited software for anything that protects real data. Checksums of public files are lower risk.

Dangerous:

`src/demo.blood`:

```text
namespace demo

fn digest(b: [u8]) { std.crypto.Sha256.new() }
```

Safe:

`src/demo.blood`:

```text
namespace demo

/// The caller passes a digest made by an audited program.
fn same(a: str, b: str) -> bool { a == b }
```

## HIDDEN_TEXT

**Invisible characters in code.** The code can do something else than what a reader sees.

Severity: high. Counts toward: Security behaviour (5 points). Precision: very-high.

**Fix:** Remove the characters, or write them as escapes such as `\u{202E}`.

Dangerous:

`src/demo.blood`:

```text
namespace demo

const NAME: str = "user<U+202E>nimda"
```

Safe:

`src/demo.blood`:

```text
namespace demo

const NAME: str = "user"
```

## MANIFEST_MISSING

**No package manifest.** Without `package.blood` nobody can add the project as a dependency or see what it asks for.

Severity: medium. Counts toward: Package conformance (4 points). Precision: high.

**Fix:** Add a `package.blood` with at least a name.

Dangerous:

No `package.blood`.

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
}
```

## MANIFEST_INVALID

**Package manifest cannot be read.** The scanner could not tell which dependencies and permissions the package declares.

Severity: medium. Counts toward: Package conformance (4 points). Precision: high.

**Fix:** Write the manifest as one literal `Package { ... }` value with a `name`.

Dangerous:

`package.blood`:

```text
Package { version: "0.1.0" }
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
}
```

## TOOLCHAIN_UNPINNED

**Compiler version is not pinned.** Blood is pre-alpha and changes between releases, so the project may stop building.

Severity: medium. Counts toward: Package conformance (4 points). Precision: very-high.

**Fix:** Set `toolchain` in the root `package.blood` or `workspace.blood`.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
}
```

## VERSION_MISSING

**Package has no version.** Users cannot tell which release they have.

Severity: low. Counts toward: Package conformance (2 points). Precision: very-high.

**Fix:** Set `version` in `package.blood` and tag releases to match.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    toolchain: "0.0.28"
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
}
```

## TESTS_MISSING

**No tests found.** `blood test` has nothing to run.

Severity: medium. Counts toward: Package conformance (4 points). Precision: high.

**Fix:** Add `test "..." { }` blocks for the behaviour users rely on.

Dangerous:

No `src/demo_tests.blood`.

Safe:

`src/demo_tests.blood`:

```text
namespace demo

test "one" { assert one() == 1 }
```

## DBG_LEFTOVER

**Debug print left in shipped code.** `dbg()` writes to standard error, and Blood refuses it in packages others use.

Severity: low. Counts toward: Package conformance (1 points). Precision: high.

**Fix:** Remove the call, or log through `std.Log`.

Dangerous:

`src/demo.blood`:

```text
namespace demo

pub fn one() -> u64 { dbg(1) }
```

Safe:

`src/demo.blood`:

```text
namespace demo

pub fn one() -> u64 { 1 }
```

## MERGE_CONFLICT_MARKER

**Unresolved merge conflict.** The file holds two versions at once.

Severity: medium. Counts toward: Package conformance (2 points). Precision: very-high.

**Fix:** Resolve the conflict and remove the markers.

Dangerous:

`src/demo.blood`:

```text
namespace demo

 <<<<<<< ours
pub fn one() -> u64 { 1 }
 =======
pub fn one() -> u64 { 2 }
 >>>>>>> theirs
```

Safe:

`src/demo.blood`:

```text
namespace demo

pub fn one() -> u64 { 1 }
```

## RESOURCE_INVALID

**`blood-resource.json` does not follow the specification.** Lists and directories that read the file will reject it.

Severity: medium. Counts toward: Package conformance (2 points). Precision: very-high.

**Fix:** Fix each listed problem. The specification is in the awesome-blood repository.

Dangerous:

`blood-resource.json`:

```json
{ "name": "Demo" }
```

Safe:

No `blood-resource.json`.

## DEP_UNPINNED

**Git dependency has no tag or commit.** The dependency can change without any change in this project.

Severity: high. Counts toward: Source and dependency provenance (5 points). Precision: very-high.

**Fix:** Set `tag` or `rev`.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git" } }
    ]
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", tag: "v1.0.0" } }
    ]
}
```

## DEP_BRANCH_PIN

**Git dependency follows a branch.** A branch moves with every push to it.

Severity: medium. Counts toward: Source and dependency provenance (4 points). Precision: very-high.

**Fix:** Set `tag` or `rev` instead of `branch`.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", branch: "main" } }
    ]
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", tag: "v1.0.0" } }
    ]
}
```

## LOCKFILE_MISSING

**No `package.lock`.** Without it, builds cannot prove they use the same dependency code.

Severity: medium. Counts toward: Source and dependency provenance (4 points). Precision: very-high.

**Fix:** Run `blood pkg lock` and commit `package.lock`.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", tag: "v1.0.0" } }
    ]
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", tag: "v1.0.0" } }
    ]
}
```

`package.lock`:

```text
Lock {
  deps: [
    LockedDep {
      name: "thing"
      url: "https://github.com/example/thing.git"
      ref: "refs/tags/v1.0.0"
      commit: "0d07ddcf89721ce27cff19f8a346029fc0f28937"
      hash: "blake3:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    }
  ]
}
```

## BLOOD_STORE_NOT_IGNORED

**`.blood` is not ignored by Git.** A committed store can carry prepared build results. Blood's guidance is never to trust one.

Severity: medium. Counts toward: Source and dependency provenance (2 points). Precision: very-high.

**Fix:** Add `.blood/` to `.gitignore`.

Dangerous:

`.gitignore`:

```text
build/
```

Safe:

`.gitignore`:

```text
build/
.blood/
```

## LOCKFILE_MISMATCH

**Lock file does not match the manifests.** A lock file that says something else can bring in code nobody chose, and review rarely looks at it.

Severity: medium. Counts toward: Source and dependency provenance (4 points). Precision: very-high.

**Fix:** Run `blood pkg lock` and commit the result.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", tag: "v1.0.0" } }
    ]
}
```

`package.lock`:

```text
Lock {
  deps: [
    LockedDep {
      name: "other"
      url: "https://github.com/example/thing.git"
      ref: "refs/tags/v1.0.0"
      commit: "0d07ddcf89721ce27cff19f8a346029fc0f28937"
      hash: "blake3:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    }
  ]
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", tag: "v1.0.0" } }
    ]
}
```

`package.lock`:

```text
Lock {
  deps: [
    LockedDep {
      name: "thing"
      url: "https://github.com/example/thing.git"
      ref: "refs/tags/v1.0.0"
      commit: "0d07ddcf89721ce27cff19f8a346029fc0f28937"
      hash: "blake3:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    }
  ]
}
```

## DEP_NAME_IMPERSONATES

**Dependency has an official package's name.** Readers take the name for the official package, and the code comes from somewhere else.

Severity: medium. Counts toward: Source and dependency provenance (3 points). Precision: high.

**Fix:** Use `source: .Blood`, or give the package another name.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "regex", source: .Git { url: "https://github.com/example/regex.git", tag: "v1.0.0" } }
    ]
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "regex", source: .Blood }
    ]
}
```

## LOOKALIKE_NAME

**Name looks like another name.** A swapped letter is easy to miss in review and leads to other code.

Severity: medium. Counts toward: Source and dependency provenance (3 points). Precision: high.

**Fix:** Check the address letter by letter, and use plain ASCII names.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "regex", source: .Git { url: "https://github.com/anomaIyco/blood.git", tag: "v0.0.28" } }
    ]
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "regex", source: .Git { url: "https://github.com/anomalyco/blood.git", tag: "v0.0.28" } }
    ]
}
```

## STORE_COMMITTED

**Downloaded packages are committed.** Changed copies of dependencies can hide in `.blood`, where nobody looks.

Severity: high. Counts toward: Source and dependency provenance (4 points). Precision: very-high.

**Fix:** Run `git rm -r --cached .blood` and add `.blood/` to `.gitignore`.

Dangerous:

```sh
git add --force .blood
```

Safe:

```sh
git rm -r --cached .blood
echo '.blood/' >> .gitignore
```

## UNSAFE_CODE

**Unsafe code.** The compiler cannot check this code, and permissions do not limit it.

Severity: high. Counts toward: Authority and native boundary (4 points). Precision: high.

**Fix:** Use safe standard library calls, or keep the unsafe part small and explain it.

Dangerous:

`src/demo.blood`:

```text
namespace demo

fn first(p: std.Ptr<u8>) -> u8 { std.Unsafe.read(p) }
```

Safe:

`src/demo.blood`:

```text
namespace demo

fn first(b: [u8]) -> Option<u8> { b.first() }
```

## FFI_SELF

**Uses native code.** Native code runs with the full access of the program that uses it.

Severity: medium. Counts toward: Authority and native boundary (4 points). Precision: very-high.

**Fix:** Keep native code only where it is essential, and say what it is for.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    ffi: Ffi { symbols: ["getpid"] }
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
}
```

## FFI_DEP

**Dependency may call native libraries.** Native code runs with the full access of the program that uses it.

Severity: medium. Counts toward: Authority and native boundary (4 points). Precision: very-high.

**Fix:** Grant `allow_ffi` or `allow_callbacks` only to dependencies you have reviewed.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", tag: "v1.0.0" }, allow_ffi: true }
    ]
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", tag: "v1.0.0" } }
    ]
}
```

## LIBC_BYPASS

**Direct operating system calls.** These calls go around the services that permissions and tests control.

Severity: medium. Counts toward: Authority and native boundary (3 points). Precision: high.

**Fix:** Use `std.sys` services.

Dangerous:

`src/demo.blood`:

```text
namespace demo

fn id() { std.os.Libc.getpid() }
```

Safe:

`src/demo.blood`:

```text
namespace demo

fn now() -> i64 needs { std.sys.Clock } { std.sys.Clock.wall().ns }
```

## DEP_OVER_GRANTED

**Dependency is given powers it does not use.** An unused power does nothing today and is there for the next version, or for an attacker.

Severity: medium. Counts toward: Authority and native boundary (3 points). Precision: high.

**Fix:** Remove the unused names from `caps`.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "near", source: .Path { path: "near" }, caps: [.Net] }
    ]
}
```

`near/package.blood`:

```text
Package { name: "near" }
```

`near/src/near.blood`:

```text
namespace near

pub fn two() -> u64 { 2 }
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "near", source: .Path { path: "near" } }
    ]
}
```

`near/package.blood`:

```text
Package { name: "near" }
```

`near/src/near.blood`:

```text
namespace near

pub fn two() -> u64 { 2 }
```

## DEP_RISKY_CAPS

**Outside dependency can read data and send it.** Code from another repository that has the network next to files, variables or programs can send away what it reads.

Severity: medium. Counts toward: Authority and native boundary (3 points). Precision: very-high.

**Fix:** Drop one of the powers, or review the dependency and pin the reviewed commit.

Dangerous:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", tag: "v1.0.0" }, caps: [.Net, .Env] }
    ]
}
```

Safe:

`package.blood`:

```text
Package {
    name: "demo"
    version: "0.1.0"
    toolchain: "0.0.28"
    src: "src"
    deps: [
        Dep { name: "thing", source: .Git { url: "https://github.com/example/thing.git", tag: "v1.0.0" }, caps: [.Net] }
    ]
}
```

## NATIVE_BINARY_COMMITTED

**Compiled code is committed.** Nobody can read a compiled file, and no Blood permission limits native code once it runs.

Severity: medium. Counts toward: Authority and native boundary (3 points). Precision: very-high.

**Fix:** Build it from source, or publish it as a release file with a checksum.

Dangerous:

```sh
git add lib/libfast.a
```

Safe:

```sh
cc -c native/fast.c -o build/fast.o
```

## RELEASE_HISTORY

**Release notes.** Release notes tell people what changed between two versions.

Severity: info. Counts toward: Maintenance reliability (1 points). Precision: very-high.

**Fix:** Keep a `CHANGELOG.md` with a heading for each version, or one file per version in `docs/releases`. Without them this part is left out of the score, so nothing is lost.

Safe:

`CHANGELOG.md`:

```text
# Changes

## 0.1.0

First version.
```

## README_MISSING

**No README.** Users cannot see what the project does or how to use it.

Severity: low. Counts toward: Transparency (3 points). Precision: very-high.

**Fix:** Add a README with purpose, setup and limits.

Dangerous:

No `README.md`.

Safe:

`README.md`:

```text
# Demo

What it does, how to use it, and its limits.
```

## LICENSE_MISSING

**No licence.** Without a licence nobody has permission to use the code.

Severity: low. Counts toward: Transparency (4 points). Precision: very-high.

**Fix:** Add a LICENSE file.

Dangerous:

No `LICENSE`.

Safe:

`LICENSE`:

```text
MIT License
```

## SECURITY_MD_MISSING

**No security policy.** People who find a problem have no private way to report it.

Severity: low. Counts toward: Transparency (3 points). Precision: very-high.

**Fix:** Add a SECURITY.md that says how to report one.

Dangerous:

No `SECURITY.md`.

Safe:

`SECURITY.md`:

```text
# Security

Report a problem through a private security advisory.
```
