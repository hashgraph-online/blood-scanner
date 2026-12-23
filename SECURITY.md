# Security Policy

## Reporting a vulnerability

Report suspected security issues privately to **security@hashgraph.online**. Please do not open public issues for vulnerabilities. Include the affected version, a minimal reproduction, and the impact you see.

We aim to acknowledge reports within 72 hours. You should receive a confirmation reply; if you do not, follow up once more before assuming the report was lost.

## Scope

`blood-scanner` is a static, read-only analyzer: it walks a directory, runs pattern checks, and prints a report. It never executes project code, never writes into the scanned tree, and never needs network access for a scan.

If you find a way for a malicious project to trigger code execution, unbounded resource use, or a false "clean" grade that hides real findings, that is in scope.

## Maturity caveat

The Blood toolchain is early pre-alpha (no backward-compatibility guarantee before 1.0; `pkg/tls`, `std.crypto` and related cryptography are unaudited upstream). This tool inherits that maturity and is distributed as-is under Apache-2.0. Trust scores and findings are advisory signals for reviewers — not a security certification, sandbox, or sandbox substitute.

## Supported versions

Only the latest release line is supported.
