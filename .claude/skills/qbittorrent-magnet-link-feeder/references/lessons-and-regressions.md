# Historical evidence and review backlog

## Verified historical corrections to preserve

The supplied 93-line design conversation concerns this repository throughout. Its first-stage tests and bug fixes correspond to commit `97a74ef2646877ce2b29fe0f0079403e343a1297`; changelog v1.1 and current source corroborate the fixes. Do not import contracts from the companion BT4G scraper or unrelated DevCase applications.

- Whitespace variants of a magnet previously counted multiple times or were missed, leading to a five-minute wait for dialogs that did not appear. Preserve trim-before-count, case-sensitive full-string deduplication and case-insensitive scheme recognition.
- Drive root produced a doubled separator; preserve root and add separator only when needed. Preserve surrounding whitespace/CRLF handling, and replacement of quote/pipe/angle brackets before root detection on net48.
- `*.txt` matched `.txt2`/`.txtold` or short names; keep exact extension filter. Preserve root-only scanning and array indexing instead of repeatedly enumerating SortedSet.
- Empty normalized destination/name must fail with meaningful exceptions. Preserve one-based dialog index. Keep corrected MAGNET_LINK_PREFIX spelling, corrected start prompt, English output and repository URL added by `e823a4605c737e1c27002a273a0d822013c25f86`.
- Historical AppVeyor artifact exclusion was implemented; current `d8d627ed779d6ff076187f52376078eaf4281a15` uses generic exclusions for Tests and *.Tests. Do not revert to old pipeline based on historical prose.

## Static audit candidates, not reproduced runtime defects

These findings do not authorize unrelated edits. Verify a scoped change with regression tests before claiming a fix.

| Priority | Evidence in current code | Risk and required review |
|---|---|---|
| High | ForceWindowToForeground exits immediately after SetForegroundWindow, ignoring success and actual foreground. | Focus can be wrong. Require verified target identity and foreground; stop on ambiguity rather than send keys. |
| High | BlockInput return ignored; helper-level Environment.Exit may bypass Finally. | Input state not reliably accounted for; centralize terminal cleanup, verify native results, do not rely on process teardown or OS escape. |
| High | ProcessTextFile selects first matching process and fallback FindWindow uses class only. | Wrong process/window when multiple Qt apps or qBittorrent instances exist; fail closed and verify PID. Dispose all Process objects. |
| High | GetTargetDialogs matches PID/class and non-main title prefix, with truncated title buffer and no visibility test; no pre-batch baseline. | Existing settings, duplicate or unrelated dialogs may be included. WaitForDialogs snapshots before dismissing duplicates and accepts >= expected count; can miscount stale dialogs. Verify exact current-batch identity and actual completion. |
| High | HandleAlreadyPresentDialogs sends Enter outside protected input wrapper, increments count without confirming dismissal. | Repeated dismissal/count adjustment or unintended confirmation; use fake dialogs to test unknown, persistent and disappearing windows. Never accept arbitrary prompts. |
| High | AutomateDialog uses any nonblank clipboard text; no freshness validation and raw targetPath passed to SendKeys. | Stale data or key syntax rather than literal path. Scope clipboard ownership, verify intended field, preserve exact literal data, test with fake sink. |
| High | Caps Lock disabled and clipboard overwritten without restoration. | Alters user state, including failure paths. Design scoped state ownership and restore only owned state without clobbering subsequent user changes. |
| High | NormalizeBaseDirPath accepts relative paths, retains roots and does not check all illegal components; normalized names/indices can collide. | Wrong or reused destination. Validate path identity and collisions, avoid overwrites, do not change helper compatibility silently. |
| High | keybd_event dwExtraInfo declared Integer, native type ULONG_PTR. | ABI mismatch in 64-bit declarations; audit against official SDK and use correct pointer width, no actual input simulation required. |
| Medium | WaitForDialogs timeout excludes time spent in per-handle WM_NULL timeout calls; ignores returns, lastStable not cleared on every unstable observation. | Nominal five-minute limit not strict; stale candidate sets. Use one bounded deadline and test changing sets with fake clock. |
| Medium | ProcessDialogs re-enumerates, tracks only HWND values and assumes iteration count is stable. | Handle reuse, order changes, unexpected dialogs, incorrect mapping. Don't claim source-link order or success without checking. |
| Medium | CountMagnetLinks tests prefix rather than valid URI; no proof malformed or nonmagnet URLs won't affect dialog count. | Limit documented compatibility to tested input and validate failure cases safely. |
| Medium | qBittorrent version-specific Qt class; only two duplicate titles. | Version/localization drift. Keep current baseline, validate any new support explicitly. |
| Medium | No cancellation mechanism for entire confirmed batch; Ctrl+Alt+Del only releases OS input block. | Unexpected continued actions after interruption. Design explicit stop/cleanup and partial-result reporting, never suppress emergency escape. |
| Medium | App manifest uiAccess=true but no signing/installation proof in source; Release Prefer32Bit unspecified. | Launch/architecture assumptions require actual build/manifest and supported installation verification; no security-policy bypass. |
| Low | ExitWithMessage remarks imply unconditional pause, but only DEBUG pauses; empty-file skip counted as successful batch. | Documentation/diagnostic drift; distinguish skipped work and actual outcomes. |
