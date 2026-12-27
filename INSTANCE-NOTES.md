# Instance notes

Personal Muse OS instance built from this fork. Times HKT.

## Status

- Phases 1-3 complete. Phase 4 not started; only on owner authorization.
- Space is personal, not published/shared. No personal config or secrets in this public fork.

## Build log

| Phase | Finished | Build time | Weekly usage after | Notes |
|---|---|---|---|---|
| Phase 1: desktop, Files, upload, Preview, Settings | 2026-12-27 23:48 | ~10 min | 32% (from 30% before build) | Quota 74.99 GiB = half of measured 149.98 GiB runtime filesystem. host:/ unavailable. |
| My uploads + runtime upload limit | 2026-12-27 23:59 | ~10 min | — | Synced copy, not live link; space runtime sandboxed. 48 unique files imported 2026-12-28 00:02. Upload limit setting 1-2048 MiB, default 256 MiB. Manual Sync now only. |
| Duplicate cleanup + permanent delete | 2026-12-28 00:10 | ~4 min | 34% at 00:07 | Four (1) duplicates removed, verified 48 files. |
| Phase 2: Terminal + Editor | 2026-12-28 00:25 | ~14 min | 36% | Monaco + Vim bundled locally, no CDN. IntelliSense/diagnostics disabled. rm refuses until Phase 4 Trash. Harness 84/84. |
| Terminal identity setting | 2026-12-28 00:28 | ~2 min | — | Username/hostname runtime settings, display-only, no permission effect. |
| Phase 3: System + Recent | 2026-12-28 00:40 | ~6 min | 37% | System app: storage meter/quota basis, breakdown by type, largest files, counts, audit summary, history sparkline, focused-only polling. Files Recent location, shared storage figures in Settings, accessibility pass. CPU/memory/uptime/host honestly unavailable in this runtime. Harness 33/33 + Phase 2 regression 84/84. |

Token percentages are total free-weekly-limit usage including chat and checks, not builder alone. Reset 2026-12-30 10:10 HKT.

## Architecture notes

- Web UI + own backend API actions; no external network/CDN.
- Embedded SQLite (app.db, WAL) via Drizzle for metadata/settings/audit; file bytes in blob store. No MariaDB/MySQL/Postgres.
- Data separate from code: edits replace code, files/settings/layout persist.
- Terminal is an allowlist parser over the virtual workspace (v:/), never a shell. Chaining/pipes/redirection/wildcards/interpreters refused.
- My uploads is a synced copy, not a live link, because the Space runtime is filesystem-sandboxed from upload storage.

## Planned

- Phase 4 (Trash, download, ZIP, Markdown, media, registry): only on owner authorization. Include server-side persistence of Files view-style preference (grid/list, sort, etc.) so it survives reload/device.
- After Phase 4: ask owner to confirm scheduled My uploads sync (hook-style change check so the agent only wakes when new uploads exist, frequency + on/off settings; trial 6-hour then hourly, measure cost, monitor and advise).
