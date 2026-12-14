# Open work – fs-settings

These are the open items for this repo, moved here from the program checklist.

- [ ] Generated files windows.yml and packaging/layout/fs-settings-layout.toml are missing; the blueprint check warns.
- [ ] Requires fs-module-settings 0.7.1 or later, so module and program install in step; prevents an empty settings page.
- [ ] Settings page limits: week start read by no program, reset confirm wording, narrow columns wrap, no owner column.
- [ ] 14.12. First-start `me` form shows the raw id `person.cmd.me-create` as title and heading and has no input: the text exists in fs-module-person (`texts/en.mf2` line 48, `de.mf2` line 48) but the installed person 0.5.0 package carries 1.5 KB of packed texts without it, so it is a module release (0.7.0 line packs the words) plus the missing input field of the form (owner: fs-module-person / fs-kernel-starter first-start form). No text to add in this repo.
