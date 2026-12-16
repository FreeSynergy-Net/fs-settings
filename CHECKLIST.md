# Open work – fs-settings

These are the open items for this repo, moved here from the program checklist.

- [ ] Generated files windows.yml and packaging/layout/fs-settings-layout.toml are missing; the blueprint check warns.
- [ ] Requires fs-module-settings 0.7.1 or later, so module and program install in step; prevents an empty settings page.
- [ ] Settings page limits: week start read by no program, reset confirm wording, narrow columns wrap, no owner column.
- [ ] 16.12. INTERIM: the column-heading [[message]] copies (field-state, as in this repo) exist only because the host asks the dashed key first; when the host asks the module's own text key `settings.cmd.<name>` (or modules ship the dashed key) these [[message]] copies are deleted in the same go. Owner: forms host (C2, fs-kernel-forms crates/fs-forms-run/src/word_key.rs) + module owners.
- [ ] Views (branch settings-views-r1): fixed sample sources `look.sample`, `sound.sample`, `packages.sample`, `permit.sample` are needed so the Themes, Sounds, Frontends and Permissions views show their own rows (today Themes and Sounds show the general sample; Frontends shows generated words). Owner: forms testdata (C2). Details in the strategy report SETTINGS-VIEWS.md.
- [ ] 16.12. Views left out of 0.0.5 (words are in git history, commit 932d2f4): Frontends needs a `[[module]] packages` row (`recommended = true`) in scaffold.toml, rows for what can be installed (the module lists only what it installed, so the table is empty and no row menu can install) and `fs-module-packages` installed by hand; Permissions needs the scope `permit` served; Sounds needs `fs.sound` settings. The host does not draw the empty-state text of an empty table (owner: forms host).
- [ ] 16.12. Labels for `fs.look.compact`, `fs.look.font`, `fs.look.zoom` (the general page shows the technical label).
- [ ] 16.12. Before a tag: the module `fs-module-packages` door must refuse package.install/update/uninstall for a bot (person only); this page's comment says it is not enforced here. Owner: module packages.
- [ ] 16.12. Before a tag: the contract `packages` requirement of the page must reach the package `Requires:` and metainfo (blueprint reads form `[[requires]]`); today only the window host reads it. Owner: fs-blueprint.
