# Onedrive-Cloud

Ein Skill für [Claude Code](https://code.claude.com/docs), der fertige Ergebnisse in deinem OneDrive speichert:
`Anlagen/Claude/Cloud/<Projektname>/`

- **Auf dem PC** kopiert er in den lokalen OneDrive-Ordner.
- **In der Cloud** lädt er über den Microsoft-365-Connector hoch (etwa 7 bis 10 MB je Datei).
- Er löscht nichts und überschreibt keine fremden Dateien.
- Er sperrt `.env`-Dateien und erkannte Zugangsdaten und lässt `.git`, `node_modules` und Build-Ordner aus. In Office-Dateien, PDFs und Archive kann die Prüfung nicht hineinsehen.

## Installation

### Windows (PowerShell)

```powershell
$ziel = "$HOME\.claude\skills\onedrive-speichern"
New-Item -ItemType Directory -Force $ziel | Out-Null
Invoke-WebRequest "https://raw.githubusercontent.com/Yannickfa/Onedrive-Cloud/main/.claude/skills/onedrive-speichern/SKILL.md" -OutFile "$ziel\SKILL.md"
```

### macOS und Linux

```bash
mkdir -p ~/.claude/skills/onedrive-speichern
curl -fsSL https://raw.githubusercontent.com/Yannickfa/Onedrive-Cloud/main/.claude/skills/onedrive-speichern/SKILL.md -o ~/.claude/skills/onedrive-speichern/SKILL.md
```

Danach eine neue Claude-Code-Sitzung starten. Dieselben Befehle aktualisieren den Skill auch.

### Claude Code in der Cloud

1. `.claude/skills/onedrive-speichern/SKILL.md` unter demselben Pfad in dein eigenes Repository legen und committen.
2. Auf claude.ai den Microsoft-365-Connector verbinden und das Schreiben von Dateien erlauben.

## Voraussetzungen

- In deinem OneDrive gibt es im Hauptverzeichnis den Ordner `Anlagen`. Für einen anderen Ort die Pfade in der `SKILL.md` anpassen.
- Auf dem PC ist der OneDrive-Client eingerichtet. Unter Windows wird außerdem Git Bash (Git for Windows) gebraucht.

## Verwendung

Claude soll den Skill nach jeder Aufgabe, bei der Dateien entstanden sind, selbst starten. Garantiert ist das nicht. Von Hand geht es mit:

```
/onedrive-speichern
```

Zuverlässiger wird es mit dieser Zeile in deiner `CLAUDE.md`:

```
Nach jeder abgeschlossenen Aufgabe mit neuen oder geänderten Dateien den Skill "onedrive-speichern" ausführen.
```
