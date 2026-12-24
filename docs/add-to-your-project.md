# Add the scan to your project

This runs the scanner on every pull request in your own repository. It reads your files and never runs them. It needs no secret and only read access to the repository.

1. Copy [`templates/blood-scan.yml`](templates/blood-scan.yml) to `.github/workflows/blood-scan.yml` in your repository.
2. If your default branch is not `main`, change `branches: [main]`.
3. If your package is in a subfolder, change `plugin_dir: .` to that folder.
4. Commit the file and open the workflow run. Its summary page shows the report.

The step fails when a finding is high or critical, or when the scan could not read every file. The score does not fail it, because `min_score` is `0`. Once you have seen a few results you can raise it.

## When a finding is wrong or accepted

- If the check is wrong, [report it](https://github.com/hashgraph-online/blood-scanner/issues/new?template=wrong-finding.yml).
- If the check is right and you accept the result, list it in a baseline file and set `baseline` to its path. The step then passes, and the finding still counts in the score.

## Stay current

The long number after `@` pins one released scanner. Your result changes only when your code or that number changes. Take a newer number from the [Action example](../README.md#github-action) or the [tags](https://github.com/hashgraph-online/blood-scanner/tags) that start with `action-v`.

## See it on HOL

Projects in [Awesome Blood](https://github.com/hashgraph-online/awesome-blood) are scanned each night. Their results are on [hol.org](https://hol.org/registry/blood-lang), with a badge for your README. That scan is separate from the one in your repository.

You can also send your own result. Add `report_to_hol: true` under `with:`, and `id-token: write` under `permissions:`. It then shows on the same page as "Reported by the project", next to the nightly one. [What is sent](../README.md#send-your-result-to-hol).
