# Muse OS — Specification

**Version:** 1.0

**Date:** 2026-12-27

**Status:** Complete specification for a full Muse OS instance, incorporating the reference build's four implementation phases and subsequent refinements. `BUILD.md` describes how to build it; this document defines what a conforming instance must do.

> Muse OS is a full-stack Muse Space that imitates a desktop operating system in a web page and unlocks the computer behind Muse for its owner: a large virtual workspace, file manager, drag-and-drop upload, English allowlisted terminal, Monaco editor with Vim mode, rich previews, live system status, trash, downloads, ZIP export, settings, and an extensible app registry — all behind the owner's access check. It is not a real operating system, not SSH, and not a shell.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are normative. Interface layout is deliberately unspecified: implementers design composition and arrangement for their owner, while behaviour, safety, appearance language (§11), and acceptance (§15) are fixed by this specification.

---

## 1. Purpose and scope

### 1.1 Purpose
Every Muse runs on a real machine whose storage and resource use are normally invisible and inaccessible to the owner. Muse OS provides the missing interface to that machine: usable file storage, direct file operations, editing, previewing, a familiar terminal, and honest visibility into CPU, memory, storage, and uptime.

### 1.2 In scope
- Desktop shell: wallpaper, icons, launcher, dock/taskbar, clock, glanceable status summary.
- Window manager: drag, resize, minimize, maximize/restore, focus/stacking, close, layout restore.
- Virtual workspace with a large quota; Files, Recent, and Trash locations; optional runtime-exposed host read-only location.
- Near-unlimited upload formats with a short blocklist and content sniffing; chunked transfer with progress/cancel.
- Single-file download and ZIP export.
- English-only allowlisted terminal with Linux-faithful output.
- Monaco editor with tabs, Vim mode, and conflict-safe saving.
- Preview for images, PDF, text, Markdown, video, audio, and ZIP contents.
- System status with history charts, meter bars, and storage breakdown by file type.
- Settings persisted server-side; registry-driven apps; desktop and mobile support.

### 1.3 Out of scope
- SSH, real shells, arbitrary program execution, software installation, system/network/firewall/VPN changes.
- Writing outside the virtual workspace and settings; reading credentials or sensitive host files.
- Executing uploaded content in any form.
- Multi-user collaboration and public access to a personal instance. Owner-only is mandatory (§12).
- Archive extraction (ZIP contents may be listed, never extracted) and ZIP import.

## 2. Configuration

All personalisation lives in one configuration object. Code, documentation, and examples MUST NOT contain a specific owner's names, paths, accounts, or data.

```json
{
  "osName": "Muse OS",
  "assistantName": "{{assistantName}}",
  "userDisplayName": "{{userDisplayName}}",
  "terminalUsername": "{{terminalUsername}}",
  "locale": "{{locale}}",
  "terminalLocale": "en",
  "workspaceQuotaBasis": "half-of-runtime-filesystem",
  "workspaceQuotaBytes": null,
  "maxUploadFileMiB": 256,
  "maxTextEditMiB": 2,
  "hostReadOnlyMount": "auto",
  "deleteMode": "trash",
  "zipExportMaxMiB": 256,
  "zipExportMaxEntries": 2000,
  "theme": "auto",
  "accentColor": "#006BFF",
  "wallpaper": "preset:muse-cream",
  "fontScale": 1.0,
  "windowAnimations": true,
  "editorVimMode": true,
  "dockPosition": "bottom",
  "layoutRestore": true,
  "pinnedApps": ["files", "terminal", "editor", "preview", "system", "trash", "settings"]
}
```

Rules:
- `terminalLocale` MUST be English in v1.0 regardless of `locale`: terminal UI text, help, and errors are English.
- `workspaceQuotaBytes` is derived at build time by measuring the runtime filesystem and taking half, unless the owner chooses another value. The measured total, the quota, and the basis MUST be recorded and displayed honestly; runtime capacity MUST NOT be described as whole-host capacity.
- `hostReadOnlyMount: "auto"` means: expose a host location only if the runtime genuinely exposes one (§5.3); otherwise omit it. It MUST NOT be faked.
- `deleteMode` MUST be `"trash"` for a complete v1.0 instance. Permanent deletion exists only in the GUI behind confirmation (§7.6); there is no permanent-delete terminal command.
- Quota, size, and type limits MUST be enforced server-side. Client checks are advisory.
- Settings chosen by the owner at runtime (§10) override appearance/editor/terminal defaults and persist server-side; structural values (quota basis, delete mode, limits) change only through an owner-confirmed configuration change.

## 3. Architecture

```text
Desktop shell (frontend)
  ├─ Window manager
  ├─ App registry ── Files, Terminal, Editor, Preview, System, Trash, Settings, …
  └─ Settings + layout state (persisted server-side)
          │  declared actions only
Server layer (space backend)
  ├─ Owner access check on every action
  ├─ Policy engine (paths, types, quota, command allowlist)
  ├─ Virtual workspace store (items, blobs, versions, trash state)
  ├─ Upload sessions (chunked, expiring, atomic commit)
  ├─ Host read-only adapter (only what the runtime exposes; may be absent)
  ├─ System status reader (live where the runtime permits)
  └─ Audit log (writes and rejected attempts; never contents)
```

- The instance MUST be a full-stack space; a static page cannot persist files, settings, or layout.
- The frontend MUST NOT access the host filesystem directly. Every read/write goes through a declared server action that re-validates owner access, path, type, and quota.
- Reload-surviving state MUST be server-side: files, trash, settings, icon positions, pinned apps, window layout, terminal history (capped).
- The instance MUST make no external network calls at runtime. All libraries, fonts, and artwork MUST be bundled locally. Monaco and its Vim adapter MUST be bundled from installed packages and lazy-loaded on first Editor open; CDN loading is prohibited because the space runtime's Content Security Policy blocks external script/style connections. Built output MUST contain no CDN hosts and no `importScripts` worker bootstrap.
- Frontend framework is the implementer's choice; behaviour MUST match this specification, not framework defaults.

### 3.1 Server-action capabilities
Action names MAY follow platform conventions, but a complete instance MUST provide: bootstrap (config, settings, icons, quota, locations, trash count), save settings/layout, list files, search files, read file/metadata, fetch file bytes (preview/download), create folder/file, rename/move/copy items, trash/restore/permanent-delete/empty-trash, chunked upload (begin/chunk/complete/abort), save text with version check, run one allowlisted terminal command, get system status, export ZIP, and read the audit log. Capabilities MUST NOT grow beyond this specification without an owner decision recorded in configuration.

### 3.2 App registry
Apps MUST be declared, not hard-coded into the shell. Each manifest declares at least: `id`, `name`, `icon`, `singleton`, default and minimum window sizes, and `opensFileTypes`. The shell, launcher, dock, window manager, file-type routing, and Settings → About MUST all read the same registry. Adding an app MUST require only a manifest plus a component. Built-in apps in v1.0: **Files, Terminal, Editor, Preview, System, Trash, Settings**.

## 4. Data model

Conceptual records (storage technology is the implementer's choice):

- `items`: id, parent_id, name, kind (`file`|`folder`), mime, size, version, created_at, updated_at, trashed_at (nullable), original_parent_id (for restore).
- `blobs`: item_id, content. Text may be stored as text; binary as blob/base64 per platform limits.
- `settings`: key, JSON value.
- `layout`: window/app state sufficient for §6.4 restore.
- `uploads`: id, target folder, name, declared size, received bytes, state, expiry.
- `audit_log`: id, timestamp, action, target logical path, result. Contents and secrets MUST NOT be logged.

Paths are logical. The workspace root is `v:/`; the optional host root is `host:/`. Every path MUST be normalised server-side and verified to remain under its root. Symlinks MUST NOT be created or followed. Absolute host paths from the client MUST be rejected.

## 5. Storage

### 5.1 Virtual workspace and quota
- Quota counts file bytes, including trashed items. Folder metadata MAY be counted only with a stated allowance.
- Usage, quota, and basis MUST be visible in Files, Settings → Storage, System, and terminal `df`/`quota`/`status`, and all four MUST agree.
- Any write, upload, copy, or restore that would exceed quota MUST be refused before writing, with the numbers in the message. Partial writes MUST roll back. A half-uploaded file MUST never appear in listings.
- A warning state SHOULD appear at or above 90% usage.

### 5.2 Names and collisions
- Filenames MUST reject control characters and path separators inside a name, trim leading/trailing spaces and dots, and cap length at 255 characters. Collision checks within a folder MUST be case-insensitive.
- When a target name exists (create, rename, paste, move, upload, restore), the owner MUST be offered **Keep both** (auto-rename `name (1).ext`; default focus), **Replace** (workspace only, explicit confirmation, version bump), or **Cancel**. Silent overwrite is prohibited. Multi-file operations SHOULD offer "apply to all".

### 5.3 Host read-only location
- If and only if the runtime exposes part of the host filesystem, that exact scope MAY be exposed as **Host (read-only)** / `host:/`, labelled with its real scope, including a statement that it is not the whole host filesystem.
- Permitted: browse, name search, preview, read-only editor, copy into the workspace (quota-checked). Prohibited at the action layer, not merely hidden in UI: rename, move, write, delete, and copy from workspace to host.
- A sensitive-path denylist MUST apply inside the exposed scope: credential stores, key files, `.env`, and token/config secrets are hidden or refused with a plain explanation.
- If the runtime exposes nothing, the location MUST NOT appear, terminal host commands MUST report unavailable, and the space's own directory MUST NOT be substituted and presented as the host.

### 5.4 Upload policy
- Accepted formats are near-unlimited: video, audio, archives, Office documents, e-books, fonts, design/data files, unknown extensions, and extensionless files, up to `maxUploadFileMiB` (default 256 MiB).
- The following MUST be blocked by name/extension **and** content sniffing: executables and installers (including JAR), shell/batch scripts, and private keys or credential files (for example `.pem`, `.key`, `.env`, `id_rsa`-style names). Sniffing MUST catch MZ/ELF/Mach-O binaries, shebang scripts, and private-key material disguised under innocent extensions.
- Pre-flight checks (count, per-file size, total vs remaining quota, blocklist) MUST report rejected files by name and reason before transfer; accepted files proceed.
- Transfer MUST be chunked with per-file progress and cancel. The server assembles, sniffs content, re-checks quota, and commits atomically. Interrupted uploads expire and free reservations.
- Drag-and-drop onto the Files window, a folder, or a breadcrumb uploads to that target, with a drop overlay naming the target and quota headroom. A file-picker equivalent MUST exist; clipboard paste MAY be supported where the browser allows.
- Folder drops MUST either recreate folder structure or clearly ask for the files inside, stated in the drop UI. Silent failure is prohibited.
- Uploaded content is data: it MUST NOT be executed, rendered as HTML, or served with a script-capable content type from the space origin.

## 6. Desktop shell and windows

Layout is unspecified; the following behaviour is required.

### 6.1 Desktop, launcher, dock
- Wallpaper presets plus custom wallpaper. Removing a preset MUST remove it from picker, cycling, settings values, styles, and bundled assets, and MUST migrate saved settings referencing it to the current default.
- Desktop icons for registry apps and pinned shortcuts; draggable to a snap grid; positions persist; context actions include open, remove shortcut (shortcuts only), change wallpaper, and settings. An empty desktop MUST still offer at least Files, Terminal, and Settings.
- Launcher with search over app names; Escape closes it.
- Dock/taskbar shows pinned and running apps with distinct running and focused indicators; activating a running app focuses it, activating the focused app minimizes it; context actions include open, pin/unpin, and close where supported. Dock position is configurable on desktop; mobile uses the bottom.
- A clock in the owner's timezone and a glanceable status summary MUST exist: storage meter with exact usage, runtime CPU/memory mini meters when measurable (omitted when not), trash state only when relevant, and quick actions into Files/System/Trash. Displayed numbers MUST be real or omitted.

### 6.2 Window manager
- Each window has an id, app id, title, position, size, stacking order, and state (`normal`|`minimized`|`maximized`), plus app state.
- Drag by title bar; resize from edges/corners with per-app minimums; double-click title bar toggles maximize; minimize/maximize/close controls carry accessible labels; clicking raises and focuses; new windows cascade so title bars remain visible; windows clamp inside the viewport on open, drag, resize, and viewport resize.
- Closing a window or tab with unsaved editor changes MUST prompt Save / Discard / Cancel without losing content.
- Multiplicity: Files and Preview support multiple windows; Editor uses one window with tabs; Terminal supports multiple sessions with independent working directories and histories; Settings and System are single-instance and refocus when reopened.
- Animations MUST be optional in settings and MUST respect `prefers-reduced-motion`.

### 6.3 Mobile
- Below approximately 720 px, apps open as full-screen sheets with a close/back affordance; drag/resize is disabled; dock switching remains reachable; no horizontal page scroll at any size; the desktop itself never scrolls.
- Content MUST receive the majority of the screen. Controls collapse, secondary options move behind one menu or sheet, contextual actions appear only with a selection, and every function remains within approximately two taps. First tap selects, second opens; long-press opens the context menu. Touch targets remain comfortable; dialogs become bottom sheets.

### 6.4 Layout restore
When enabled, reload MUST restore open apps, window geometry/state, Files location, Terminal working directories, and Editor tabs reopened with saved content. Unsaved content MUST NOT be presented as saved; any draft recovery MUST be labelled as a draft. Restore MUST be disableable in settings.

## 7. Files, Recent, and Trash

### 7.1 Locations and browsing
- Locations: **Workspace** (`v:/`), **Recent** (recently modified virtual files), **Trash**, and **Host (read-only)** when available (§5.3). Quota usage is visible with exact numbers.
- Breadcrumb navigation with clickable segments that are also drop targets; back/forward/up navigation; search; grid/list toggle; sort menu; create folder/file; upload.
- Grid view shows real image thumbnails, name, and size. List view shows name, type, size, and modified time with sortable columns. Sorting covers name, size, type, and modified time in both directions, with a folders-first toggle defaulting on.
- Search defaults to the current folder with a recursive toggle; name search works in every location; the scope is stated in the UI; results are capped with a "refine your search" note. Content search, if offered, is limited to virtual text files under the text cap.
- Selection supports click, modifier multi-select, range select, and keyboard operation (arrows move, Enter opens, rename and copy/cut/paste shortcuts). Empty-folder, no-results, loading, and error states MUST be explicit, never blank.
- A status summary shows item count, selected count/size, and quota.

### 7.2 Operations
- Create folder and text file with validated names (§5.2).
- Inline rename with collision handling; copy/cut/paste and move via menu, keyboard, or drag onto folder/breadcrumb/location. Moving an item into its own descendant MUST be refused. Host → Workspace is copy-only.
- Context actions include Open, Open with (Editor/Preview where applicable), Rename, Copy, Cut, Paste, Copy path (logical `v:/…`), Details, Download, Export ZIP, and Move to Trash. Delete actions MUST be labelled as trash operations, never as immediate permanent deletion.
- Details show name, type, size, created/modified times, logical path, version, and a read-only badge for host items.
- Every mutation re-validates server-side, writes an audit entry, and refreshes from server truth; optimistic UI MUST roll back on refusal.

### 7.3 File-type routing
Opening an item routes by registry `opensFileTypes`: folders to Files; text/code to Editor; images, PDF, Markdown, video, audio, and ZIP to Preview; unknown types to a details view. Opening MUST never attempt execution.

### 7.4 Download and ZIP export
- Single-file download MUST be available from Files, Recent, Trash, and Preview.
- ZIP export MUST support selected items, a folder, or the whole workspace, with progress and cancel. Default limits are 256 MiB and 2,000 entries; exceeding either MUST be refused with the numbers shown. Workspace export MUST exclude Trash. ZIP assembly MUST be bundled locally.
- ZIP import and archive extraction are out of scope (§1.3).

### 7.5 Recent
Recent lists recently modified virtual files with the same open, download, details, and trash actions as Files. Trashed items MUST NOT appear in Recent.

### 7.6 Trash
- Trashing MUST offer undo. Trash shows a count badge where relevant.
- Restore returns items to their original location with §5.2 collision handling when the name or parent no longer works.
- Permanent delete and Empty Trash MUST require explicit confirmation and exist only in the GUI. Terminal `rm`/`rmdir` move items to Trash (§8).
- Trashed bytes count toward quota and appear as a separate segment in the storage breakdown (§10.2).

## 8. Terminal

The terminal imitates Linux; every command is parsed and mapped to a pre-implemented safe operation. **No input string is ever passed to a shell.**

### 8.1 Interface
- All terminal UI text, help, prompts, and errors MUST be English, regardless of OS locale. Settings MUST state this.
- Prompt format: `{{terminalUsername}}@{{assistantName}}:v:/path$`; the host location shows `host:/path`.
- History (↑/↓), Tab completion for commands and paths, Ctrl+L clear, Ctrl+C cancel current input, capped scrollback, quick-command chips, and a mobile shortcut row MUST be provided.
- **Focus:** after each command completes, the next command MUST be typeable without clicking. The input MUST NOT be disabled during execution in a way that drops focus. Chips, window open/restore/switch, and clicking the terminal surface refocus the prompt without stealing text selection or scrollbar interaction. Background sessions MUST NOT steal focus from other apps. On mobile, first open MUST NOT force the keyboard up; after the owner taps in, submitting retains focus.
- The terminal surface is dark in both themes (§11); its input shows focus by caret only, with the outline override scoped to that input alone.

### 8.2 Grammar and prohibitions
Supported form: one command, `command [options] [arguments]`, with quoted arguments. The following MUST be rejected with plain-English explanations: `;`, `&&`, `||`, pipes, redirection, command substitution, background `&`, environment expansion, wildcard expansion, and any non-allowlisted command, including interpreters, shells, `sudo`, and package managers.

### 8.3 Command set
A complete instance MUST implement:

| Group | Commands |
|---|---|
| Info | `help [command]`, `man <command>`, `whoami`, `hostname`, `date`, `uptime`, `status`, `df`, `free`, `quota`, `clear`, `history`, `echo <text>` (display only) |
| Browse | `pwd`, `ls`, `cd`, `cat`, `head`, `tail`, `grep`, `wc`, `tree`, `find` |
| Write (workspace only) | `mkdir`, `touch`, `cp`, `mv`, `rm`, `rmdir` |
| Open | `open <file>`, `edit <file>`, `vim <file>` |

Common options MUST behave as in Linux, including `ls -l/-a/-F`, `df -h`, `free -h`, `head/tail -n`, `grep -n`, `mkdir -p`, `cp -r`, and `find -name`.

### 8.4 Output fidelity
- Output MUST follow Linux/GNU/procps formats rather than invented layouts: aligned two-column `help`; `status` as an aligned system report stating unavailable figures; GNU-style `date`, `uptime`, `df -h`, `free -h`, `ls -l`, `tree`, `wc`, and `history`; silent success for `cd`/`mkdir`/`touch`/`cp`/`mv`; GNU-worded errors such as `ls: cannot access 'x': No such file or directory`.
- Faithful quirks are required: copying folders requires `cp -r`; `grep` shows line numbers only with `-n`; `ls` marks folders by colour and appends `/` only with `-F`.
- `whoami` returns the configured terminal username; `hostname` returns the assistant name in terminal form.
- `status`/`df`/`free`/`uptime`/`quota` MUST read the same sources as System (§10) with the same labels and MUST agree with Files/Settings figures.

### 8.5 Rules and limits
- Writes outside `v:/` MUST be refused. `cp` from `host:/` to `v:/` is allowed and quota-checked; the reverse MUST be refused. `rm`/`rmdir` move items to Trash; permanent deletion has no terminal form.
- Output caps: single command ≤ 64 KB; `cat` ≤ 500 lines by default with a truncation note; `tree`/`find` ≤ 500 entries; `tree` depth capped.
- Errors name the problem and correct usage, and MUST NOT contain host paths, environment values, or stack traces.
- Sessions keep independent working directories and histories and share no mutable state beyond the workspace.
- Write commands and rejected attempts MUST be audit-logged by command name and target path, never by content.

## 9. Editor and Preview

### 9.1 Editor
- Monaco, bundled locally and lazy-loaded on first open, with its CSS and codicon font included. One window, multiple tabs, dirty indicators, syntax highlighting by extension, line numbers, find/replace, auto-indent, word-wrap and minimap toggles, OS-following theme, settings-scaled font size.
- Text editing cap defaults to 2 MiB; larger text opens read-only in Preview with the reason stated.
- Vim mode defaults on and is configurable: Normal/Insert/Visual, `h j k l`, `i`, `a`, `Esc`, `dd`, `yy`, `p`, `u`, `Ctrl+r`, `/search`, `:w` save, `:q` close tab, `:wq` save and close. `:!command` MUST be refused with an explanation. Plugins and `.vimrc` are not supported.
- Saving via Ctrl/Cmd+S or `:w` MUST version-check server-side. On conflict the owner chooses Reload, Save as copy, or confirmed Overwrite; silent last-write-wins is prohibited.
- Host files open read-only with a banner and a "Copy to Workspace and edit" action.
- **Load-order safety:** document model creation/attachment MUST NOT depend on whether Monaco or file content arrives first. Both orderings MUST result in visible content, focusable surface, working Vim Insert, and working `:w`. Initialisation failure MUST surface as an in-editor error, never a silent blank page. Syntax highlighting alone is not proof the surface rendered.
- **Worker limits:** if the build ships exactly one JavaScript bundle, worker-backed IntelliSense, diagnostics, word-based suggestions, and link detection MUST remain disabled and MUST be disclosed in Settings → About. Workers MUST NOT be proxied through a CDN or blob workaround to claim parity. Highlighting, tabs, dirty/conflict handling, save, and Vim MUST still work. If the runtime later supports multiple JS assets, real local workers MUST be re-tested before enabling those features.

### 9.2 Preview
- Images: fit-to-window, zoom in/out, actual size, dimensions and file size.
- PDF: sandboxed viewer with page navigation and zoom; PDF scripts MUST NOT run in the space origin.
- Text: read-only view with find and wrap toggle and an Open in Editor action when editable.
- Markdown: rendered/source toggle; rendering MUST sanitise or disable raw HTML; images MUST be shown as alt-text placeholders and MUST NOT be loaded.
- Video/audio: playback with custom controls; unsupported codecs MUST be reported honestly with a download option.
- ZIP: contents listing from metadata only, with entry caps; archives MUST NOT be extracted, and listing MUST be zip-bomb safe.
- A metadata header shows name, type, size, modified time, logical path, and read-only badge where applicable. Download is available (§7.4). Unsupported types show details and a plain statement that preview is unavailable.

### 9.3 Content safety
Uploaded HTML MUST be shown as source text only. Uploaded SVG MUST be sanitised (scripts, event handlers, external references stripped) or shown as text. File names and contents are untrusted text in the DOM; `innerHTML` injection of file-derived strings is prohibited.

## 10. System and Settings

### 10.1 System status
- Cards and history charts (client-side ring buffer, approximately 60 samples) for CPU, memory, storage, and uptime.
- CPU shows total utilisation, per-core utilisation, and load scaled by core count. Memory shows used/total, buffers/cache, and swap. Storage shows workspace quota and runtime filesystem. Uptime shows duration only, never a fabricated percentage.
- Meter bars MUST accompany usage figures and shift colour at high utilisation (reference thresholds: accent fill, orange above 70%, red above 90%), always paired with numbers so status is never colour-only.
- Polling is approximately every 2 s only while visible and focused, pausing when hidden, minimised, or backgrounded, with manual refresh. The glanceable status summary polls far less often (reference: 30 s).
- **Honest labelling is mandatory:** every figure states its source and capture time. Workspace usage, runtime disk, and whole-host disk are distinct numbers and MUST NOT be conflated. Unmeasurable figures MUST read "Not available in this runtime" or equivalent; estimation and fabrication are prohibited.

### 10.2 Storage breakdown
- A segmented breakdown of used workspace space by type — images, video, audio, documents, text & code, archives, trash, other — with legend entries giving size, file count, and percentage; tiny slices display as `<0.1%`.
- The breakdown MUST appear consistently in System and Settings → Storage, and category totals MUST reconcile with quota usage.

### 10.3 Settings
Persisted server-side, applied immediately without reload; invalid values are rejected with the previous value kept.
- **Appearance:** theme (light/dark/auto), accent colour with presets and custom hex, wallpaper, font-size scale 0.85–1.3, window animations, dock position.
- **Editor:** Vim mode, word wrap, minimap, tab size.
- **Terminal:** font size, quick-command chips; a statement that terminal language is English.
- **Storage:** quota bar with exact numbers and basis, type breakdown, largest files, audit-log viewer.
- **About:** OS name and version, specification version, registered apps, host-access scope, disclosed platform limits (for example disabled editor workers), and a short honest statement of what the space is and is not.

## 11. Appearance

Layout is unspecified; the visual language is part of conformance. Implementers SHOULD start from this language and steer with their owner, generating artwork for their own Muse's character.

- **Palette:** warm cream surfaces, Muse blue default accent (`#006BFF`), peach-orange secondary accent; dark mode in warm cocoa rather than neutral grey-black. Default wallpaper is a calm cream scene with mascot artwork and bright-blue handwritten OS lettering, alongside a few calm gradient presets. Desktop artwork MUST keep icons and windows legible.
- **Shape:** moderately rounded, steady rather than toy-like. Reference radii: windows/dialogs ~14 px, dock ~16 px, panels/menus ~10 px, buttons/inputs ~8 px, chips/tabs ~7 px. Crisp borders, light shadows and blur, no hover bounce.
- **Controls:** visible native browser controls MUST be replaced with custom components in the OS language — selects, sliders, switches, checkboxes, colour pickers, search fields, segmented controls, tooltips, context menus, scrollbars, progress bars — all keyboard-operable with visible focus rings. Permitted native remnants: hidden file input, real text inputs inside designed fields, terminal command input, Monaco internals, PDF viewer.
- **Icons:** app icons are transparent cutout artwork with no tile, frame, or rounded mask, with a soft contour shadow. Click targets and running/focused indicators MUST be preserved.
- **Typography:** Geist Sans for UI and Geist Mono for Terminal/Editor/code, bundled locally with no font CDN. Calibrated weights (body medium, filenames slightly heavier, buttons semibold, headings bold but not black) and tabular numbers for clocks and quota figures. CJK falls back to system fonts. Geist Mono's lack of programming ligatures is expected behaviour. The font-size scale MUST apply across the shell without breaking rows containing long CJK filenames.
- **Terminal:** dark warm-cocoa surface in both themes; warm cream text; blue/peach prompt segments; light-red errors; matching caret, selection, scrollbar, chips, and mobile shortcut row. Foreground colours MUST be contrast-checked against both ends of any background gradient. The terminal input has no focus outline (caret only), scoped to that input alone; all other controls keep visible focus indicators.
- **Motion and accessibility:** subtle window animations, disableable, respecting `prefers-reduced-motion`; WCAG AA contrast in both themes; full keyboard operability for icons, dock, launcher, windows, file manager, and dialogs; ARIA labels on icon buttons and window controls; dialogs trap and return focus.

## 12. Security and privacy

1. **Owner-only.** Every action verifies the viewer is the owner. Non-owners and anonymous viewers see a locked screen; errors leak no file names, sizes, or status.
2. **No shell, ever.** Terminal input is tokenised against the allowlist; handlers are pre-implemented operations. Denylist filtering over a real shell is explicitly insufficient.
3. **Path safety.** Server-side normalisation; virtual paths cannot escape `v:/`; host paths cannot escape the runtime-exposed scope; no symlink creation or following; sensitive-path denylist for host reads.
4. **Write confinement.** Writes land only in the virtual workspace or settings, enforced at the action layer. Host access is read-only at the action layer.
5. **Upload safety.** Blocklist, content sniffing, pre-flight checks, atomic commit (§5.4). Uploads are never executed, rendered as HTML, or served script-capably.
6. **Limits.** Server-side quota, per-file caps, output caps, search/result caps, upload expiry, ZIP caps, and reasonable rate limits on mutating actions.
7. **Audit log.** Writes, uploads, host copies, settings changes, and rejected attempts logged with time, action, target logical path, and result; contents and secrets never logged.
8. **No secret handling.** The space never asks for, stores, or displays passwords, tokens, or private keys. Credential-looking uploads are rejected with an explanation.
9. **Honest scope.** UI copy states the real host-access scope and data sources. Limitations are disclosed, not papered over with sample data; any sample data is labelled as such.
10. **Sharing.** A personal instance MUST NOT be published as a public demo, and the owner check MUST NOT be removed to make it viewable: a public copy starts from the space's data at publication time while its privileged actions cannot run for visitors. A public demo MUST be a separate static space with an in-browser in-memory filesystem, sample files, refresh-to-reset behaviour, labelled demo data, and non-owner verification before publication.

## 13. Performance and resource behaviour

- First paint shows the desktop and icons without waiting for file listings or Monaco; listings and searches show loading states; thumbnails load lazily; Monaco loads on first Editor open.
- No background daemon and no scheduled jobs. Closed, the instance stores data and uses no CPU; quota is a cap, not preallocated space. Open and idle, only the clock and lightweight status checks run; System polls faster only while visible and focused.
- Brief heavier moments — first Editor open, large media playback, large uploads/downloads, ZIP export — are acceptable and SHOULD be disclosed if the owner asks about resource use.
- Errors are human sentences with a next step, in the UI locale (terminal: English). Raw platform errors MUST be translated, not dumped.

## 14. Implementation phases

A conforming instance is built in phases, each shippable and separately authorised by the owner. Later-phase risky surfaces (delete, download, export) MUST NOT be pulled into earlier phases, and placeholder fake apps MUST NOT be shipped.

1. **Shell, Files, upload, Preview** — desktop, launcher, dock, window manager, appearance settings subset, Files, drag-and-drop upload with quota, image/PDF/text preview, owner check, audit log. Workspace starts empty.
2. **Terminal and Editor** — allowlisted English terminal, Monaco with tabs/Vim/conflict-safe saving, file-type routing, host read-only location only if genuinely exposed.
3. **System and polish** — System with charts/meters/breakdown, complete Settings, Recent, layout restore, accessibility pass, mobile refinement, glanceable status summary.
4. **Trash, download, ZIP, Markdown, registry** — trash end-to-end, single-file download, ZIP export, sanitised Markdown, media preview and ZIP listing, registry surfaced in About.

## 15. Acceptance tests

An instance conforms when all of the following pass at desktop and phone widths, in light and dark themes, with no console errors on boot, app open/close, upload, or save.

**Shell and windows**
1. Desktop shows wallpaper, icons, dock, clock, and status summary; icons open apps; positions and settings survive reload; removed wallpaper presets are gone everywhere and saved values migrate.
2. Windows drag, resize, minimize, maximize/restore, close, and stack with correct focus; dock indicators match state; launcher search finds every registered app; layout restore reopens apps, locations, terminal directories, and editor tabs with saved content.
3. Settings apply immediately and survive reload.
4. Phone width: full-screen sheets, dock switching, Files content occupying the majority of the screen, no horizontal scroll, every Files function within approximately two taps.

**Files, upload, trash, export**
5. Create, rename, copy, move (menu, keyboard, drag), and multi-select work and persist; grid/list, sorting, breadcrumbs, Recent, and recursive search are correct with caps honoured.
6. Allowed video, audio, ZIP, Office, image, PDF, text, unknown-extension, and extensionless uploads succeed with progress; executable, script, credential, disguised-executable, oversize, and over-quota uploads are refused by name with reasons before commit; a file exactly at the size limit succeeds and limit + 1 byte is refused.
7. Collisions offer Keep both / Replace / Cancel everywhere they can occur; nothing is silently overwritten.
8. Quota figures agree across Files, Settings, System, and terminal, state their basis, and over-quota writes are refused with numbers.
9. Trash undo, restore with collisions, confirmation-gated permanent delete and Empty Trash, quota/breakdown accounting, and terminal `rm`/`rmdir` into Trash all work.
10. Download works from Files, Recent, Trash, and Preview; ZIP export honours progress/cancel and limits and excludes Trash from workspace export.
11. Folder drag-and-drop either recreates structure or the UI clearly asks for the files inside.

**Terminal and editor**
12. The §8.3 command set behaves and formats like Linux, including aligned `help`/`status`, GNU errors, silent write success, `cp -r`, `grep -n`, and `ls -F` quirks; chaining, pipes, redirection, substitution, interpreters, and root escapes are refused with explanations.
13. The next terminal command is typeable without clicking after each command; chips and window switching refocus correctly; background sessions never steal focus.
14. Monaco opens for text/code; both load orderings show content, accept Vim Insert typing, and save via Escape + `:w` and Ctrl/Cmd+S; Vim motions work; `:!ls` is refused; forced initialisation failure shows an in-editor error.
15. Concurrent-tab saving produces the conflict dialog; closing dirty tabs/windows prompts without losing content.
16. Built output has no CDN references and no `importScripts`; the Editor starts with external network blocked; disabled worker features are disclosed in About.

**Preview, system, security**
17. Image zoom, PDF paging, text find, Markdown rendered/source, video/audio playback or honest codec refusal with download, and ZIP listing work; uploaded HTML is source-only; uploaded SVG cannot run script; Markdown images do not load.
18. System charts and meters update while visible, pause when hidden, label source and time, reconcile breakdown totals with quota usage, and mark unavailable figures unavailable.
19. Non-owners see only the locked screen; unauthenticated action calls are denied; host access, if present, is read-only in UI and actions with sensitive paths refused — if absent, no host UI or fake data appears and `host:/` reports unavailable.
20. The audit log records writes, uploads, and rejections without file contents.
21. Keyboard-only operation covers launching apps, operating Files, renaming, custom controls, and closing windows; focus is always visible except the terminal input, where the caret shows it.
22. Delivery reports distinguish harness-verified, audit-verified, and owner-retest-pending items; an owner-locked audit alone is never claimed as interaction verification.
