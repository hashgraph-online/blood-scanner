# Add the scan to your project

This runs the scanner on every pull request in your own repository. It reads your files and never runs them. It needs no secret and only read access to the repository.

1. Copy [`templates/blood-scan.yml`](templates/blood-scan.yml) to `.github/workflows/blood-scan.yml` in your repository.
2. If your default branch is not `main`, change `branches: [main]`.
3. If your package is in a subfolder, change `plugin_dir: .` to that folder.
4. Commit the file and open the workflow run. Its summary page shows the report.

The step fails when a finding is high or critical, or when the scan could not read every file. The score does not fail it, because `min_score` is `0`. Once you have seen a few results you can raise it. To only get reports, remove both lines: the step then passes whatever it finds.

## When a finding is wrong or accepted

- If the check is wrong, [report it](https://github.com/hashgraph-online/blood-scanner/issues/new?template=wrong-finding.yml).
- If the check is right and you accept the result, list it in a baseline file and set `baseline` to its path. The step then passes, and the finding still counts in the score.

## See the result on the pull request

Add two lines under `with:`, and `pull-requests: write` under `permissions:`:

```yaml
          compare_with_base: true
          pr_comment: true
```

The first lists powers and native code that the pull request adds. The second keeps one short comment with the result up to date. Pull requests from forks are scanned but get no comment.

## Stay current

The long number after `@` pins one released scanner. Your result changes only when your code or that number changes. Each release updates the number in the [Action example](../README.md#github-action), so copy that line to move to the newest one.

## See it on HOL

Projects in [Awesome Blood](https://github.com/hashgraph-online/awesome-blood) are scanned each night. Their results are on [hol.org](https://hol.org/blood-lang?utm_source=github&utm_medium=docs&utm_campaign=blood&utm_content=scanner_guide), with a badge for your README. That scan is separate from the one in your repository.

You can also send your own result. Add `report_to_hol: true` under `with:`, and `id-token: write` under `permissions:`. It then shows on the same page as "Reported by the project", next to the nightly one. [What is sent](../README.md#send-your-result-to-hol).
