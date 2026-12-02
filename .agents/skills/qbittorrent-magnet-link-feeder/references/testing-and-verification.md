# Testing and verification

Read safe-automation-boundaries.md first. Do not execute real automation in tests, including as a smoke test.

- Tests live under `Source/qBittorrent Magnet Link Feeder.Tests/`. MSTest aggregate 4.5.2, net48, project reference to actual executable project; Friend access via `InternalsVisibleTo("qBittorrent_Magnet_Link_Feeder.Tests")`. Use MSTest 4 assertions (`ThrowsExactly`, `HasCount`, etc.) where applicable, explicit types and English XML docs. Preserve actual assertions and don't weaken expected outcomes to fit a defect.
- `MSTestSettings.vb` enables Parallelize(Scope:=ExecutionScope.MethodLevel). Existing tests use isolated state and unique temp dirs; preserve isolation. Tests touching shared environment, culture or simulated singleton state must restore it and opt out of parallelism where necessary. Never use shared desktop state as a parallel fixture.
- Current counts (source attributes, not executed cases): 58 TestMethod, 92 DataRow. AppGlobalsTests 6/2; MagnetLinkCountTests 13/22; PathHelperTests 23/59; SourceTextFilesTests 9/0; StringNaturalComparerTests 7/9. Recount after changes rather than enforcing fixed counts.
- Cover null/empty handling and exact parameter names, whitespace and duplicate/case semantics, nonmagnet lines, drive/UNC roots, invalid punctuation, path validation order, positive index, natural sort null ordering and sign, exact extension filtering, nonrecursive enumeration and empty results. SourceTextFilesTests initializes a unique temp directory per test and removes it during cleanup; never use actual user's source lists.
- Windows path APIs and StrCmpLogicalW require Windows semantics; net8/Linux source-linked harness cannot certify net48 Windows. The historical conversation reports a successful net48 compile and 37/37 portable cases, with four failures against the old source; Windows-only tests were not run then. Treat these as historical claims, not current measurements.
- Missing coverage: focus failures, wrong HWND/PID, unrelated or already-open dialogs, duplicate dismissal not closing, changing handle sets, stale clipboard, cancellation, input cleanup, literal path delivery, path collisions, native ABI and partial batch reporting. Extract narrow injectable boundaries only as needed; use deterministic fake windows/clock/input/clipboard rather than real SendKeys, BlockInput or waiting five minutes. Test no-action behavior when identity is uncertain. No live transfer is needed.

## Windows verification procedure (when build/test authorized)

Run from repository root in PowerShell 5.1 with VS 2026 or another installed MSBuild supporting slnx, .NET Framework 4.8 developer pack and NuGet. Do not run these commands under a static-only request. Do not run Program.Main. Use actual solution, not a temporary modern substitute.

```powershell
$ErrorActionPreference = 'Stop'
$solution = Join-Path (Get-Location).Path 'Source\qBittorrent Magnet Link Feeder.slnx'
if (-not (Test-Path -LiteralPath $solution -PathType Leaf)) { throw 'Solution not found.' }
& nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
& msbuild $solution /p:Configuration=Release /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([System.IO.Path]::GetTempPath()) ('QbtFeederTests-' + [Guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $results | Out-Null
& dotnet test $solution -c Release --no-build --logger 'trx;LogFileName=results.trx' --results-directory $results
$testExitCode = $LASTEXITCODE
$reports = @(Get-ChildItem -LiteralPath $results -Filter '*.trx' -Recurse -File)
if ($reports.Count -eq 0) { throw 'No TRX report was generated.' }
foreach ($report in $reports) {
    [xml]$trx = Get-Content -LiteralPath $report.FullName -Raw
    $counters = $trx.SelectSingleNode("//*[local-name()='ResultSummary']/*[local-name()='Counters']")
    if ($null -eq $counters -or [int]$counters.total -eq 0) { throw 'No test cases reported.' }
    $counters | Format-List total, executed, passed, failed, error, timeout, aborted, inconclusive, notExecuted
    if ([int]$counters.failed -gt 0 -or [int]$counters.error -gt 0 -or [int]$counters.timeout -gt 0 -or [int]$counters.aborted -gt 0) { throw 'Test report contains failures.' }
}
if ($testExitCode -ne 0) { throw 'Test runner failed.' }
Write-Host "Review test counts and skipped/inconclusive cases in $results"
```

Report actual target, command, exit status, discovered/executed/passed/failed/skipped/inconclusive counts and environment. A build or portable run does not establish live Qt/Win32 behavior. Do not claim unrun tests passed. No pause in CI; interactive use may add a pause outside the script. Live checks require separate authorization and isolated Windows environment as above.
