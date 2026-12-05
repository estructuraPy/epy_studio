# Changelog

All notable changes to `epy_studio` are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.11.9] — 2026-12-04

### Changed

- ePy Draft 0.10.0: reshape a report into a book or a paper, expansion
  magnitude control, base-draft quality evaluation and the deterministic
  orthography/citation cleanup.
- ePy Files 0.5.0: `aggregate_insumos` writes a sourced `hechos.epyx` from
  every file in the input folder.
- ePy Project and ePy Files: the epy_docs render gate (`docs_bridge`) added.

## [0.11.8] — 2026-12-04

### Changed

- ePy Draft 0.8.0: surgical revisions — unchanged sections are reused verbatim
  and only the sections whose text changed are re-expanded; figures resolve
  from the project manifest, unresolved markers are dropped, and the expanded
  report is rendered to PDF.

## [0.11.7] — 2026-12-04

### Changed

- ePy Draft 0.7.3: the expansion also renders the expanded report to PDF
  (`reporte_expandido_<version>.pdf`), through the suite engine with a Qt
  reading copy as fallback.

## [0.11.6] — 2026-12-04

### Changed

- ePy Draft 0.7.2: the expansion preserves figures, tables, equations and
  distinct citation keys per chunk, retries a lossy block and re-checks saved
  answers on resume.

## [0.11.5] — 2026-12-04

### Changed

- ePy Draft 0.7.0: generic report expansion — ordered base files are
  joined and expanded into a versioned `reporte_expandido` plus
  `reporte_expandido_log.pdf`, preserving the existing structure.

## [0.11.4] — 2026-12-04

### Changed

- ePy Files 0.4.0: kepy-persisted configuration, inbox intake with the
  real-time watcher, the missing-documents manifest and incremental sync.

## [0.11.3] — 2026-12-04

### Changed

- ePy Files 0.3.0 reconciles the master folder after a reorder without
  rewriting the cite keys; the local backup lives at
  `C:\Users\ingah\workspace\references`.

## [0.11.2] — 2026-11-28

### Changed

- ePy Files 0.2.0: the Files tab registers a local document or a DOI
  record, DOI lookups normalize case and report transport failures, files
  are hashed in blocks and legacy cite keys are deterministic.
- The repository line endings are normalized to LF.

## [0.11.1] — 2026-11-25

### Changed

- ePy Books, ePy Scena and ePy Files open the demo from the File menu,
  switch language live and show the shared step-by-step guide.
- Their demos ship in English and Spanish.

## [0.11.0] — 2026-11-25

### Added

- **ePy Files, private app.** The bundle now carries the private reference library: records, cite keys, public cloud sources with a risk notice, a contained file viewer, BibTeX/CSL export, .zepy sharing and its own minigit. It is optional and private, like ePy Scena.

## [0.10.3] — 2026-11-24

### Added

- **ePy Scena, private app.** The catalog now carries the private scenario simulator, guarded in the installer like the other owner-only apps. The card is tagged Privada; the app opens with the family theme and exposes the scripted/LLM run, metrics and evidence folder.

## [0.10.2] — 2026-11-24

### Changed

- **epy_quoting v0.9.1.** The quoting gate reaches 100 % coverage with no skipped test; the release matrix records the corrected tag.

## [0.10.1] — 2026-11-24

### Changed

- **epy_quoting v0.9.0.** The corporate base salary closes at the ANM engineer salary and the law floor stays at the official 2019 arancel. The release matrix now records the new quoting tag.

## [0.10.0] — 2026-11-24

### Changed

- **Release matrix.** `release.epyson` records epy_quoting v0.8.0 (58 families, all 11 faculties) and epy_outreach v0.3.0 (faculty taxonomy and contact card v2); epy_docs remains the v1.3.2 commercial add-on.

## [0.9.4] — 2026-11-24

### Fixed

- **The adopted-crafts step cannot block the document bundle.** The step
  is best-effort: a craft download or unzip that fails leaves a warning,
  and the installer compiles with the `#ifexist` guards for whatever was
  staged. The eight ePy applications are verified before this step runs.

## [0.9.3] — 2026-11-24

### Fixed

- **An unavailable adopted craft is skipped by name instead of blocking
  the bundle.** Each upstream download now has a two-minute limit; the
  installer's `#ifexist` guards compile with whatever was staged, and the
  document applications are verified independently of the crafts.

## [0.9.2] — 2026-11-24

### Fixed

- **The quoting executable carries the project input report and the
  profile loader.** The build installs `epy_project` as a regular package,
  because PyInstaller does not follow the PEP 660 editable finder for a
  hidden import, and the quoting catalogue now names both modules. The
  shipped-fix probe refuses an installer that lacks them.

## [0.9.1] — 2026-11-24

### Fixed

- **The Windows build clones `epy_project` through `SUITE_PAT`.** That
  repository is private; the public checkout step tried it anonymously
  and the build stopped before PyInstaller. It now travels with the other
  private applications.

## [0.9.0] — 2026-11-23

### Added

- **ePy Books joins the release promise.** The catalog has carried it
  since 1.4.0; this release makes the build refuse to cut an installer
  without it, rather than printing a SKIP line nobody re-reads.

### Changed

- Requires `epy_export>=0.5.0`, the shared release helper and PDF gates.

### Fixed

- The version is one number again in `pyproject.toml`, `__init__.py`,
  the installer script and this changelog.

## [0.8.4] — 2026-09-17

The installed bundle was eight days behind: four fixes were in git and
in nobody's hands. The installer is NAMED by this version, so carrying
different applications is itself a reason to cut one.

### Fixed

- **Unregistering left behind the legacy default it had written**, so a
  machine that had ever registered the file types kept a stale handler
  after the association was removed.

### Changed

Carries, none of which was in the 0.8.3 bundle:

- **ePy Reports** — every SVG figure was silently dropped from Word
  exports.
- **ePy Papers** — every inserted figure was labelled `fig-1`, so the
  second one onwards collided; plus the repository's own coverage gate.
- **ePy Draft** — two guards were written against the wrong exception
  type, so neither could fire.
- **ePy Slides** — its coverage gate.

## [0.8.3] — 2026-09-08

Nothing in the launcher changed. This release exists because the
applications it carries did, and the installer is named by THIS
version: rebuilding 0.8.2 with a different ePy Reports inside would
make two different artifacts share one filename.

### Changed

- Carries **ePy Reports 0.7.1**, which adds the reader's own cover PDF
  and annex PDFs, and **ePy Export 0.4.0**, which does the joining.

### Added

- A test that the three files declaring this version agree, so a stale
  number is caught by the gate rather than by the installer pipeline
  after the tag is pushed.

## [0.8.2] — 2026-09-08

Everything 0.8.0 shipped, plus what installing it and watching it
start made visible. None of it changes an application; all three
are about the launcher and about how a release is verified.

### Fixed
- **The selector opens at once instead of waiting 45 seconds.** Measured
  on the installed bundle: detection asks the MACHINE, which means a
  subprocess per candidate interpreter -- and inside the frozen bundle
  this process is not one of them, so it probes whatever `python` and
  `py` happen to mean there. Two of them hit the timeout. Shortening
  that timeout would have traded a slow answer for a wrong one, and a
  wrong one withdraws the feature without saying so, so the window
  opens first and says it is looking, and **what the machine answered
  is remembered**, so the next launch does not pay for the question
  again: measured on this machine, half a minute, because the
  `python` on that PATH takes ten seconds to say it has no ePy
  Docs and then `py` is asked too. The remembered answer is used
  at once and the question asked again anyway, so a change is
  picked up on the following launch; an answer naming an
  interpreter that is gone is discarded rather than trusted.
  Closing the window never waits, because the detection runs on a
  daemon thread rather than a QThread -- Qt aborts the process
  when a QThread is destroyed while running, which is what made
  the whole test suite pass and the interpreter then die.
- **The installed-bundle probe reads where the installer RECORDED that
  it wrote**, instead of assuming the conventional path, and refuses a
  `--target` that disagrees with the registry. Measured the hard way: a
  silent install inherited a directory from a component-selection proof
  that had passed `/DIR`, wrote itself into a scratch folder, and the
  probe verified the PREVIOUS release's files and called the bundle
  sound. Every check was green and the machine had not been updated.
- **The release script states the directory, the setup type AND the
  component list** on the silent install. Inno remembers all three from
  whatever ran last, silently. It also names exit code 5 for what it
  is: the installer could not replace a file in use, which is what a
  running editor does, and with message boxes suppressed it aborts
  rather than asking.

## [0.8.0] — 2026-09-08

### Changed
- **Ships ePy Reports 0.6.0, ePy Slides 0.5.0, ePy Papers 0.5.0 and ePy
  Draft 0.3.0, on the shared engine at 0.3.0.** The three editors gain a
  second rendering option, ePy Docs, which had been greyed out in every
  shipped executable since the first release because availability was
  asked as "does it import HERE?" and PyInstaller closes that path. ePy
  Draft's drafting prompts now carry one shared Markdown contract
  instead of four hand-copied fragments.

### Added
- **An application may be optional.** The catalog gained `optional`,
  `register: none`, and the build-time lists the spec used to carry in
  code (`asset_packages`, `hidden_imports`, `icon`), so a new
  application really is one catalog entry. An optional application
  whose sibling checkout is absent is skipped BY NAME at build time,
  its installer lines sit inside `#ifexist` blocks so the script
  compiles either way, the probes report it as skipped rather than
  missing, and when its executable is not installed the selector does
  not offer it at all -- not greyed, absent. A required application
  keeps every contract it had: an absent checkout refuses the build,
  naming it, and an absent executable keeps its greyed row.
- The first optional entry: `epy_quoting` (ePy Quoting), a private
  application for service offers, developed separately. Nothing the
  user receives changes until its executable exists.
- **A release manifest** (`release.epyson`) and its check. The catalog
  answers what the bundle CAN carry; this answers what the release
  being cut PROMISES to carry, and the release step refuses a bundle
  that is short. The two questions were the same while every
  application was required; they stop being the same the moment one
  can be absent, and a release is where nobody re-reads a build log.

### Changed
- **`optional` now follows PRIVACY, and ePy Draft is optional.** Its
  repository is private while this one is public, so a clone of this
  repository could not be built at all: the build refused, naming a
  checkout a stranger cannot have. The three public editors stay
  required. Draft keeps its `openwith` registration, so its `[Run]`
  lines are guarded like the rest -- optional and register are
  independent axes.
- The release script no longer assumes ePy Draft is installed, and the
  installed-bundle probe skips the file types of an application this
  release does not carry.
- **The reader chooses whether ePy Docs is offered as a renderer.** A
  checkbox beside the language switch, remembered between launches, and
  shown only where there is something to offer. Declined, the hint is
  withheld and the applications behave exactly as they do on a machine
  without the package. It defaults to offering: somebody who installed
  a commercial add-on installed it to use it, and each application
  keeps its own engine as the DEFAULT either way, so this changes what
  is available and never what happens when nobody chooses.
- **The page where a person chooses which tools to install is now
  usable in both languages, and decoded the way it was written.**
  Every component and both installation types take their name from
  `[CustomMessages]`, so a Spanish install no longer wraps an
  English list in Spanish chrome. And the script carries a UTF-8
  byte-order mark: it has em dashes in it, and Inno reads a file
  without one in the machine's ANSI codepage, so those names were
  being decoded by luck.
- The name of the hint variable is imported from `epy_export` instead
  of spelled here. Studio publishes it and the applications read it,
  and neither package depends on the other: spelled twice, a rename
  would leave one side listening for a name the other stopped setting,
  and the only symptom would be a menu entry quietly going grey.

## [0.7.0] — 2026-09-05

### Changed
- **Ships ePy Draft 0.2.1.** The project is its `.kepy`: it opens by
  file or by folder under any name, *New project* makes the working
  folders, *Seal into one file* writes a `.zepy` whose integrity is
  checkable, structural drawings (`.dxf`) are indexed, and the prompts,
  rubrics and document identity belong to the project rather than to
  the machine -- so two projects no longer share a client, and the same
  project opened elsewhere has its own prompts. See epy_draft's
  changelog for the eight defects that closed with it.
- Ships epy_reports 0.5.1, epy_slides 0.4.1, epy_papers 0.4.1 and the
  shared engine at 0.2.0, unchanged.
- The shipped-fixes probe names five literals of the new ePy Draft. The
  previous row named a function that release retired, so an unchanged
  probe list would have refused this build -- which is what the probe
  is for.

## [0.6.1] — 2026-09-05

### Fixed
- **Ships a working PDF export.** Two imports in epy_reports' export
  path still named a module that had moved to the shared engine, so
  every PDF export from that window failed in the 0.6.0 bundle. The
  build carried it because the imports are inside the export function
  and nothing on the way to a bundle reaches them.

### Changed
- Ships epy_reports 0.5.1, epy_slides 0.4.1, epy_papers 0.4.1 and ePy
  Draft 0.1.0, and the shared engine at 0.2.0.
- This housekeeper runs the same nine audits as the rest of the suite,
  with `--strict`, instead of the three it was frozen at.

## [0.6.0] — 2026-09-04

### Added
- **A first-start offer to register the file associations.** Every
  `[Run]` entry in the installer carries `skipifsilent`, so a silent
  deployment installs ePy Studio and registers nothing: the documents it
  was installed for keep opening in whatever handled them before, with
  nothing on screen to say why. The first start now asks, once, and
  remembers either answer. Saying no writes nothing at all; saying yes
  adds an "Open with" entry (Windows still asks the reader to confirm a
  default in Settings) and asks each installed editor to register
  itself. A source checkout never writes the registry, and a machine
  whose policy blocks the read is never asked again.

### Fixed
- **The selector never found the language a reader had already chosen.**
  It read `language` under `ANM Ingenieria` while three editors wrote it
  under `ANM Ingeniería` — on Windows, two registry trees. The
  organisation name now comes from `epy_export.ORGANIZATION`, one place
  for the whole family, and the unaccented scope this launcher and ePy
  Draft used to write is still read after it, so nobody is asked twice.
- The layout section of the README still described three applications
  and a module that had been moved.

### Changed
- **The build refuses to ship a stale bundle.** `SHIPPED_FIXES` names a
  module and a literal per fix that must be present inside each produced
  executable's PYZ; the build fails when one is missing. It now covers
  the optional autosave in all three editors and the shared settings
  identity in the launcher.
- Ships epy_reports 0.5.0, epy_slides 0.4.0, epy_papers 0.4.0 and ePy
  Draft 0.1.0.

## [0.5.0] — 2026-08-29

### Added
- **A fourth application: ePy Craft** (0.1.0), batch LLM processing over
  your own reference library. It advertises an "Open with" entry only and
  never registers as the default handler, because it consumes Markdown and
  text as batch INPUT and authors neither.

### Fixed
- **The bundle carried torch and tensorflow, and nothing imports them.**
  Measured: 872 MB / 3,429 files in June against 6.7 GB / 12,840 files
  now, of which torch was 3.5 GB and tensorflow 1.2 GB, plus cv2,
  nltk_data, faiss, pyarrow, scipy, kaleido, llvmlite and imageio_ffmpeg.

  None of it is used. The chain starts at a dependency nothing imports:
  epy_reports declares plotly, but its `_core/_plotly` imports only `re`
  -- a plotly fence becomes a div and a JSON payload that the bundled
  Plotly.js draws in the page. PyInstaller still found plotly in the
  build environment and its hook pulled kaleido, skimage, scipy, torch
  and tensorflow behind it.

  Worse than the size is what it meant: the bundle's contents depended on
  what happened to be installed on the machine doing the build, so the
  same commit shipped differently from two laptops.

  **6.7 GB to 1.02 GB**, 12,840 to 3,688 files, all five executables
  present and all four applications starting. Verified where a smoke test
  cannot reach: a report carrying a plotly fence still renders its figure
  with plotly, kaleido, torch and scipy blocked at import.

### Changed
- Ships epy_reports 0.4.4, epy_slides 0.3.1, epy_papers 0.3.1 and
  epy_craft 0.1.0.
- The epy_docs exclusion now records the reasons that bind -- it is a
  commercial package while this installer is a free MIT download, and
  bundling it would not work regardless, since it shells out to `quarto`
  and to a TeX distribution that PyInstaller cannot collect.

## [0.4.1] — 2026-08-06

### Fixed
- Ships epy_reports 0.4.4, epy_slides 0.3.1 and epy_papers 0.3.1: the
  welcome document's scripting example no longer shows an import that
  fails, and the Ubuntu `.deb` packagers no longer build themselves as
  version 0.0.0.

### Changed
- The three bundled editors now share one internal layout — same
  folders, same module names — so a fix written in one lands in the
  same place in the others. No user-facing behaviour changed.

## [0.4.0] — 2026-08-05

### Fixed
- **Office exports carry the right geometry** (ships epy_reports 0.4.3,
  epy_slides 0.3.0): PowerPoint decks no longer overflow their slides —
  exported placeholders get shrink-on-overflow with a computed font
  scale, and the reference typography now matches the live preview;
  Word exports honor the document's `page-size:` (letter / a4 / legal)
  instead of the reference doc's fixed size or the reader's locale.

### Added
- **4:3 PowerPoint export** (epy_slides): `aspect-ratio: "4:3"` decks
  export on a true 10 x 7.5 in canvas.

## [0.3.2] — 2026-08-05

### Fixed
- **PDF links now navigate** (ships epy_reports 0.4.1, epy_slides
  0.2.1): exported PDFs kept their link annotations but internal links
  were dead — the stamping/scaling passes dropped the named
  destinations they point at. TOC, index and cross-reference links in
  the PDF now jump, and external links open.

## [0.3.1] — 2026-08-05

### Fixed
- **Startup crash: "no Qt platform plugin could be initialized".** Bundles
  built on conda machines shipped without the Qt runtime pieces
  (`qwindows.dll`, `QtWebEngineProcess.exe`, WebEngine resources):
  the conda ICU shadowed the system one, PyInstaller's isolated Qt
  introspection failed to import PySide6, and the plugin collection was
  skipped silently. The build now pins the System32 ICU for the whole
  build process tree (`windows/build_support/sitecustomize.py`) and
  `build.py` refuses to ship a bundle whose Qt runtime is incomplete.
- The spec now strips any ICU DLL picked up from the build environment,
  so a bundled conda ICU can never shadow the system one Qt links
  against on end-user machines.

## [0.3.0] — 2026-08-05

### Added
- Preview navigation parity across the three editors (in-page links,
  external links to the system browser, Back/Forward with position or
  slide restore): ships epy_reports 0.4.0, epy_slides 0.2.0,
  epy_papers 0.3.0.

## [0.2.0] — 2026-08-05

### Added
- Ships epy_reports 0.4.0 (working preview links + history) and
  epy_papers 0.2.0 (file-association CLI).

## [0.1.0] — 2026-08-05

Initial release. One PyInstaller bundle with four executables
(`epy_studio` launcher selector, `epy_reports`, `epy_slides`,
`epy_papers`) over a single shared `_internal/` runtime, an Inno Setup
installer with per-app components, HKCU file associations for
`.md` / `.markdown` / `.qmd`, and a bilingual user manual.
