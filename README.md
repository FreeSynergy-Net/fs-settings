# FreeSynergy Settings

**The settings program: one page that shows the settings declared on this computer and changes the ones that have a list of choices.**

This repository holds no code, only data: the blueprint (`scaffold.toml`), the page (`forms/settings.toml`) and its texts (German and English). The settings themselves, their rules and the database belong to the module [`fs-module-settings`](https://github.com/FreeSynergy-Net/fs-module-settings) (package `fs-module-settings`); the window is opened by `fs-starter` (0.10.0 or newer).

Status: **not released yet.**

## What the page does

A table of settings: name, group, key, value and, where a row cannot be changed, why. A second view, **Themes**, shows the look settings only. Activate a row to choose a new value from the module's list (for example the style). The row menu resets a setting to the default. Changes apply to all programs.

## Limits of the first release

- Only settings with a list of choices can be changed. Free text, numbers, yes/no and the language cannot be changed here yet.
- A program that is already open may need a restart before a new style applies.
- The choice of the frontend is stored, but `fs-starter` 0.0.18 does not read it yet.
- A program's own value beats the global one. This page cannot show or remove such per-program values yet.
- An administrator's lock does not stop a change made here yet (the person's service runs without the instance layer).
- Only this installed program is allowed to change settings by `fs-starter`, but the module itself still accepts global changes from any connection of the same operating system user, until a later release. This is no protection wall.
- Settings that programs and modules declare appear with their technical label, not yet with a readable name.
- Linux packages only.
- Views for frontends, permissions and sounds are not in this release (see `CHECKLIST.md`). The frontends view will need the module `fs-module-packages`; the package of this program does not require it, so it has to be installed by hand.

## The old Rust program

Until December 2026 this repository was a Rust program (service and command line). It was never released. Its last state is kept unchanged on the branch [`archive/legacy-rust-2026-12`](https://github.com/FreeSynergy-Net/fs-settings/tree/archive/legacy-rust-2026-12) (commit `871c4d21`); it is replaced by `fs-module-settings`. Old descriptions and test notes are in `docs/legacy/`.

What the old program could and neither the module nor this page can yet:

- the administrator words `instance show | set | clear | lock | unlock | log`, and the example script that used them
- export and import of settings as TOML or JSON
- the word `repair` for a broken database (the module has the code, but no command)
- the one-time import of the old language files and of the frontend choice of fs-tasks

## Open

- The page is the same as `forms/settings/S-F1-liste.toml` of fs-forms (plus names for the framework's settings): a template there would let this file be a short fill.

## About the AI help

This repository is written with the help of Claude (Anthropic), an AI. The commits say so (`Co-Authored-By`).

Licence: MIT OR Apache-2.0.

## Auf Deutsch

**Das Einstellungs-Programm: eine Seite, die die auf diesem Rechner angemeldeten Einstellungen zeigt und die mit einer Auswahlliste ändert.** Hier liegt kein Code, nur Daten. Die Einstellungen gehören dem module `fs-module-settings`, das Fenster öffnet `fs-starter` (ab 0.10.0). Stand: **noch nicht veröffentlicht.**

Grenzen der ersten Version: Ändern lassen sich nur Einstellungen mit Auswahlliste (freier Text, Zahlen, Ja/Nein und die Sprache noch nicht). Ein offenes Programm braucht für einen neuen Stil eventuell einen Neustart. Die Frontend-Wahl wird gespeichert, aber noch nicht gelesen. Ein eigener Wert eines Programms gilt vor dem globalen und ist hier noch nicht sichtbar. Eine Sperre der Verwaltung hält eine Änderung hier noch nicht auf. `fs-starter` erlaubt das Ändern nur diesem Programm, das module selbst nimmt aber bis zu einer späteren Version globale Änderungen von jeder Verbindung desselben Betriebssystem-Benutzers an; das ist keine Schutzmauer. Einstellungen von Programmen und modules haben noch ihren technischen Namen. Nur Linux-Pakete.

Das alte Rust-Programm (nie veröffentlicht) liegt unverändert auf dem Branch `archive/legacy-rust-2026-12` und ist durch `fs-module-settings` ersetzt. Noch nirgends wieder da: die Verwaltungs-Wörter `instance ...`, Export und Import als TOML/JSON, das Wort `repair` und die einmalige Übernahme alter Dateien.

Mit Hilfe von Claude (KI, Anthropic) geschrieben.
