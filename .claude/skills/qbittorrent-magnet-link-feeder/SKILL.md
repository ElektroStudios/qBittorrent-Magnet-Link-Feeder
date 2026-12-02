---
name: qbittorrent-magnet-link-feeder
description: Maintain, review, test, refactor and document qBittorrent Magnet Link Feeder, a VB.NET net48 Windows console automation utility. Apply to magnet counting, source discovery, path normalization, Qt dialog lifecycle, Win32 interop, input and clipboard safety, MSTest and release work.
---

# qBittorrent Magnet Link Feeder

Use this skill for all work in this repository. Read the actual current source and all references required for the task; do not claim compliance with unread files. Explicit user instructions and more specific project contracts override general coding defaults, subject to safe execution boundaries.

## Required reading

Always read [coding standards](references/coding-standards.md), [repository baseline](references/repository-and-standards.md), [safety boundaries](references/safe-automation-boundaries.md), and [historical regressions](references/lessons-and-regressions.md) in full.

Read the following before touching the corresponding area (read all for cross-cutting work):

- [Magnet count and source discovery](references/magnet-count-and-source-files.md)
- [Path semantics](references/paths-and-download-destinations.md)
- [Dialog lifecycle and native interop](references/dialog-lifecycle-and-interop.md)
- [CLI and console](references/cli-and-console.md)
- [Testing and verification](references/testing-and-verification.md) for all implementation/review/test tasks
- [Delivery and release](references/delivery-and-release.md) before producing any changes

## Workflow

1. Inspect actual project configuration, callers, existing tests and user changes. Reconcile history against current code; distinguish existing contracts from suspected defects.
2. Keep pure logic independent of desktop interaction. Protect exact counting, root-only discovery, natural order, normalized path semantics and explicit user confirmation. Never send input to an uncertain target or run real automation during ordinary tests.
3. Make scoped fixes, preserve public contracts and documentation, use actual net48 APIs and MSTest 4.5.2. Add independent regression fixtures and isolate native/desktop side effects. Preserve English diagnostics and English/Spanish duplicate-title support.
4. Verify only what is authorized and available; never run build/restore/tests for a static-only request. State actual results and blockers. Do not represent a portable harness as Windows verification.
5. Deliver exact paths, explain behavioral changes, risks, tests and limitations. No automatic commits, pushes or releases. No private note content in technical outputs.
