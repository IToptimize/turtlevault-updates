# turtlevault-updates

Public host for **Firefox automatic updates** of the Turtle Vault add-on (`turtle-vault@turtlevault.dk`), served by
GitHub Pages at `https://updates.itoptimize.dk`.

Contents:
- `updates.json` — Firefox update manifest (every published version, newest included; older entries are kept).
- `xpi/turtle-vault-<version>.xpi` — the package exactly as signed by addons.mozilla.org, plus `.sha256`.
- `releases/<version>.md` — approved release notes.

Only the signed package, its hash and the approved notes are published. The source code lives in a private
repository. Files here are written exclusively by the `Publish add-on update` workflow of that repository after an
explicit approval; nothing is pushed on a plain version tag.
