# Onedrive-Cloud

Ein Skill für [Claude Code](https://code.claude.com/docs), der fertige Ergebnisse in deinem OneDrive speichert.
Den Ordner [wählst du selbst](#speicherordner-wählen), Standard ist `Anlagen/Claude/Cloud/<Projektname>/`.

- **Auf dem PC** kopiert er in den lokalen OneDrive-Ordner.
- **In der Cloud** lädt er über den Microsoft-365-Connector hoch (etwa 7 bis 10 MB je Datei).
- Er löscht nichts und überschreibt keine fremden Dateien.
- Er sperrt `.env`-Dateien und erkannte Zugangsdaten und lässt `.git`, `node_modules` und Build-Ordner aus. In Office-Dateien, PDFs und Archive kann die Prüfung nicht hineinsehen.

## Installation

### Von Claude installieren lassen

Diesen Text in Claude Code einfügen, auf dem PC oder in der Cloud:

```
Installiere den Skill "onedrive-speichern" aus https://github.com/Yannickfa/Onedrive-Cloud

Quelle: https://raw.githubusercontent.com/Yannickfa/Onedrive-Cloud/main/.claude/skills/onedrive-speichern/SKILL.md

- Auf meinem PC: speichere die Datei unverändert als ~/.claude/skills/onedrive-speichern/SKILL.md
- In der Cloud: speichere sie als .claude/skills/onedrive-speichern/SKILL.md in diesem Repository
  und frag mich, bevor du committest oder pushst.

Lies die Datei vorher durch und sag mir kurz, was sie macht. Gibt es dort schon eine andere
Fassung, frag mich vor dem Überschreiben. Prüfe danach, ob mein OneDrive erreichbar ist: auf dem
PC der lokale OneDrive-Ordner, in der Cloud der Microsoft-365-Connector. Sag mir, was noch fehlt.

Frag mich zum Schluss, in welchem OneDrive-Ordner gespeichert werden soll, und stell ihn ein.
```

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

## Speicherordner wählen

Am einfachsten sagst du es Claude:

```
Speichere ab jetzt in OneDrive unter Dokumente/Claude
```

Oder du legst selbst eine Textdatei mit dem Pfad als einziger Zeile an, zum Beispiel `Dokumente/Claude`:

| Datei | Gilt für |
|---|---|
| `~/.claude/onedrive-speichern.txt` | alle Projekte auf deinem PC |
| `.claude/onedrive-speichern.txt` im Projekt | nur dieses Projekt, hat Vorrang. In der Cloud nötig und dort zu committen |

Der Pfad zählt ab dem OneDrive-Hauptverzeichnis. Darin entsteht je Projekt ein Unterordner. Ohne
Einstellung gilt `Anlagen/Claude/Cloud`, falls es den Ordner gibt, sonst fragt Claude einmal nach.
Bereits gespeicherte Dateien bleiben beim Wechsel am alten Ort. Ein Update des Skills ändert deine Wahl nicht.

## Voraussetzungen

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
