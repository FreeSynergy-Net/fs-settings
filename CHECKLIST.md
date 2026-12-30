# Open work – fs-settings

These are the open items for this repo, moved here from the program checklist.

## NEW SHAPE (29.12., user: fs-settings is a main program like the others; description only, over fs-module-settings 0.14.0)

The module `settings` is a sheet module now (kind `grid-layout-setting`; the old kernel-shape service and its two commands `value.set` / `value.reset` are retired in 0.14.0). This program is descriptions only (forms, manifest, texts, icon names, sample data, packaging), no Rust.

1. [~] 29.12. (local head written: page forms/settings.toml over the sheet, old page + docs/legacy + catalog retired; detail fields/sample records/texts files still open) Plan A (first real value): the page lists the records of the kind `grid-layout-setting` of the person (columns program, frontend, grid, and the layout summarised as "N hidden, M widened"), a detail page per record (the text form of the layout as a list of columns), edit through the module's own word, reset = the word `delete` of the record (the sheet's ask text `settings.ask.reset-grid-layout`). Forms: the `grid` block (list view; sortable head), `detail-page`, `form-field` (a choice per column: shown/hidden, a width), `select` (filter by program). Agree the forms with C14/C15 before they are written (one question to each is open).
2. [ ] 29.12. Plan B (typed values per person / device / instance): the module has ONE kind today. Each next kind of settings comes as a kind of the sheet first (the person's own settings live in the me object of the person module; program keys are declared by their owners; device and instance values need a scope field decided by the object-model advisor); this program gets a list/edit/reset page per kind only when the kind exists, never before ("no form against a module that has none").
3. [ ] 29.12. The old page `forms/settings.toml` (741 lines, schema 4, type `Setting` of the retired contract), `docs/legacy/` (the old commands.json and forms.json) and the cards below that concern the old value/layer/owner-kind model (the old rows, `value.set`, layers, owner kinds as data, choice lists from folders, program rules) retire in the head that replaces the page; the history keeps them.
4. [ ] 29.12. `scaffold.toml`: `[[module]] settings` at the version that carries the sheet (0.14.0 after its tag), `[[type]] GridLayoutSetting`, one `[[frontend]]` for the new page; `[contract]` unchanged until the tool owner says what a program that only uses a module needs.
5. [ ] 29.12. Sample data (data only): three records of `grid-layout` (two programs, one with a hidden and a widened column) so the page shows rows without the module.
6. [ ] 29.12. Texts en + de for the page (title, empty reason "no layout set: the program's own is used", reset question), icon names only.
7. [ ] 29.12. C14's answer (blocks, no form shape): the list is the block `grid` (press selects the record), the detail is `detail-page` (title, sections with fields, `editing` flag switches read/edit), each editable value is a `form-field` (choice per column = choices with ticks, shown/hidden = a flag choice, width = a number field); reset with an ask needs the confirm/ask path that is not built yet (ask C13 for forms and C11 for the shape); master-detail beyond `selected`+`selection-from` waits for C11's key name.
8. [ ] 29.12. A2's ruling: the page is a description of the NEW fsp line with those blocks; the old schema-4 `kind = "frontend"` import form is legacy and is neither extended nor copied (it retires with the conversion). The reset ask is the sheet's `ask = "settings.ask.reset-grid-layout"` of the human_only delete word, shown by the compositor prompt (never a dialog made by the page); the "N hidden, M widened" summary is a text run with a text object key.
9. [ ] 29.12. Order: the module tag (0.14.0) and its landing first; then the forms head; the compositor applies the layout (C11) in parallel.

- [ ] Generated files windows.yml and packaging/layout/fs-settings-layout.toml are missing; the blueprint check warns.
- [ ] Requires fs-module-settings 0.7.1 or later, so module and program install in step; prevents an empty settings page.
- [ ] Settings page limits: week start read by no program, reset confirm wording, narrow columns wrap, no owner column.
- [ ] 16.12. INTERIM: the column-heading [[message]] copies (field-state, as in this repo) exist only because the host asks the dashed key first; when the host asks the module's own text key `settings.cmd.<name>` (or modules ship the dashed key) these [[message]] copies are deleted in the same go. Owner: forms host (C2, fs-kernel-forms crates/fs-forms-run/src/word_key.rs) + module owners.
- [ ] Views (branch settings-views-r1): fixed sample sources `look.sample`, `sound.sample`, `packages.sample`, `permit.sample` are needed so the Themes, Sounds, Frontends and Permissions views show their own rows (today Themes and Sounds show the general sample; Frontends shows generated words). Owner: forms testdata (C2). Details in the strategy report SETTINGS-VIEWS.md.
- [ ] 16.12. Views left out of 0.0.5 (words are in git history, commit 932d2f4): Frontends needs a `[[module]] packages` row (`recommended = true`) in scaffold.toml, rows for what can be installed (the module lists only what it installed, so the table is empty and no row menu can install) and `fs-module-packages` installed by hand; Permissions needs the scope `permit` served; Sounds needs `fs.sound` settings. The host does not draw the empty-state text of an empty table (owner: forms host).
- [ ] 16.12. Labels for `fs.look.compact`, `fs.look.font`, `fs.look.zoom` (the general page shows the technical label).
- [ ] 16.12. Before a tag: the module `fs-module-packages` door must refuse package.install/update/uninstall for a bot (person only); this page's comment says it is not enforced here. Owner: module packages.
- [ ] 16.12. Before a tag: the contract `packages` requirement of the page must reach the package `Requires:` and metainfo (blueprint reads form `[[requires]]`); today only the window host reads it. Owner: fs-blueprint.
- [ ] 21.12. Accounts and connections rows (identity login, mail, chat, stream targets) · Login is the identity of the door, full review; secrets only through the vault; rows not declared while the vault hold stands
- [ ] 21.12. Data places settings: where data lives (local, git, server), bindings for checklists and tasks, import and export folders, backup location · Storage choice human-only with full review; moving data needs explicit consent; remote place counts as distribution under the licence; backups encrypted
- [ ] 21.12. Declaration file format changed in 0.6.1 but kept version "0.1"; an older strict reader cannot tell; a format change must bump the file version
- [ ] 21.12. Duplicated layer words and bare silent state · Layer words are duplicated in two files; silent_state returns a bare String
- [ ] 21.12. Each program shows only its own settings · Every program shows its own settings; only the settings program shows all of them; a change in a program applies only to that program
- [ ] 21.12. Finish fs-settings as one of the central elements · fs-settings is one of the central elements and should be finished
- [ ] 21.12. First-run setup as nine tasks from a shipped task template: language and look, person profile, data place, account (optional), frontend, update channel, first programs, checklist binding (optional), backup location · Copied into the person's task list; done or skipped as outcomes; assignee is the person's profile
- [ ] 21.12. Formatting legacy in settings repo · Split the store rules file before the formatting debt in the settings repo can be cleared
- [ ] 21.12. Frontend choice per program · Each program gets a frontend setting (fs.shell.frontend) written through the settings value set
- [ ] 21.12. fs-blueprint check --drift warns: generated windows.yml changed and layout manifest missing (dropped in 10598eb because the program-code gate read it as Cargo)
- [ ] 21.12. German label Dieser Rechner · Change the German label to Diese Installation in the next text round
- [ ] 21.12. Global settings with per-setting lock · fs-settings changes settings across all programs and decides for each setting whether a program may change it; the lock sits in fs-settings, not in the declaration
- [ ] 21.12. Icon set, font, animation and sound as separate settings · They sit beside the theme, each with one interface per resource kind, visible in fs-settings
- [ ] 21.12. Import offers "hide this source" as a person's confirmed write · New imports would otherwise appear by default
- [ ] 21.12. Language and theme switchable at once in every program · Language and theme must be switchable in every program now
- [ ] 21.12. Latency budget as data, not a fixed number in a test · Measured on the reference machine, not on the CI runner
- [ ] 21.12. Layout: cells wrap letter by letter and the dropdown jumps while the change dialog is open · the value and frontend cells wrap while the dialog is open, and the dropdown opens only from the keyboard with a layout jump
- [ ] 21.12. Module settings can be declared global-only · A module may report settings that exist only globally (data storage, sync); these show locked in the program
- [ ] 21.12. Narrow columns wrap per letter · Column minimum width needs a contract change in forms
- [ ] 21.12. Notifications, quiet hours, keyboard shortcuts, accessibility (zoom, contrast)
- [ ] 21.12. Older CHANGELOG entries in forms and settings still keep German "Auf Deutsch" lines · not touched
- [ ] 21.12. Only choice-list settings can be changed · language, numbers, yes/no and free text cannot be changed; there are also no per-program values, lock, log, export, import or repair
- [ ] 21.12. Own resource folder in settings · A user adds an own resource folder (own icon, sound or theme set) in settings; it may not override system-wide sets
- [ ] 21.12. Owner must be passed to the settings core · The settings program must pass the owner to SettingsCore::new; this is code in a program repo and goes with the settings module cut
- [ ] 21.12. Privacy settings: profile kind filter as settings profile, who sees my profile, hide kinds and sources, AI participation visible
- [ ] 21.12. Profile facet counts must not reveal hidden profiles of other people · Counts only from what the asker may read; test row
- [ ] 21.12. Program menu entry for settings is greyed with the "coming" label · the menu line reads "kommt noch" and is disabled
- [ ] 21.12. Program repo still holds code, contrary to the zero-code rule · the settings program repo still has 55 Rust files and legacy crates; they must be deleted and replaced by the settings module
- [ ] 21.12. Reset button word · The reset dialog's button word is a German word; it needs a text object from the ConfirmAsk field
- [ ] 21.12. Server tab per module in settings · Each module gets a server tab: one or more DNS addresses, operation settings, and server health (works, and what it does)
- [ ] 21.12. Setting landing 1626c4fe · setting branch 1626c4fe to land only with a script
- [ ] 21.12. Settings catalog is empty · The settings program serves an empty catalog, so instance set and lock answer not-declared until a catalog exists
- [ ] 21.12. Settings declarations with one vocabulary · A setting declares `type = <key>` and limits; the four mapping chains in the settings rows and the settings declaration vocabulary (JSON-Schema words) go; time zone is written `time-zone` on the settings wire (FT-5, after the settings bundle lands)
- [ ] 21.12. Settings export and import, change log, repair and reset, locks
- [ ] 21.12. Settings first ordering and release sequence · queue planning, if-063, objects, comp-053, event; then table steps 3 to 9 with minor and tag steps; each only with verdict line
- [ ] 21.12. Settings for look: style, light, dark, system, font, icon set, motion, sound; theme package choice · Each row needs a consumer or is not declared; theme folder layout bug
- [ ] 21.12. Settings installs and configures foreign servers · Kanidm, Zentinel and Stalwart are set up through settings behind our own interface; our extra functions sit beside foreign code, never inside it
- [ ] 21.12. Settings labels show technical keys, and two stored settings are not read by any program · week-start and refresh-ms show raw keys; the research note says refresh-ms has a consumer and must be verified
- [ ] 21.12. Settings open only for installed program · Only an installed program may open the settings module; a folder run is refused by design; the packages source is undeclared in the scaffold
- [ ] 21.12. Settings owner filter and preference connection · settings answers per owner (default program.<name>, not module.*); the tasks frontend setting waits for the preference connection; the settings service S1 and S2
- [ ] 21.12. Settings package 0.0.4 must be tagged after the settings module release · the packaging requires the module at 0.8.1 and the tag-time gate reports version-unknown until that module tag exists; generated files differ from what the tool generates (started)
- [ ] 21.12. Settings package declares packages door and requires · tag conditions still open, and the RPM Requires line lacks the packages entry
- [ ] 21.12. Settings package fs-settings 0.0.2 Requires not bumped to module 0.8.0 (none of the packages requires module 0.8.0 yet)
- [ ] 21.12. Settings profile for format overrides · The `look.format` settings profile holds only the person's overrides (12 or 24 hour, first weekday, date order) with the locale default as parent; the host builds the show-how value once per window (joint answer Q2)
- [ ] 21.12. Settings program as manager template with owner tree and presets · owner tree of Global, Programs and Modules, presets, detail, scope choice, a "programs may change it" switch; frontends, permissions, themes and sounds are shown from their own modules
- [ ] 21.12. Settings program CI pin and acceptance · after the release tool pin rounds the CI and release pins must be raised and regenerated, starter 0.0.18 must be a published release, and the installed acceptance run done before the first tag
- [ ] 21.12. Settings program labels owned by declaring modules · the labels for the look style and shell settings must belong to whoever declares those settings; today only the settings page has them
- [ ] 21.12. Settings program metadata name · the generated metadata name reads "Settings settings"
- [ ] 21.12. Settings program setup card for shared form template · offer the settings panel as a template in the forms program, or apply the insert operation there, so the settings program becomes a short fill; the copy goes
- [ ] 21.12. Settings program shows a first picture · the settings window served by the module, with real values of all owners, German and English, one locked line with its reason
- [ ] 21.12. Settings program shows raw labels for look keys · the settings program shows raw label ids for the look keys (compact, font, zoom) instead of text
- [ ] 21.12. Settings program starter minimum 0.0.19 and components pin · after starter 0.0.19 is tagged the settings starter minimum and changelog move to 0.0.19; the optional components pin is a separate commit
- [ ] 21.12. Settings reach and write scope for the settings panel · the settings reach is not carried to writes yet and the owner filter must move when the list file goes
- [ ] 21.12. Settings release 3 and settings-060 · settings 060 commit 6471dfd5 without patch after interfaces 0.6.3 indexed, then components 0.6.0 as release three
- [ ] 21.12. Settings release 6 leak in closed panels · a leak in closed panels was fixed by the component patch; delta review gave YES with five conditions F1 to F5 (started)
- [ ] 21.12. Settings release held · the settings program is held from release until the open items M1 to M3 are closed; a words-only branch waits for review
- [ ] 21.12. Settings release R1 open proof: run the settings module service with its log, start settings with the scaffold catalog
- [ ] 21.12. Settings rpc crate move to fs-module-settings · fs-crates PR moves fs-settings-rpc out of rpc row to new row fs-module-settings; only after rpc 0.6.2 index; release 4 and 5 are one release with one allow line
- [ ] 21.12. Settings service profile and catalog data · the settings service loads the scaffold catalog (cli_db.rs:144, serve.rs:118-134); decision on the look group pending (decision needed)
- [ ] 21.12. Settings service serves all owners · The settings service must serve all owners including the owner-filtered fs.* entries and pack forms.json; priority request
- [ ] 21.12. Settings stored in the database behind a storage interface · Settings are no longer kept in settings.toml or instance.toml; the storage provider is fs-objects (ADR 0100)
- [ ] 21.12. Settings that are label-only · Most settings rows are label-only (no effect); each setting must name its consumer
- [ ] 21.12. Settings window in R1 proof 1 cannot change the theme or week start: a click only marks the row, no dialog or value.set · root cause not proven
- [ ] 21.12. Settings window reason column head is not translated
- [ ] 21.12. Settings window values show raw words light and standard · the value column shows the raw word instead of a label, both before and after the 0.0.4 release
- [ ] 21.12. Settings with an interface callable from outside · fs-settings must be finished and must expose its settings through a separate interface that other things can drive
- [ ] 21.12. Settings work packages ST-0 to ST-5 with owners · ST-0 stock of declared keys (first), ST-1 setting kinds, ST-2 look, ST-3 frontend, ST-4 forms for new kinds, ST-5 setup task list after the task work
- [ ] 21.12. Settings: three views and reset confirmation word · the settings page views and the word for the reset confirmation are not finished
- [ ] 21.12. Shown and hidden as one object in the trait, same as search
- [ ] 21.12. Source-identical republish is a security dependency · Settings 0.5.0 is a source-identical republish; if a real change ever lands in a 0.5.x patch, the settings-rpc crate is back in the security review path
- [ ] 21.12. Stand column empty for all changeable rows (after 0.0.22 too): either the packaged frontend or module does not map the State, or empty is by design; to clarify with settings owner (decision needed)
- [ ] 21.12. Style choice test: windows, admin, apple, craft, simple and standard styles picked and read at start without restart; admin and windows look the same (theme.toml files carry only id and text)
- [ ] 21.12. Superseded settings branch to delete · the older choices branch is to be deleted at landing
- [ ] 21.12. Surface size setting for the whole window · A setting "size of the surface" scales the whole window including the menu, for people who need larger text, matched to the system standard where one exists
- [ ] 21.12. Theme as a setting with global and per-program value · A program value overrides the global value; deleting the program value falls back to the global one
- [ ] 21.12. Time zone setting written as "other" · A time zone setting goes out as "other" and is drawn as plain text; the word has no kind
- [ ] 21.12. Update settings: ask, automatic or off · Program update behaviour is a setting; the default is to ask (modal: now, later, or always automatic)
- [ ] 21.12. Week start for calendars · Calendars do not read the week-start setting
- [ ] 21.12. Backup forms and settings page · forms backup-overview and backup-target and a page Sicherung in settings (fs.backup.*); the forgetting overview shows "in backups until ..." · proposed repo: fs-settings
- [ ] 21.12. Forgetting: retention setting in settings · Retention periods in the settings module: no admin lock over own data; a group sets the period of its data by its own rule
- [ ] 21.12. Settings contract: clears not honored in reads · reading and watching skip step 2b of the settings contract · proposed repo: fs-settings
- [ ] 21.12. Settings dialog declaration for settings commands · settings/catalog/commands.json has access and params but no label; each param lacks label, hint and group (plus choices, default, min, max, order where needed); each command lacks label (value.get, value.set, value.reset), as done for person and planning (contract a249f174); plus a flaky test in fs-settings-bin claims: the 10 second wait is too short under load, make it about 30 s
- [ ] 21.12. Settings page polish: reset button word, narrow columns that collapse, week start in calendars · Open items after the 10.12 release; the settings page reads badly until they are fixed.
- [ ] 21.12. Settings part 2: settings interface and settings stored in the database · Needs the fs-rpc v0.0.4 settings interface on its own main; settings must live in the database, not in files.
- [ ] 21.12. Settings screenshots tasks and groups are byte-identical · settings-tasks.png and settings-groups.png are the same file, because the extends relation does not change the picture; acceptance needs pictures of two real programs with the window open
- [ ] 21.12. Settings service check against declared kind · once the service has its catalog, writes are checked against the declared kind too · proposed repo: fs-settings
- [ ] 21.12. Settings service: reading is not filtered for other persons · only writing is checked; reading by another person passes unfiltered; fix at the next step · proposed repo: fs-settings
- [ ] 21.12. Settings shower fill (MT-4c) · Settings becomes a shower fill with field groups as one block; widen the shower one-block documentation line · proposed repo: fs-settings
- [ ] 21.12. Settings test on Windows · own_user_id must give the same text as Caller::id, else nobody can write · proposed repo: fs-settings
- [ ] 21.12. Settings: release workflow and scaffold file before the first tag · release.yml and scaffold.toml are missing, so the blueprint and release checks never run (see fs-release check workflow lines)
- [ ] 21.12. Settings: rights path before V1 · Today every connection of the same OS user (including an AI agent under that user) counts as a person; "only human" works only in the library
