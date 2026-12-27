# Instance notes

Personal Muse OS instance built from this fork. Times HKT.

## Status

- Phases 1-4 complete.
- Space is personal, not published/shared.
- No personal config or secrets in this public fork.

## Build log

| Phase | Finished | Time | Usage |
|---|---|---:|---:|
| 1 Desktop / Files | 2026-12-27 23:48 | ~10m | 32% |
| My uploads | 2026-12-27 23:59 | ~10m | - |
| Duplicate cleanup | 2026-12-28 00:10 | ~4m | 34% |
| 2 Terminal / Editor | 2026-12-28 00:25 | ~14m | 36% |
| Terminal identity | 2026-12-28 00:28 | ~2m | - |
| 3 System / Recent | 2026-12-28 00:40 | ~6m | 37% |
| 4 Trash / ZIP / media | 2026-12-28 01:10 | ~10m | 40% |

Usage = total free-weekly-limit usage after, including chat/checks,
not builder alone. Phase 1 started at 30%. Duplicate cleanup usage
was read at 00:07. Reset 2026-12-30 10:10 HKT.

### Build notes

- **Phase 1:** quota 74.99 GiB, half of measured 149.98 GiB runtime
  filesystem. `host:/` unavailable.
- **My uploads:** synced copy, not live link; Space runtime is
  sandboxed. 48 unique files imported 2026-12-28 00:02.
  Upload limit setting 1-2048 MiB, default 256 MiB.
  Manual Sync now only.
- **Duplicate cleanup:** four `(1)` duplicates removed,
  verified 48 files. Permanent delete added.
- **Phase 2:** Monaco + Vim bundled locally, no CDN.
  IntelliSense/diagnostics disabled. `rm` refuses until Phase 4.
  Harness 84/84.
- **Terminal identity:** username/hostname runtime settings,
  display-only, no permission effect.
- **Phase 3:** System storage meter/quota basis, breakdown by type,
  largest files, counts, audit summary, history sparkline,
  focused-only polling. Files Recent, shared Settings storage
  figures, accessibility pass. CPU/memory/uptime/host honestly
  unavailable. Harness 33/33 + Phase 2 regression 84/84.
- **Phase 4:** Trash end-to-end (Files and terminal `rm`/`rmdir`
  move to Trash with Undo; restore, permanent delete, Empty Trash),
  single-file download, ZIP export (selections/folders/workspace,
  Trash excluded, 256 MiB / 2,000-entry limits), ZIP contents
  listing without extraction, sanitised Markdown preview,
  video/audio preview, app registry in Settings, and Files view
  preferences remembered server-side. Harness 74/74 + client 15/15.
  HTML/SVG stay source-only.

## Architecture notes

- Web UI + own backend API actions; no external network/CDN.
- Embedded SQLite (`app.db`, WAL) via Drizzle for
  metadata/settings/audit; file bytes in blob store.
  No MariaDB/MySQL/Postgres.
- Data separate from code: edits replace code,
  files/settings/layout persist.
- Terminal is an allowlist parser over `v:/`, never a shell.
  Chaining/pipes/redirection/wildcards/interpreters refused.
- My uploads is a synced copy because the Space runtime is
  filesystem-sandboxed from upload storage.
- Daily upstream check: original repo issues/commits, linked
  discussion, and dependency-tree security advisories;
  important items only.

## Planned

- Ask owner to confirm scheduled My uploads sync.
  Hook-style change check, frequency + on/off settings.
  Trial 6-hour, then hourly; measure cost, monitor, advise.
