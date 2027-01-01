# Change versions in a Blood project

`blood-fixes` moves a Blood project to another version of Blood or of a package, checks the types, runs the tests and only then keeps the change. It runs on your computer, or in a workflow of your repository.

It is a program of its own. It downloads Blood and packages, and it runs your project's code when it runs the tests. `blood-scanner` still does neither.

## On your computer

Get the file for your system from the [releases page](https://github.com/hashgraph-online/blood-scanner/releases). This is the one for macOS:

```sh
gh release download v0.21.0 --repo hashgraph-online/blood-scanner --pattern blood-scanner-fixes-macos-arm64
gh attestation verify blood-scanner-fixes-macos-arm64 --repo hashgraph-online/blood-scanner
install -m 755 blood-scanner-fixes-macos-arm64 ./blood-fixes
```

Then one command looks up the project's locked versions in HOL's list of known problems and moves the affected ones to the nearest release without one:

```sh
./blood-fixes path/to/project
```

| Command | What it does |
| --- | --- |
| `blood-fixes DIR --blood 0.0.30` | Moves to another version of Blood. If the code no longer compiles, it runs Blood's own `blood rewrite` |
| `blood-fixes DIR --package wire=1.3.0` | Moves one package to a release. Can be given several times |
| `blood-fixes DIR --for-others` | Checks that the package compiles when an empty project adds it, and applies the fixed repairs below. If `package.blood` names no version of Blood, give one with `--blood`; it is used and not written down |
| `--dry-run` | Shows the change and writes nothing. The tests do not run |
| `--test "COMMAND"` | Runs your command in place of `blood test`. It is one program and its words, such as `make test`; for anything longer, name a script |
| `--minutes N` | Time limit for the tests, 15 by default |

The project has to be in a Git repository and have a `package.lock`. A project that uses no packages needs no lock file, `--for-others` does without it too, and neither adds one. The work happens in a copy of the files that Git tracks, with your changes, and of new files that Git does not ignore. Your folder changes only at the end, and `git diff` shows how.

Nothing about the project is sent to HOL. The list of known problems is downloaded whole. Your Git hosts see the packages you fetch, as they do with `blood pkg lock`.

## What it changes

Only files that exist: `package.blood`, `workspace.blood`, `package.lock` and `.blood` files. It never adds access for a package. If a version asks for more, it stops and names the access. It never goes back to an earlier Blood.

These are the fixed repairs for `--for-others`:

- Blood refuses a call to an exported function when another project adds the package. The function's body moves to a new function next to it, and your own code calls that one. The exported name stays.

Other causes need a person, and the message says what to do:

- A dependency that is a neighbour folder. Others have only your package, so the neighbour needs a repository or tag of its own.
- A namespace that does not start with the package's name. Build commands can name it too, so it is not renamed for you.

## In a workflow

Copy [`templates/hol-blood-fixes.yml`](templates/hol-blood-fixes.yml) to `.github/workflows/hol-blood-fixes.yml` on your main branch. Each job has only the rights it needs:

| Job | Rights | What it does |
| --- | --- | --- |
| `plan` | `id-token: write` | Asks hol.org whether there is something to change. Does not read your files |
| `change` | `contents: read` | Changes a copy and runs the tests. It has no secrets and cannot write |
| `save` | `contents: write`, `id-token: write` | Compares the change with the plan, saves it on the branch `hol-guard/blood-fix` and sends the result. Runs none of your code |
| `try` | none | For packages that others add, in public repositories: adds the saved commit to an empty project |
| `report` | `id-token: write` | Sends the result of `try` |

`id-token: write` lets a job prove which repository it runs in. It gives no access to your repository. Nothing is ever written to your main branch, and nothing is merged for you. If somebody else has added a commit to `hol-guard/blood-fix`, the branch is left alone.

Set `PROJECT_FOLDER` if the project is in a subfolder, and `TEST_COMMAND` if `blood test` is not your test command, as one program and its words. The command comes only from this file.

### Without HOL

Start the workflow by hand with a plan of your own. Then nothing is sent to hol.org, and you open the pull request from the branch yourself:

```json
{"schema": "blood-fix-plan.v1", "id": "0", "reason": "current", "blood": "0.0.30", "packages": []}
```

### What is sent to hol.org

- From `plan`: the repository, the folder, the commit and the number of the run.
- From `save`: the saved commit or the reason nothing was saved, the old and new versions, the names of the changed files, and up to 20 compiler messages and names of failed tests. No file contents.
- From `report`: whether the saved commit compiled in the empty project, and the compiler's messages if it did not.

The token that goes with each message is made by GitHub for that one message. It names the repository, the branch and who started the run. HOL is a company, and [HOL Guard](https://hol.org/guard) is its product.

## When it stops

It says why in one sentence and changes nothing. If the tests passed before and fail after the change, it names them. If they failed before too, it says so and goes by the type check. A test command of your own does not say which tests failed, so then it cannot tell old failures from new ones. If they take longer than the limit, it stops.
