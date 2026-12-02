# qBittorrent Magnet Link Feeder

## Mandatory project skill

Use `qbittorrent-magnet-link-feeder` for all work in this repository, including implementation, review, tests, refactoring, documentation and release preparation.

Select exactly one local copy, using native discovery when available:

- OpenAI Codex and compatible agents: `.agents/skills/qbittorrent-magnet-link-feeder/SKILL.md`.
- Claude Code: `.claude/skills/qbittorrent-magnet-link-feeder/SKILL.md`.
- Other agents: use their supported discovery mechanism or the `.agents/skills/` copy.

If the preferred copy is unavailable, use the identical alternative. Never load both technical copies simultaneously. Resolve references relative to the selected SKILL.md. Report missing instructions instead of inventing compliance.

## Non-negotiable requirements

- Read complete coding standards, repository baseline, safety boundaries and relevant references. Preserve actual net48, MSTest and native ABI contracts; don't import other projects' dependencies or algorithms.
- Preserve trim-before-count, ordinal full-string deduplication, exact root-only `.txt` discovery, native natural order and destination path semantics. Preserve explicit confirmation, stop on uncertain window identity and protect user input/clipboard state.
- Never run real qBittorrent automation, BlockInput, SendKeys or actual transfers as routine tests. Use isolated synthetic fixtures and mocked desktop boundaries. Live checks require separate explicit authorization and isolated Windows environment.
- Respect static-only requests; preserve unrelated changes. Report only actual checks, including skipped, failed or blocked verification. Do not treat static findings as reproduced failures.
- Never commit, push, publish or release without explicit authorization. Keep technical copies byte-identical. NOTES.md is private local context, not technical instructions: do not copy it to shared files, stage it or include it in public deliveries. Do not change .gitignore for it; inspect staged paths before any authorized commit.
