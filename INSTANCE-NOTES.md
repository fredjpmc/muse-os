# Instance notes

Personal Muse OS instance built from this fork. Times HKT.

## Build log

| Phase | Finished | Build time | Weekly usage after | Notes |
|---|---|---|---|---|
| Phase 1: desktop, Files, upload, Preview, Settings | 2026-12-27 23:48 | ~10 min | 32% (from 30% before build) | Quota 74.99 GiB = half of measured 149.98 GiB runtime filesystem. host:/ unavailable. |
| My uploads + runtime upload limit | 2026-12-27 23:59 | ~10 min | — | Synced copy, not live link; space runtime sandboxed. 48 unique files imported 2026-12-28 00:02. Upload limit setting 1-2048 MiB, default 256 MiB. |
| Duplicate cleanup + permanent delete | 2026-12-28 00:10 | ~4 min | 34% at 00:07 | Four (1) duplicates removed, verified 48 files. |
| Phase 2: Terminal + Editor | 2026-12-28 00:25 | ~14 min | 36% | Monaco + Vim bundled locally, no CDN. rm refuses until Phase 4 Trash. |
| Terminal identity setting | 2026-12-28 00:28 | ~2 min | — | Username/hostname runtime settings, display-only, no permission effect. |

Token percentages are total free-weekly-limit usage including chat and checks, not builder alone. Reset 2026-12-30 10:10 HKT.

## Architecture notes

- Web UI + own backend API actions; no external network/CDN.
- Embedded SQLite (app.db, WAL) via Drizzle for metadata/settings/audit; file bytes in blob store. No MariaDB/MySQL/Postgres.
- Data separate from code: edits replace code, files/settings/layout persist.
- Terminal is an allowlist parser over the virtual workspace, never a shell.

## Planned

- Phase 3 (System + polish) and Phase 4 (Trash, download, ZIP, Markdown, media, registry): only on owner authorization.
- After Phase 4: ask owner to confirm scheduled My uploads sync (hook-style change check, frequency + on/off settings; trial 6-hour then hourly, measure cost, advise).
