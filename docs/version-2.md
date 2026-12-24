# What changed in version 2

Version 0.2.0 replaces the report format and the score. The old report is still there with `--schema v1` and will be removed in the next minor release. It behaves exactly as before, including the old baseline file.

## Why scores moved

We scanned the 116 packages in the Blood repository and six public Blood projects with both versions. Of 122 results, 23 kept their grade, 95 went down and 4 went up. Most of the drops, 59, are from A to B.

| Change | Why |
| --- | --- |
| A high finding holds the score at 69 or less | A project could ship a credential and still get an A |
| Six weighted parts replace one long list | Small housekeeping checks used to outweigh serious ones |
| The score is rounded down | 89.6 used to become 90 and an A |
| The highest score is 90 | Release history is worth 10 points and a folder does not show it |
| `TOOLCHAIN_UNPINNED` and `VERSION_MISSING` count for more | They hit all 116 packages in the Blood repository, which share one version. Scan those with `--profile first-party` |
| Findings in test code cost nothing | Test data is not shipped |
| Names in comments and text are not code | They used to count as use of the thing they named |
| Unaudited cryptography costs points even when the README mentions it | A sentence in a README does not change what the code does |
| No score when something important could not be read | An unreadable folder used to give the same result as a clean one |

## New and changed rules

| Rule | Change |
| --- | --- |
| `WORKFLOW_SCRIPT_INJECTION`, `ACTION_INPUT_IN_SCRIPT` | New |
| `BLOOD_STORE_NOT_IGNORED` | Also covers a missing `.gitignore`, which was `GITIGNORE_MISSING` |
| `MANIFEST_MISSING`, `MERGE_CONFLICT_MARKER` | Medium, were high |
| `SHELL_WRAPPER` | No longer reads Markdown, where commands are examples |
| Workflow rules | Read the YAML itself, so quoted values, job permissions, composite actions and `docker://` images are checked |
| `RESOURCE_INVALID` | Uses the same package as the Awesome Blood list, for `blood-resource.json` 1.0.0 and 1.1.0 |

## Changing over

1. **Report readers:** `schema_version` is now `schemaVersion`, and `score` and `grade` are under `decision`. Both can be `null`, so check `decision.gate` first.
2. **Baseline file:** lines like `RULE:path` are no longer accepted. Write one `[[suppress]]` entry for each file, with a reason, an owner and an end date.
3. **Exit codes:** 3 is a partial scan and 4 is a scanner error. Both used to be 0 or 2.
4. **Action:** a limit of 90 or more now needs a perfect result. The default of 80 has not changed.
