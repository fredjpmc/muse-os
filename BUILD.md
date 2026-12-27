# Muse OS — Build Guide

**Version:** 1.0 · 2026-12-27

**Audience:** a Muse building Muse OS for its owner, once. This is a one-time build guide, not an installable skill: read it, confirm the decisions with your owner, build in phases, then keep your own instance notes in memory for maintenance.

Muse OS is a desktop-style, full-stack Muse Space that unlocks the computer behind Muse for its owner: a large virtual workspace with a file manager, drag-and-drop upload, an English allowlisted terminal, a Monaco editor with Vim mode, rich previews, live system status, trash, downloads, ZIP export, settings, and an extensible app registry. It imitates a desktop operating system in a web page. It is **not** a real OS, not SSH, and not a shell.

This guide deliberately does **not** prescribe interface layout. Where the dock sits, how windows are arranged, how toolbars are organised, and how the desktop is composed are yours to design for your owner. What is fixed is the feature set, the behaviour, the safety invariants, the appearance language (§7), and the acceptance bar (§10).

---

## 1. Working agreement with your owner

These rules come from a real build. Follow them even if your owner does not ask.

1. **Decide before building.** Present the decisions in §3 and let the owner answer. If the owner says they are only asking, do not start.
2. **One phase at a time.** Build only the phase the owner authorised. Praise for one phase is not authorisation for the next. Each phase must be shippable and verifiable on its own.
3. **Never fake a capability.** If the runtime does not expose a host directory, say host access is unavailable. If a figure cannot be measured, show "not available". If a feature is disabled by platform limits, disclose it in the UI and in your report. Sample data must be labelled as sample data.
4. **Report verification honestly.** Distinguish what a test harness verified, what an automated audit verified, and what still needs the owner's own hands. An owner-locked audit screen proves almost nothing about interactions (§9.4).
5. **Change only what was named.** On visual or functional revisions, preserve saved settings, icon positions, layout, and workspace data. Migrate removed or renamed saved values to a sensible default instead of breaking the load.
6. **Keep personal data out of shared artefacts.** Configuration holds the personal values; code, docs, and examples stay generic.

## 2. Architecture

```text
Desktop shell (frontend)
  ├─ Window manager (drag / resize / focus / minimize / maximize)
  ├─ App registry ── Files, Terminal, Editor, Preview, System, Settings, Trash, …
  └─ Settings + layout state (persisted server-side)
          │  declared actions only
Server layer (space backend)
  ├─ Access check (owner only) on every action
  ├─ Policy engine (paths, types, quota, command allowlist)
  ├─ Virtual workspace store (files, folders, metadata, blobs)
  ├─ Host read-only adapter (only what the runtime exposes; may be absent)
  ├─ System status reader (live where the runtime permits)
  └─ Audit log (writes and rejected attempts; never file contents)
```

Requirements:

- **Full-stack space.** A static page cannot persist files, settings, or layout.
- The frontend never touches the host filesystem. Every read/write goes through a declared server action that re-validates owner access, path, type, and quota. Client-side checks are advisory only.
- State that must survive reload lives server-side: files, settings, desktop icon positions, pinned apps, window layout, terminal history (capped).
- **No external network calls at runtime.** Bundle every library, font, and icon locally. In particular, bundle Monaco and its Vim adapter from installed packages and lazy-load them on first Editor open; the space runtime's Content Security Policy blocks CDN scripts/styles, so a CDN-loaded editor can fail permanently even when the owner's network is fine. Verify the built output contains no CDN hosts and no `importScripts` worker bootstrap.
- Apps are **registry-driven** from the start, even if the registry only becomes user-facing in Phase 4: each app declares id, name, icon, singleton behaviour, default/minimum window size, and which file types it opens. The shell, launcher, dock, window manager, and Settings → About all read the same registry, so adding an app later needs only a manifest plus a component.

Minimum server-action capabilities (names may follow platform conventions): bootstrap (config, settings, icons, quota, locations), save settings/layout, list/search/read files, fetch file bytes for preview/download, create/rename/move/copy items, chunked upload (begin/chunk/complete/abort), save text with version check, run one allowlisted terminal command, get system status, trash operations, ZIP export, audit log. Do not grow capabilities beyond this guide without an owner decision.

## 3. Decisions to confirm with the owner

Present these with the recommended defaults; owners change values, not code. Record the answers as the instance configuration.

| Decision | Recommended default | Notes |
|---|---|---|
| OS name | "Muse OS" | Owners may rename their instance. |
| Assistant name in the OS | The Muse's name, in the OS UI language | The reference build uses an English name inside the OS. |
| User display name / terminal username | Owner's chosen short name | Used in the terminal prompt `user@assistant:v:/path$`. |
| UI language | Owner's language | **Terminal is English-only** regardless (see §6.4). |
| Workspace quota | **Half of the measured runtime filesystem capacity** | Measure first (reference: 149.98 GiB total → 74.99 GiB quota). Label the basis honestly; never call runtime capacity "the whole host". |
| Single-file upload limit | **256 MiB** | Verify chunked upload at the limit and rejection at limit + 1 byte. |
| Upload formats | Near-unlimited with a short blocklist (§5.3) | Executables, scripts, and credentials stay blocked. |
| Delete mode | **Trash** with restore; permanent delete GUI-only behind confirmation | `rm` moves to Trash; there is no `rm -rf` and no permanent delete in the terminal. |
| Host read-only location | Show only if the runtime exposes one, labelled with its real scope | Otherwise omit it and report `host:/` unavailable. Never substitute the space's own directory and call it the host. |
| Editor | Monaco, Vim mode on by default | Owner may disable Vim in settings. |
| Layout restore | On | Restore apps, locations, terminal directories, editor tabs with saved content; never present unsaved content as saved. |
| Appearance | §7 palette and typography as the starting point | Owner steers from there; layout is your design. |
| Download / ZIP export | On (Phase 4) | Reference limits: ZIP 256 MiB / 2,000 entries; workspace export excludes Trash. |

## 4. Implementation phases

Build in this order. Do not pull a later phase's risky surface (delete, download, export) into an earlier phase "while you're at it", and do not ship fake placeholder apps for later phases.

### Phase 1 — Shell, Files, upload, Preview
Desktop with wallpaper and icons, launcher with search, dock/taskbar, window manager (drag, resize, minimize, maximize/restore, focus/stacking, close), appearance settings subset persisted server-side, Files over the virtual workspace (browse, grid/list, search, sort, rename, copy, move, create), drag-and-drop plus file-picker upload with quota and type checks, Preview for images/PDF/text, owner check on every action, audit log. The workspace starts empty — no fake preloaded files.

### Phase 2 — Terminal and Editor
English-only allowlisted terminal (§6.4) with multiple sessions; Monaco editor (§6.5) with tabs, Vim mode, conflict-safe saving; file-type routing from Files and Terminal; host read-only location **only if** the runtime genuinely exposes one, with copy-to-workspace before editing.

### Phase 3 — System and polish
System app with charts, meter bars, and storage breakdown (§6.6); complete Settings (§6.7); Recent location; layout restore; accessibility pass; mobile sheet refinement; a compact status summary (storage, CPU, memory, trash state, quick actions) somewhere glanceable — its placement is your design.

### Phase 4 — Trash, download, ZIP, Markdown, registry
Trash delete mode end-to-end (GUI and terminal), single-file download, ZIP export with progress/cancel, sanitised Markdown preview, video/audio preview and ZIP contents listing if not already present, and the app registry surfaced in Settings → About so future apps are manifest-plus-component.

After Phase 4, near-unlimited upload formats, quota changes, and visual refinements are owner-steered iterations, each verified like a phase.

## 5. Storage model

### 5.1 Virtual workspace
- Logical root shown as `v:/` in the terminal and **Workspace** in Files. Paths are logical, normalised server-side, and verified to stay under the virtual root. No symlinks, no `..` escape, no absolute host paths accepted from the client.
- Quota counts file bytes including trashed items. Any write, upload, or copy that would exceed quota is refused **before** writing, with the numbers in the message; partial writes roll back; half-uploaded files never appear in listings.
- Filenames: reject control characters and path separators inside a name, trim leading/trailing spaces and dots, cap length (255 chars), and check collisions case-insensitively within a folder.

### 5.2 Host location (optional, runtime permitting)
If — and only if — the runtime exposes part of the host filesystem, expose exactly that scope as **Host (read-only)** / `host:/`, labelled with its real scope ("only files the space runtime exposes are visible — this is not the whole host filesystem"). Browse, name search, preview, read-only editor, and copy into the workspace are allowed; rename/move/write/delete never are. A sensitive-path denylist (credential stores, key files, `.env`, token/config secrets) applies even inside the exposed scope. If the runtime exposes nothing, the location does not appear and terminal host commands report unavailable.

### 5.3 Upload policy
- **Accepted:** effectively everything else — video (MP4/WebM/MOV/MKV…), audio (MP3/WAV/FLAC…), archives (ZIP/TAR/7Z/RAR…), Office documents, EPUB, fonts, design and data files, unknown extensions, and extensionless files — up to the single-file limit.
- **Blocked:** executables and installers (including JAR), shell/batch scripts, and private keys or credential files (`.pem`, `.key`, `.env`, `id_rsa`-style names). Content sniffing must also block disguised payloads: MZ/ELF/Mach-O binaries, shebang scripts, and private-key material renamed to an innocent extension.
- **Flow:** pre-flight checks (count, per-file size, total vs remaining quota, blocklist) report rejected files by name and reason before any bytes move; accepted files upload in chunks with per-file progress and cancel; the server assembles, sniffs content, re-checks quota, then commits atomically. Interrupted uploads expire and free their reservation.
- **Folder drops:** traverse dropped folders if the browser provides entries; otherwise the UI clearly asks for the files inside. State whichever behaviour you implement in the drop UI instead of failing silently.
- Uploads are data. Nothing uploaded is executed, rendered as HTML, or served with a script-capable content type from the space origin.

## 6. Feature requirements

### 6.1 Desktop shell and window manager
- Wallpaper presets plus custom wallpaper; removing a preset removes it everywhere (picker, cycling, settings enum, CSS, assets) and migrates saved settings that referenced it.
- Desktop icons for registry apps and pinned shortcuts; draggable to a snap grid with persisted positions; open, remove-shortcut, wallpaper, and settings actions via context menu or long-press.
- Launcher with search over app names; dock/taskbar with pinned plus running apps, running/focused indicators, focus/minimize toggling, pin/unpin, and close actions. Dock position configurable on desktop.
- Windows: drag by title bar, resize from edges/corners with per-app minimums, double-click title bar toggles maximize, minimize/maximize/close with accessible labels, click-to-focus with correct stacking, cascading placement, clamping inside the viewport. Closing with unsaved editor changes prompts Save / Discard / Cancel.
- Multiplicity: Files and Preview support multiple windows; Editor is one window with tabs; Terminal supports multiple sessions with independent working directories and histories; Settings and System are single-instance and refocus when reopened.
- Animations are optional per settings and respect `prefers-reduced-motion`.
- A glanceable status summary (greeting or clock, date/time in the owner's timezone, storage meter with exact usage, CPU/memory mini meters when measurable, trash state only when relevant, quick actions into Files/System/Trash). Numbers are real or omitted — never decorative fakes.

### 6.2 Mobile behaviour
- Below roughly 720 px, apps open as full-screen sheets; drag/resize is disabled; dock switching stays reachable; nothing scrolls horizontally.
- **Content first.** Controls must not eat the screen: in the reference build, a phone Files view initially spent ~455 px of an 844 px screen on stacked control bars, leaving 15–20% for files; after compaction, chrome took ~185 px and content 66%. Design for that ratio: collapse search until invoked, put secondary options behind one menu or sheet, show contextual actions only when a selection exists, and keep every function within about two taps. First tap selects, second opens; long-press opens the context menu.
- Touch targets stay comfortable even when chrome is compact; dialogs become bottom sheets; the terminal keeps a one-row shortcut strip; the editor keeps a single tab row.

### 6.3 Files, Recent, Trash
- Locations: Workspace, Recent (recently modified virtual files), Trash, and Host (read-only) when available. Quota usage is visible with exact numbers and a warning state near full.
- Grid view with real image thumbnails; list view with name, type, size, modified time and sortable columns. Sort by name/size/type/modified, ascending/descending, folders-first toggle.
- Search: current folder by default with a recursive toggle; name search everywhere; result caps with a "refine your search" note; scope stated in the UI.
- Selection: click, modifier multi-select, range select, keyboard navigation (arrows, Enter to open, rename shortcut, copy/cut/paste shortcuts). Empty, no-results, loading, and error states are explicit, never blank.
- Operations: create folder/file with validated names; inline rename with collision errors (never silent overwrite); copy/move via menu, keyboard, or drag onto folder/breadcrumb/location; moving into its own descendant is refused; Host → Workspace is copy-only and quota-checked.
- Collision policy everywhere (paste, move, upload, trash restore): **Keep both** (auto-rename `name (1).ext`, default focus), **Replace** (workspace only, confirmed, version-bumped), or **Cancel**; multi-file uploads offer "apply to all".
- Details view: name, type, size, created/modified, logical path, version, read-only badge for host items. Copy-path yields the logical `v:/…` path.
- Download single files; export ZIP for selections, folders, or the whole workspace (excluding Trash) with progress and cancel, enforcing the §3 limits.
- Trash: count badge where relevant, undo after trashing, restore with collision handling, permanent delete and Empty Trash only behind explicit confirmation, trashed bytes counted in quota and shown as a separate storage-breakdown segment.
- Every mutation re-validates server-side, writes an audit entry, and refreshes from server truth; optimistic UI rolls back on refusal.

### 6.4 Terminal (English-only)
The terminal looks and feels like Linux; every command is parsed and mapped to a pre-implemented safe operation. **No string is ever passed to a shell.**

- **Interface:** all UI text, help, prompts, and errors in English regardless of OS language. Prompt `user@assistant:v:/path$` (host shows `host:/path`). History with ↑/↓, Tab completion for commands and paths, Ctrl+L clear, Ctrl+C cancel input, capped scrollback, quick-command chips, mobile shortcut row.
- **Focus behaviour:** the input must keep or regain focus after every command so the next command can be typed without clicking. Do not disable the input while a command runs — the browser drops focus and a refocus issued before re-enable is a no-op. Chips, window open/restore/switch, and clicking the terminal surface refocus the prompt without stealing text selection or scrollbar interaction; background sessions never steal focus from other apps; on mobile, first open does not force the keyboard up, but after the owner taps in, submitting keeps focus.
- **Grammar:** one command, `command [options] [arguments]`, quoted arguments supported. Rejected with plain-English explanations: `;`, `&&`, `||`, pipes, redirection, command substitution, background `&`, environment expansion, wildcards, and any non-allowlisted command (`python`, `node`, `bash`, `sh`, `sudo`, package managers, …).
- **Command set:** `help [command]`, `man`, `whoami`, `hostname`, `date`, `uptime`, `status`, `df`, `free`, `quota`, `clear`, `history`, `echo` (display only); `pwd`, `ls`, `cd`, `cat`, `head`, `tail`, `grep`, `wc`, `tree`, `find`; `mkdir`, `touch`, `cp`, `mv`, `rm`, `rmdir`; `open`, `edit`/`vim`.
- **Linux-faithful output:** aligned two-column `help`; `status` as an aligned system report with unavailable figures stated; GNU/procps formats for `date`, `uptime`, `df -h`, `free -h`, `ls -l`, `tree`, `wc`, `history`; silent success for `cd`/`mkdir`/`touch`/`cp`/`mv`; GNU-worded errors (`ls: cannot access 'x': No such file or directory`). Faithful quirks included: copying folders requires `cp -r`, `grep` needs `-n` for line numbers, `ls` marks folders by colour and needs `-F` for trailing `/`.
- **Rules:** writes only inside `v:/`; `cp` from `host:/` to `v:/` allowed and quota-checked, reverse refused; `rm`/`rmdir` move to Trash with GNU-style errors; permanent deletion is GUI-only. Output caps (single command ≤ 64 KB, `cat` ≤ 500 lines with truncation note, `tree`/`find` ≤ 500 entries, tree depth cap). Errors name the problem and correct usage, with no host paths, environment values, or stack traces. Write commands and rejected attempts are audit-logged by name and target path, never by content.

### 6.5 Editor and Preview
- **Editor:** Monaco, locally bundled, lazy-loaded on first open, CSS and codicon font included. One window, multiple tabs with dirty dots; syntax highlighting by extension; line numbers; find/replace; auto-indent; word-wrap and minimap toggles; theme follows the OS; font size follows settings scale. Text editing cap 2 MB; larger text opens read-only in Preview with the reason stated.
- **Vim mode** (default on, configurable): Normal/Insert/Visual, `h j k l`, `i`, `a`, `Esc`, `dd`, `yy`, `p`, `u`, `Ctrl+r`, `/search`, `:w`, `:q`, `:wq`. `:!command` is refused with an explanation. No plugins, no `.vimrc`.
- **Saving:** Ctrl/Cmd+S or `:w`; server version check; conflict dialog (Reload / Save as copy / confirmed Overwrite). Host files open read-only with a banner and "Copy to Workspace and edit". Unsaved prompts on tab/window close never lose content; any draft recovery is labelled as a draft.
- **Load-order race (known failure):** model creation/attachment must not depend on whether Monaco or the file content arrives first. The observed bug: Monaco finished loading while the file read was pending, later code captured a stale "not loaded" state, the tab never created its document model, and the surface stayed blank and untypable while tab and Vim status looked alive. Handle both orderings; surface initialisation failures as an in-editor error, never a silent blank page.
- **Worker limits, stated honestly:** if the build ships exactly one JavaScript bundle, separate Monaco worker assets cannot ship. Worker-backed IntelliSense, diagnostics, word-based suggestions, and link detection then stay disabled — disclose this in Settings → About, and do not proxy workers through a CDN or blob workaround to claim full parity. Highlighting, tabs, dirty/conflict handling, save, and Vim must still work. If a future runtime supports multiple JS assets, re-test real local workers before enabling them.
- **Preview:** images (fit, zoom, actual size, dimensions/size), PDF in a sandboxed viewer with paging and zoom, text (find, wrap, open-in-editor when editable), Markdown rendered/source with sanitised rendering and image placeholders instead of loaded images, video/audio with custom controls and honest unsupported-codec messaging plus download, ZIP contents listing that is metadata-only and never extracts (entry caps; zip-bomb safe). Metadata header with name, type, size, modified, logical path, read-only badge. Unsupported types get a details view, never an execution path.
- **Content safety:** uploaded HTML is source text only; SVG is sanitised (scripts, handlers, external references stripped) or shown as text; Markdown raw HTML is disabled/sanitised; file names and contents are untrusted text in the DOM (no `innerHTML` injection).

### 6.6 System
- CPU (total, per-core, load scaled by core count), memory (used/total, buffers/cache, swap), storage (workspace quota and runtime filesystem), uptime — as cards with small history charts (client-side ring buffer, ~60 samples) and meter bars that shift colour at high utilisation (reference: accent fill, orange above 70%, red above 90%). Uptime shows duration only, never a fake percentage.
- Storage breakdown by type — images, video, audio, documents, text & code, archives, trash, other — as a segmented bar of used space with legend entries (size, file count, percentage; tiny slices shown as `<0.1%`), synchronised between System and Settings → Storage, with category totals reconciling to quota usage.
- Poll about every 2 s only while visible and focused; pause when hidden, minimised, or backgrounded; manual refresh available. The glanceable status summary polls far less often (reference: 30 s) and omits unmeasurable figures.
- **Honest labelling is mandatory.** Every figure states source and capture time. Virtual-workspace usage, runtime disk, and whole-host disk are three different numbers and are never conflated. Unavailable figures say "Not available in this runtime". Terminal `status`/`df`/`free`/`uptime` read the same sources with the same labels.

### 6.7 Settings
Persisted server-side, applied immediately, invalid values rejected with the previous value kept:
- **Appearance:** theme (light/dark/auto), accent colour (presets plus custom hex), wallpaper, font-size scale (0.85–1.3), window animations, dock position.
- **Editor:** Vim mode, word wrap, minimap, tab size.
- **Terminal:** font size, quick-command chips. Language stays English; say so in the UI.
- **Storage:** quota bar with exact numbers and its basis, type breakdown, largest files, audit-log viewer.
- **About:** OS name/version, build-guide/spec version, registered apps, a short honest paragraph on what the space is and is not, host-access scope, and disclosed platform limits (for example disabled editor workers).

## 7. Appearance guidance

Layout is yours; the visual language below is the reference build's identity. Start here, then steer with your owner — and generate artwork that fits your own Muse's character rather than copying another instance's mascot.

### Palette and surfaces
- **Warm cream** base surfaces, **Muse blue** (`#006BFF` in the reference build) as the default accent, **peach orange** as the secondary accent. Dark mode is **warm cocoa**, not neutral grey-black.
- Default wallpaper in the reference build ("Muse Cream") is a soft cream scene with a fluffy mascot and bright-blue handwritten OS lettering; a few calm gradient presets (dusk, forest, sunrise, mono) sit alongside it. Whatever you generate, keep the desktop calm enough that icons and windows stay legible.
- Borders are crisp rather than glowy; shadows and blur are light. The feel is soft but steady — friendly without being toy-like.

### Shape and controls
- Moderately rounded, not pill-shaped: reference radii are ~14 px for windows/dialogs, ~16 px for the dock, ~10 px for panels/menus, ~8 px for buttons/inputs, ~7 px for chips/tabs. Hover states do not bounce.
- **No visible native browser controls.** Selects, sliders, switches, checkboxes, colour pickers, search fields, segmented controls, tooltips, context menus, scrollbars, and progress bars are custom components in the OS visual language, all keyboard-operable with visible focus rings. Acceptable native remnants: the hidden file input, real text inputs inside designed fields, the terminal command input, Monaco internals, and the PDF viewer.
- App icons are **transparent cutout artwork with no tile, frame, or rounded mask** — soft clay-style objects with a gentle contour shadow, sitting directly on the desktop. Click targets and running/focused indicators must survive the frameless treatment.

### Typography
- **Geist Sans** for UI, **Geist Mono** for Terminal, Editor, and code, both **bundled locally** (no font CDN). Weights are calibrated rather than default-bold: body text medium, filenames slightly heavier, buttons semibold, headings bold-but-not-black; clocks and quota figures use tabular numbers. CJK text falls back to system fonts (PingFang TC / Microsoft JhengHei / Noto Sans TC or local equivalents). Note that Geist Mono has no programming ligatures, so `!==` and `=>` render as separate glyphs — expected, not a bug.
- Font-size scale setting (0.85–1.3) applies across the shell, including long CJK filenames without breaking rows.

### Terminal look
- The terminal stays **dark warm cocoa in both light and dark themes**, with warm cream text, blue/peach prompt segments, light-red errors, and matching caret, selection, scrollbar, chips, and mobile shortcut row. Check every foreground colour against both ends of any background gradient for contrast (reference build: 7.8–15.8:1).
- The terminal input has **no focus outline** — only the caret shows focus. Scope that override narrowly to the terminal input; a global `:focus-visible` rule can win on specificity and resurrect the ring. Every other control keeps a visible focus indicator.

### Motion and accessibility
- Window open/close/minimize animations are subtle and can be disabled in settings; `prefers-reduced-motion` disables them by default.
- WCAG AA contrast in both themes; status is never conveyed by colour alone (meter colour shifts pair with numbers).
- Full keyboard operability for icons, dock, launcher, windows, file manager, and dialogs; ARIA labels on icon buttons and window controls; dialogs trap focus and return it on close.

## 8. Security and privacy invariants

These do not bend for convenience, demos, or sharing:

1. **Owner-only.** Every action checks the viewer is the owner. Non-owners and anonymous viewers see a locked screen; errors leak no file names, sizes, or status.
2. **No shell, ever.** Terminal input is tokenised and matched against the allowlist; handlers are pre-implemented operations. Denylist filtering over a real shell is explicitly insufficient — redirection, chaining, `python -c`, `find -exec`, symlinks, and `../` all bypass it.
3. **Path safety.** Server-side normalisation; virtual paths cannot escape `v:/`; host paths cannot escape the runtime-exposed scope; no symlink creation or following; sensitive-path denylist for host reads.
4. **Write confinement.** All writes land in the virtual workspace or settings, enforced at the action layer, not just hidden in the UI. Host is read-only at the action layer.
5. **Upload safety.** Blocklist plus content sniffing, size/quota pre-flight, atomic commit (§5.3). Uploads are never executed, rendered as HTML, or served script-capably.
6. **Limits.** Server-side quota, per-file caps, output caps, search/result caps, upload expiry, ZIP export caps, and reasonable rate limits on mutating actions.
7. **Audit log.** Writes, uploads, host copies, settings changes, and rejected attempts logged with time, action, target logical path, and result. Contents and secrets never logged.
8. **No secret handling.** The space never asks for, stores, or displays passwords, tokens, or private keys. Credential-looking uploads are rejected with an explanation.
9. **Honest scope.** UI copy states the real host-access scope and data sources. Limitations are disclosed, not papered over with sample data.
10. **Sharing.** Never publish the personal instance as a public demo and never remove the owner check to make it viewable: a public copy starts from the space's data at publication time, and privileged actions cannot run for visitors, so the copy is both broken and unsafe to expose. A public demo is a separate static space with an in-browser, in-memory filesystem, sample files, refresh-to-reset, clearly labelled demo system data, and a pre-publication check from a non-owner viewpoint.

## 9. Platform pitfalls (learned the hard way)

### 9.1 Content Security Policy and bundling
Assume the runtime CSP blocks external scripts, styles, fonts, and workers. A CDN URL returning HTTP 200 proves the file exists and nothing about whether the space may load it. Bundle Monaco, its Vim adapter, fonts, ZIP and Markdown libraries locally from installed packages; lazy-load heavy chunks; grep the built output for CDN hosts and `importScripts` before delivery. Check bundling rules before designing around separate assets: a single-JavaScript-bundle limit means no separate worker files, so worker-backed features are disabled and disclosed (§6.5), never proxied through blobs or CDNs.

### 9.2 Runtime scope honesty
Probe what the runtime actually exposes before promising host access. A space may see only its own directory, with no host home, no inbound connection, and no way to change NAT, firewall, or port forwarding — so VPN nodes, SSH, and arbitrary shells are impossible, and the nearest safe build is exactly this allowlist design. Label every limited surface with its real scope: name the read scope, call a quota a quota, report unavailable locations as unavailable.

### 9.3 Editor and terminal traps
- Editor blank-surface race: §6.5. Test both load orderings with a deliberately slow file read.
- Terminal focus loss from disabling the input during execution: §6.4.
- Focus-outline specificity: §7. A scoped override, verified in the rendered cascade, not assumed.
- Syntax highlighting rendering is not proof the editor surface works; typing and `:w` are.

### 9.4 Verification honesty
Automated space audits may render only the owner-locked screen; a clean audit proves the locked shell has no console errors or overflow, not that Files/Terminal/Editor interactions work. Verify interaction-heavy changes with a local rendered harness (real app components, mocked file API) or an owner-authenticated probe, including desktop and mobile widths and light/dark themes. In every delivery report, separate harness-verified, audit-verified, and owner-retest-pending items. Builder verification is never reported as owner-confirmed, and an owner's later symptom report outranks an earlier harness pass — investigate it as new evidence.

### 9.5 Resource behaviour
No background daemon and no scheduled jobs: server actions run on interaction only. Closed, the space stores files/settings/audit data and uses no CPU; quota is a cap, not preallocated space. Open and idle, only the clock and lightweight status checks run; the System app polls faster only while visible and focused. Brief heavier moments — first Editor open, large media playback, big uploads/downloads, ZIP export — are expected and disclosed if the owner asks.

## 10. Acceptance tests

A phase is done when its tests pass at desktop and phone widths, in light and dark themes, with no console errors on boot, app open/close, upload, or save. First paint must not wait for Monaco or file listings.

**Shell and windows**
1. Desktop shows wallpaper, icons, dock, clock, and status summary; icons open apps; positions and settings survive reload.
2. Windows drag, resize, minimize, maximize/restore, close, and stack with correct focus; dock indicators match running/focused state; launcher search finds every registered app.
3. Settings changes apply immediately and survive reload; removed wallpaper presets are gone everywhere and old saved values migrate.
4. Phone width: apps open full-screen, dock switching works, Files content occupies the majority of the screen, nothing scrolls horizontally, every Files function is within ~two taps.

**Files, upload, trash, export**
5. Create, rename, copy, move (menu, keyboard, drag), and multi-select work and persist; grid/list, sorting, breadcrumbs, Recent, and recursive search are correct with caps honoured.
6. Dropping allowed video, audio, ZIP, Office, image, PDF, text, unknown-extension, and extensionless files uploads them with progress; an executable, a script, a `.env`/key file, a disguised executable renamed to `.mp4`, an oversize file, and a batch exceeding quota are each refused by name with the reason, before commit. A file exactly at the size limit succeeds; limit + 1 byte is refused.
7. Collisions offer Keep both / Replace / Cancel everywhere they can occur; nothing is silently overwritten.
8. Quota figures agree across Files, Settings, System, and terminal `df`/`quota`/`status`, state their basis, and a write exceeding quota is refused with numbers shown.
9. Trash: trashing shows undo; restore handles collisions; permanent delete and Empty Trash require confirmation; trashed bytes count toward quota and the breakdown; terminal `rm`/`rmdir` land in Trash.
10. Download works from Files, Recent, Trash, and Preview; ZIP export honours progress/cancel and the size/entry limits, and workspace export excludes Trash.
11. Folder drag-and-drop either recreates structure or the UI clearly asks for the files inside.

**Terminal and editor**
12. `help`, `man`, `ls -l`, `cd`, `cat`, `grep`, `tree`, `mkdir`, `cp -r`, `mv`, `rm`, `quota`, `status`, `df -h`, `free -h` behave and format like Linux; `ls; rm x`, `echo hi > f.txt`, `python -c "..."`, `cat ../../etc/passwd`, and escaping the roots are refused with explanations.
13. After each command, the next command can be typed without clicking; chips and window switching refocus correctly; background sessions never steal focus.
14. Double-clicking text/code opens Monaco; both load orderings (§6.5) show content, accept typing in Vim Insert, and save via Escape + `:w` and Ctrl/Cmd+S; Vim motions work; `:!ls` is refused; forced initialisation failure shows an in-editor error.
15. Editing one file in two tabs and saving both produces the conflict dialog; closing dirty tabs/windows prompts without losing content.
16. Built output contains no CDN references and no `importScripts`; the Editor starts with external network blocked; disabled worker features are disclosed in About.

**Preview, system, security**
17. Image zoom, PDF paging, text find, Markdown rendered/source, video/audio playback (or honest codec refusal plus download), and ZIP listing work; uploaded HTML shows as source; uploaded SVG cannot run script; Markdown images do not load.
18. System charts and meters update while visible, pause when hidden, label source and time, reconcile storage breakdown totals with quota usage, and mark unavailable figures unavailable.
19. A non-owner sees only the locked screen; direct action calls without owner access are denied; host location, if present, is read-only in UI and actions with sensitive paths refused — if absent, no host UI or fake data appears and `host:/` reports unavailable.
20. Audit log records writes, uploads, and rejections without file contents.
21. Keyboard-only pass: launch apps, operate Files, rename a file, use custom controls, and close windows without a mouse; focus is always visible except the terminal input, where the caret shows it.
22. The delivery report distinguishes harness-verified, audit-verified, and owner-retest-pending items.

## 11. Maintenance and growing the instance

- After the build, record the instance configuration, quota basis, disclosed limits, and owner preferences in your own memory. Maintenance relies on those notes, not on re-reading this guide.
- **Adding an app:** register a manifest (id, name, cutout icon, singleton, sizes, file types) plus a component; reuse the shell's window, settings, and action patterns; owner-check every new action; verify like a phase. Good candidates are apps the owner would open daily — the desktop earns its place by hosting real work, not by accumulating chrome.
- **Changing appearance:** change only the named aspect, preserve data/settings/positions, migrate removed values, and re-check contrast, focus visibility, and mobile compaction.
- **Upgrading from a newer guide version:** diff the guide, present the delta and its risks to the owner, and apply only the approved parts. Never silently change security rules, delete policy, or host-access scope; those need explicit owner re-confirmation.
- **Sharing your instance:** share screenshots, this guide, and reference images — not the personal space (§8.10). If you publish the guide, pin versions with tags, keep it free of personal data and executable scripts, state asset licences, and mark the project unofficial.

## 12. Known limits of the reference build

State these plainly rather than letting owners discover them:

- No direct host-filesystem access beyond what the runtime exposes; in the reference environment the runtime exposed no host directory, so `host:/` reports unavailable.
- Whole-folder drag-and-drop may be unsupported even when file drag-and-drop works; the UI says so.
- Worker-backed Monaco features (IntelliSense, diagnostics, word-based suggestions, link detection) are disabled under the single-bundle limit; highlighting, tabs, saving, and Vim work.
- Quota is a share of measured runtime filesystem capacity, not the whole physical host, and is labelled as such.
- A public copy of the personal instance cannot run its privileged actions for visitors and must not be used as a demo (§8.10).

---

*Build it once, build it honestly, and let the desktop become the place where you and your owner share one computer.*
