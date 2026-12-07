# QuickFile — AI handoff

This file is the whole brief. It is self-contained: you do not need any other document, and you
should not ask the owner for one.

You are changing **QuickFile**, an Android app owned by Ahmed Khereba (GitHub `Khereba1`). He works
only from an Android phone in Termux: no computer, no Android Studio, no coding background. He cannot
compile, run or debug anything locally. He pushes to GitHub and GitHub Actions builds the APK. Every
change you send ships blind, so be careful and conservative, and say honestly what you did not verify.

This is the largest codebase of the family (PDF, OCR, FFmpeg, an embedded Python interpreter and a
Termux bridge). Do not rewrite it. Make the smallest change that does the job.

## 1. The app

- **Name:** QuickFile · **version 1.6** (`versionCode 9`)
- **package / namespace / applicationId:** `com.edunurse.quickfile` (all three; this app is the one
  member of the family that does not use `com.khereba1.app`)
- **SDK:** minSdk 29, targetSdk 34, compileSdk 34
- **ABI:** arm64-v8a only
- **UI language:** Arabic, forced RTL (an English dictionary exists for labels, see `I18n.kt`)
- **Permissions:** POST_NOTIFICATIONS, FOREGROUND_SERVICE, FOREGROUND_SERVICE_DATA_SYNC, WAKE_LOCK,
  and `com.termux.permission.RUN_COMMAND` (for the optional Termux bridge)
- **allowBackup:** false · **no INTERNET permission** — this app is offline by design

A hub of offline file tools in one app, driven by a single tool registry:

- **PDF:** merge, split (extract / delete / ranges / every N pages), rotate, page numbers, watermark,
  protect, unlock, compress, PDF to images, images to PDF, image conversion, and a page organizer
  (thumbnail grid: select, move, rotate, duplicate, delete, add pages, blank pages, export).
- **OCR:** Tesseract to a searchable PDF (invisible text layer) + TXT, Arabic and English.
- **Media:** video and audio conversion/cut/compress through FFmpeg, audio cleanup, video to slides,
  auto-crop, black-and-white conversion, audio extraction.
- **EXE flip-book to PDF** through an embedded Python (Chaquopy) port of the owner's own tested script.
- **A light PDF viewer** (zoom, page search, copy page text, jump to page, night mode).
- **History** of recent results, optional auto-save, one running job plus a queue with a foreground
  service and wake lock so long jobs survive.
- **An experimental, off-by-default Termux bridge** that runs LibreOffice / pdf2docx / pandoc / ghostscript
  inside Termux, plus user-supplied scripts as extra tools.

## 2. Stack and versions

Kotlin + **Jetpack Compose Material 3**, single module `app`.

| Piece | Version |
| --- | --- |
| Gradle | 8.7 (installed by the workflow, there is no wrapper in the repo) |
| AGP | 8.5.2 |
| Kotlin | 1.9.24 |
| Kotlin compose compiler extension | 1.5.14 (pinned for Kotlin 1.9.24) |
| JDK | 17 |
| Compose BOM | 2024.09.03 |
| material-icons-core | from the BOM (only core icons; tool icons are emojis) |
| activity-compose | 1.9.2 |
| core-ktx | 1.13.1 |
| exifinterface | 1.3.7 |
| kotlinx-coroutines-android | 1.8.1 |
| ffmpeg-kit-16kb | 6.1.1 (`com.moizhassan.ffmpeg`) |
| pdfbox-android | 2.0.27.0 |
| tesseract4android-openmp | 4.9.0 |
| Chaquopy | 17.2.0, Python **3.12**, pip `pillow` |

**You may change the stack, the libraries, the minSdk and the targetSdk** when the app needs it — a
smaller or faster APK, a better library, a newer API level. The table above is a starting point, not a
requirement. Two rules:

1. Every version you pick must actually exist in the repository it comes from. Check it; never guess
   a version number. A wrong version is a failed build the owner cannot debug.
2. If you change a version or a library, say so in your answer, with the reason.

Constraints specific to this app:

- **Chaquopy needs Python 3.12 on the build machine.** The workflow runs `actions/setup-python` with
  3.12 for exactly this reason. Do not bump the Chaquopy Python version without changing the workflow.
- The APK carries a whole Python interpreter (roughly +20-30 MB). Do not add a second heavy native
  library casually; the owner cares about APK size.
- The compose compiler extension version is pinned in `composeOptions`; if you bump Kotlin, that pin
  must move with it or the build fails.

What "professional" means to this owner: a real designed interface, a small APK, fast start, Arabic
and English done properly, and no permission the app does not need.

## 3. Files (`app/src/main/java/com/edunurse/quickfile`)

- `Tools.kt` — the data model (`Group`, `Opt.Choice/Text/Toggle`, `In`, `Ctx`, `Tool`), `kindOf()`,
  `Tool.accepts(kind)`, and the registry `TOOLS`. A tool with `special = "organize" | "viewer"` opens
  its own screen instead of `ToolScreen`.
- `Engine.kt` — `Picked`, `JobState`, `Fs` (SAF copy; `Fs.save` writes to the chosen SAF folder or to
  MediaStore `Download/QuickFile`, through FileProvider) and `Jobs`: **one running job plus a queue**
  (`Jobs.queue`, `QJob`); starting a job while busy enqueues it; the wake lock and `KeepAliveService`
  stay on until the queue is empty; results go to `History` and optionally auto-save (`Prefs.autoSave`).
- `Media.kt` — the FFmpegKit wrapper (`FF.exec` is a cancellable suspend function) and the video/audio
  operations. Encoders are **probed at runtime** (`FF.encoders()`), because this FFmpeg fork's codec set
  is not verified.
- `Pdf.kt` — `Img` (decode/EXIF/flatten) and `Pdf`: merge, split, rotate, page numbers, watermark (text
  drawn with Canvas so Arabic shapes correctly), protect, unlock, compress, PDF↔images, image
  conversion, and `organize` (export for the page organizer).
- `Ocr.kt` — Tesseract OCR to a searchable PDF + TXT. The traineddata and font come from build-time
  downloads in the workflow, not from the repo.
- `Viewer.kt` — the light PDF viewer: `LazyColumn` of `PdfRenderer` bitmaps, pinch zoom + pan +
  double-tap (initial-pass gesture handler), in-file search, a page-text sheet with real selection and
  copy (PdfBox text), jump-to-page, night mode. `PdfDoc` here is also used by the organizer.
- `Preview.kt` — media preview (`VideoView` + `MediaController`, zoomable image).
- `Organizer.kt` — the page organizer screen.
- `Exe.kt` + `app/src/main/python/{flip_exe_to_pdf.py, exe_bridge.py}` — the exe flip-book converter.
  Kotlin calls `exe_bridge.run(src, dst, level, cb)` through Chaquopy; `cb` is the public `ExeCallback`.
- `Termux.kt` + `assets/termux/*.sh` — the experimental bridge (see section 5).
- `ErrLog.kt` — the local error log (`filesDir/errors.log`), exported from Settings through the share
  sheet. Nothing is sent anywhere.
- `ToolPreview.kt` — `InlinePlayer` shown inside `ToolScreen` for video/audio tools; in the cut tool it
  can set start/end from the playback position.
- `History.kt` — recent results (SharedPreferences JSON, max 30 files / 1.5 GB, files under
  `filesDir/out/<stamp>`), the Home "recent" section and `HistoryScreen`.
- `Prefs.kt` — settings (motion 0/1/2, language ar/en, font system|cairo|plex|mono, text scale).
- `Fonts.kt` + `res/font/` — bundled Cairo, IBM Plex Sans Arabic and DejaVu Sans Mono. The mono font
  is bundled because the owner's phone replaces `monospace` with a custom font; it has no Arabic glyphs
  and falls back to the system font.
- `I18n.kt` — the Arabic→English dictionary and a package-level `Text` wrapper that translates
  automatically. Use `raw = true` for file names and extracted text. **Every new Arabic string needs
  its English in `I18n.en`.** Avoid "x من y" in labels; use "x/y".
- `Ui.kt` — theme (RTL for Arabic, LTR for English, mono typography, fixed font scale), the motion
  helpers (`bounceClick`, `enter`, `Pop`), Home (search, category chips, settings), `ChooserScreen`,
  `ToolScreen` (renders any tool's options), `JobPanel`.
- `MainActivity.kt` — intent handling (VIEW / SEND / SEND_MULTIPLE, including `.exe` → `Inbox`), the
  navigation stack, and transitions that follow `Prefs.motion`.
- `KeepAliveService.kt` — the foreground service (`dataSync`) that keeps long jobs alive.
- `reference/` — the owner's Telegram bot (`quickfile_bot_main.py`), `flip_exe_to_pdf.py` and
  `requirements.txt`. **Reference only, not part of the Android build** (the workflow ignores changes
  there). It is the source of truth when porting behaviour: FFmpeg arguments, PyMuPDF logic, the exe
  converter. `app/src/main/python/flip_exe_to_pdf.py` must stay identical to
  `reference/flip_exe_to_pdf.py`.

## 4. Invariants — do not break these

1. **The app stays offline.** There is no INTERNET permission and there must never be one. No
   analytics, no crash reporting service, no update check, no remote fonts or models.
2. **No secrets in the repo.** `reference/` is public: never put a token, bot key or password in it.
   The bot reads its token from the environment, and that stays the only way.
3. **Files go out through `Fs`/SAF/MediaStore.** Do not write to arbitrary absolute paths, do not add
   `MANAGE_EXTERNAL_STORAGE`, and keep the FileProvider config minimal.
4. **One job at a time, and the queue must not leak.** Every job releases its wake lock and stops
   `KeepAliveService` when the queue empties, including on cancel and on error.
5. **`flip_exe_to_pdf.py` is the owner's tested code.** If you must change it, change
   `reference/flip_exe_to_pdf.py` and the app copy identically and say so; do not "clean it up".
6. **The Termux bridge is opt-in and stays that way.** Default off, hidden tools unless enabled, no
   silent command execution, values into scripts only from `Choice` options and never free text, and
   `@PLACEHOLDERS@` must stay replaced by fixed values only.
7. **Never claim the Termux bridge works.** It has never been tested on a device. If you touch it, say
   plainly that it is unverified.
8. **The PDF viewer stays light.** A heavier "reader v2" was built in 1.3 and deliberately reverted
   because the owner did not think it was close enough to Google Drive's viewer. Do not rebuild a full
   reader; the product direction is the tools hub, with better conversion/compression/organizing.
9. **Signing key only from GitHub Secrets.** Never the public AOSP test key, never a committed
   keystore, and never ask the owner for the keystore or its password.
10. Never name a function `setX`/`getX` when a property `X` exists — the JVM signature clash fails the
    build.
11. Every new Arabic string needs its English entry in `I18n.en` (this app has no `values-ar` split;
    the translation lives in code).
12. Bump `versionCode` (+1) and `versionName` in `app/build.gradle.kts` with every functional change.

## 5. How to add a tool (the intended extension path)

1. Write `fun myOp(c: Ctx): List<File>` (or `suspend` for FFmpeg) in `Media.kt` or `Pdf.kt`. Use
   `c.s("key")`, `c.on("key")`, `c.inputs`, `c.out("name.ext")`, `c.progress(0..1, "label")`. Throw
   `IllegalStateException("Arabic message")` for user errors so the job panel shows it.
2. Add a `Tool(...)` entry in `TOOLS` (`Tools.kt`) with its options. Nothing else is needed: Home, the
   Share-Sheet chooser and `ToolScreen` pick it up automatically.
3. Options can be conditional with `Opt.showIf`. Compression tools share `targetOpts()` (mode
   level|target, mb, mbc) and `Ctx.isTarget()/targetMb()`: PDF target is a binary search over
   `PDF_LEVELS`, video target is a bitrate from the duration (plus one retry), audio target is a
   bitrate clamped to 16-320k. `Tool.compare` shows before/after size.

The Termux bridge flow, for reference: copy the inputs into a job folder inside a user-picked SAF
"exchange folder" (primary storage only), write `run.sh` from `run_wrapper.sh`, send the
`com.termux.RUN_COMMAND` intent (background) either to bash (`env "base"`) or to
`proot-distro login ubuntu --bind <job>:/qf -- bash /qf/run.sh` (`env "ubuntu"`), poll `started.txt` /
`done.txt` through SAF, copy `out/` back, delete the job folder. It needs `com.termux.permission.RUN_COMMAND`,
`allow-external-apps=true` in Termux, and Termux storage access. User scripts live in
`<exchange folder>/scripts/*.sh` with a `# qf:name= emoji= desc= accept= multi= arg=Label|default`
header and become tools; the arg value is exported as `$ARG`. Job folders older than 6 hours are
cleaned automatically.

## 6. Build and release (how the APK is made)

- Workflow: `.github/workflows/build.yml`, runs on every push to `main` and on manual dispatch.
- Steps: checkout, JDK 17, `actions/setup-python` with **3.12** (Chaquopy), the Gradle setup action,
  then a step that downloads the OCR traineddata and the Arabic font, then the signing key, then
  `gradle assembleRelease --no-daemon --stacktrace`.
- Signing: keystore and passwords come from GitHub Actions secrets (`KEYSTORE_BASE64`,
  `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), set up by `setup_signing.sh`. When the secrets are
  missing the build falls back to the debug key so it never fails — do not remove that fallback.
- Output: artifact `QuickFile-apk`, and the **`latest`** release:
  `github.com/Khereba1/QuickFile/releases/tag/latest` (file `QuickFile.apk`), replaced on every
  successful build.
- `bash share_zip.sh` builds a clean `<folder>-for-AI.zip` without keys, env files, build output or
  APKs, for sending the project to an AI.

## 7. What to send back (exact format)

1. A short answer in plain language: what you changed and why. The owner writes Egyptian Arabic mixed
   with English technical terms; reply the same way.
2. **One zip named `quickfile-fix1.zip`, `quickfile-fix2.zip`, …** (app name + `fix` + number, never a
   bare `fix1.zip`). It contains **only the changed and new files, complete** — never snippets, never
   diffs — with paths relative to the project root, e.g.
   `app/src/main/java/com/edunurse/quickfile/Pdf.kt`. If you cannot produce a zip, give each file in
   full in its own code block with its path and say so.
3. `app/build.gradle.kts` included, with `versionCode` +1 and `versionName` raised.
4. The install command, ready to copy:
   `cd ~/quickfile && unzip -o "$(ls -t ~/storage/downloads/quickfile-fix*.zip | head -1)" -d . && git add . && git commit -m "short message" && git push`
5. One honest line that nothing was compiled or tested, and what to check first on the phone.
6. If the build fails, the owner sends the lines containing `e: ` from the Actions log. Fix only
   those lines.

## 8. How to test it (the owner has no computer)

After the push, wait for the Actions run, install `QuickFile.apk` from the `latest` release over the
old one, then open the tool you changed from Home, run it on a real file from the phone, and check the
result opens. Long jobs: start one, press Home, and confirm the notification keeps it running and the
result appears in History. The app's own error log is in Settings ("error log", shared as a file) and
`filesDir/errors.log` — ask for that file if something fails silently.

## 9. Current state and known gaps (be honest about these)

- Nothing here has ever been compiled by the assistant. The owner's GitHub build is the only compiler.
- Chaquopy needs Python 3.12 on the build machine and downloads Pillow wheels at build time; the APK
  grows by roughly 20-30 MB because of the interpreter. Exe conversion has never been run on a device.
- The ffmpeg-kit-16kb codec set (libx264, libmp3lame, libopus, libvpx) is unverified — that is why
  encoders are probed at runtime.
- The Tesseract `ResultIterator` is not recycled per page (a small native leak). PDF protect uses
  128-bit through pdfbox-android and is unverified.
- The PDF viewer is intentionally basic (zoom re-renders after settling; text copy per page through a
  sheet, no in-page selection). The organizer reorders with buttons.
- Not done yet: HTML to PDF, docx/pptx text extraction, an audio tag editor, N-up, a document scanner.
  Pick these up only when the owner asks, and add them as tools (section 5), not as a rewrite.
