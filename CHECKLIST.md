# Open work – fs-settings

These are the open items for this repo, moved here from the program checklist.

- [ ] Generated files windows.yml and packaging/layout/fs-settings-layout.toml are missing; the blueprint check warns.
- [ ] Requires fs-module-settings 0.7.1 or later, so module and program install in step; prevents an empty settings page.
- [ ] Settings page limits: week start read by no program, reset confirm wording, narrow columns wrap, no owner column.
- [ ] 16.12. INTERIM: the column-heading [[message]] copies (field-state, as in this repo) exist only because the host asks the dashed key first; when the host asks the module's own text key `settings.cmd.<name>` (or modules ship the dashed key) these [[message]] copies are deleted in the same go. Owner: forms host (C2, fs-kernel-forms crates/fs-forms-run/src/word_key.rs) + module owners.
