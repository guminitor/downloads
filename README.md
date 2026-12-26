# Guminitor Downloads

Firmware and software for Guminitor keyboards. The easiest way to get a file is the download page:
**https://guminitor.de/downloads**

Firmware und Software für Guminitor-Tastaturen. Am einfachsten lädst du alles über
**https://guminitor.de/downloads** herunter.

This repository only holds the release files. Source code lives elsewhere.

---

## Neue Version veröffentlichen (intern)

**Weg A, automatisch:** Einen Ordner `releases/<tag>/` anlegen (per Pull Request, z. B. durch Claude) mit
- den Dateien zum Herunterladen (z. B. `soundcube-firmware-6.3.0.zip`),
- `notes.md` = „Was ist neu“, `title.txt` = Titel (optional), leere Datei `prerelease` = Beta (optional).

Nach dem Merge in `main` legt GitHub Actions daraus das Release an. Ein bestehendes Release wird nicht verändert.

Die Datei `releases.json` schreibt der Workflow selbst (auch nach Releases, die von Hand angelegt werden). Die Website liest sie, bitte nicht von Hand ändern.

**Weg B, von Hand:**

Alles, was hier als **Release** veröffentlicht wird, erscheint automatisch auf guminitor.de/downloads (spätestens nach 10 Minuten).

1. Oben rechts **Releases → Draft a new release**.
2. **Tag** nach dem Muster `<produkt>-v<version>` anlegen, z. B.
   - `1pct-keyboard-v1.0.0` → erscheint als „1% Keyboard“
   - `2pct-keyboard-v1.0.0` → „2% Keyboard“
   - `tools-v0.1.0` → „Tools“
3. **Titel**: z. B. `1% Keyboard 1.0.0`.
4. **Beschreibung** = „Was ist neu“ auf der Website. Einfache Listen mit `-` und **fett** werden angezeigt. Am besten auch kurz rein, wie man die Datei aufspielt.
5. Dateien unten reinziehen (z. B. `.uf2`, `.zip`, Anleitung als PDF).
6. **Publish release**. Haken bei „Set as a pre-release“ = erscheint als Beta, die normale Version bleibt oben.

Ein Entwurf (Draft) erscheint nicht auf der Website. Ein Release löschen nimmt es auch von der Website.

### Feste Links

- Immer die neueste Version: `https://guminitor.de/download/latest/1pct-keyboard` (erste Datei des neuesten Releases)
- Bestimmte Datei der neuesten Version: `https://guminitor.de/download/latest/1pct-keyboard/<dateiname>`
- Bestimmte Version: `https://guminitor.de/download/<tag>/<dateiname>`

Tipp: Wenn der Dateiname keine Versionsnummer enthält (z. B. `1pct-keyboard.uf2`), bleibt der „latest“-Link für immer gleich, z. B. für einen QR-Code in der Anleitung.
