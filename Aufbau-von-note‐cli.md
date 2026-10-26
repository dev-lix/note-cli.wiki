# Aufbau von note-cli

`note-cli` ist ein Bash-Kommandozeilentool zum Verwalten einfacher Textnotizen.

## Dateien

- `note` – ausführbares Bash-Skript mit den Commands
- `README.md` – Installation und Verwendung
- `.gitignore` – schließt lokale Notizen und Systemdateien von Git aus
- `LICENSE` – Lizenz des Projekts

## Notizspeicher

Die Notizen werden lokal unter folgendem Pfad gespeichert:

```text
.notes/db/<hash>
```

Der Dateiname ist der SHA-256-Hash des Inhalts. Die Datei selbst enthält ausschließlich den Text der Notiz. Das Verzeichnis `.notes/` wird nicht in Git eingecheckt.

## Commands

```text
note add <text>
note list
note delete <hash>
```

- `add` erstellt den Hash und speichert die Notiz.
- `list` zeigt Hash und Inhalt aller gespeicherten Notizen.
- `delete` entfernt die Notiz mit dem angegebenen Hash.

## Branches

- `main` enthält `note add` und `note list`.
- `feature/delete` implementiert `note delete` und baut auf dem dritten Commit von `main` auf.
- `gh-pages` enthält die Landingpage des Projekts.
