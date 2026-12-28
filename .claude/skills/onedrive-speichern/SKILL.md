---
name: onedrive-speichern
description: Speichert fertige Ergebnisse im OneDrive des Nutzers in einem wählbaren Ordner (Standard: Anlagen/Claude/Cloud/<Projektname>/). Immer am Ende jeder abgeschlossenen Aufgabe verwenden, bei der Dateien erstellt oder geändert wurden, auch ohne ausdrückliche Bitte und bevor die Abschlussmeldung geschrieben wird. Ebenso verwenden, wenn der Nutzer "in OneDrive speichern", "sichern" oder "hochladen" sagt oder den Speicherordner in OneDrive wählen oder ändern will. Nicht verwenden, wenn keine Dateien entstanden sind.
---

# Ergebnisse in OneDrive speichern

Ziel: `<Zielordner>/<Projektname>/<Pfad relativ zum Projektordner>`

`<Projektname>` ist der Name des Git-Repositorys, sonst der Name des Projektordners.
Dateien außerhalb des Projektordners kommen direkt in den Projektordner auf OneDrive.

## Zielordner bestimmen

Der Zielordner ist ein Pfad ab dem OneDrive-Hauptverzeichnis, zum Beispiel `Dokumente/Claude`.
Es gilt die erste zutreffende Quelle:

1. Der Nutzer nennt für diese Aufgabe einen Ordner. Das gilt nur für dieses Mal.
2. `.claude/onedrive-speichern.txt` im Projekt (gilt für dieses Projekt, einziger dauerhafter Weg in der Cloud)
3. `~/.claude/onedrive-speichern.txt` (gilt für alle Projekte auf diesem PC)
4. Standard `Anlagen/Claude/Cloud`, wenn dieser Ordner in OneDrive schon existiert
5. Sonst den Nutzer einmal fragen, in welchen Ordner gespeichert werden soll, und die Wahl sichern

```bash
zielordner() {
  for k in ".claude/onedrive-speichern.txt" "$HOME/.claude/onedrive-speichern.txt"; do
    [ -f "$k" ] || continue
    z=$(grep -v '^[[:space:]]*\(#\|$\)' "$k" | head -n 1 | tr -d '\r' | tr '\\' '/' | sed 's|^[[:space:]/]*||; s|[[:space:]/]*$||')
    case "/$z/" in
      //|*/../*|*/./*|/[A-Za-z]:*) echo "UNGÜLTIG in $k"; return 1;;
    esac
    echo "$z"; return 0
  done
  echo "KEINE EINSTELLUNG"
}
zielordner
```

Bei `UNGÜLTIG` nicht speichern, sondern nachfragen.

**Ordner dauerhaft wählen oder ändern:** Sagt der Nutzer etwa "Speichere ab jetzt in
Dokumente/Claude", den Pfad als einzige Zeile in die Datei aus Punkt 3 schreiben, auf Wunsch
nur für ein Projekt in die aus Punkt 2. In der Cloud immer Punkt 2 nehmen und dazusagen, dass
die Datei committet werden muss, damit sie in neuen Sitzungen gilt. Vor dem Commit fragen.
Kennt der Nutzer den Pfad nicht, die vorhandenen Ordner auflisten und auswählen lassen. Bereits
gespeicherte Dateien bleiben am alten Ort.

Fehlende Ordner im gewählten Pfad anlegen und in der Meldung erwähnen.

## Feste Regeln

- In OneDrive nie etwas löschen, verschieben oder umbenennen.
- Nie `conflictBehavior: "replace"` verwenden. Überschrieben wird nur nach der Regel "Eigene oder fremde Datei".
- Nie `.env`-Dateien, Passwörter, Tokens oder API-Schlüssel hochladen, auch nicht geschwärzt oder in einem Archiv. Den gefundenen Wert nie ausgeben, nur den Dateinamen nennen.
- "Gespeichert" nur für Dateien sagen, die nach dem Schreiben geprüft wurden (siehe unten).

## 1. Dateien auswählen und prüfen

Nur Dateien nehmen, die in dieser Aufgabe erstellt oder geändert wurden, keine Hilfs- und
Testdateien. `git status --short -uall` hilft beim Erinnern, zeigt aber auch Änderungen des
Nutzers und keine bereits committeten Dateien.

Im Projektordner ausführen, relative Pfade zeilenweise übergeben:

```bash
pruefen() {
  while IFS= read -r f; do
    p=$(printf '/%s' "$f" | tr 'A-Z' 'a-z')
    case "$p" in
      */.git/*|*/node_modules/*|*/dist/*|*/build/*|*/out/*|*/target/*|*/.next/*|*/.nuxt/*|*/.cache/*|*/coverage/*|*/__pycache__/*|*/.venv/*|*/venv/*)
        echo "AUSGELASSEN (Ordner) $f"; continue;;
      */.env|*/.env.*|*.env|*.pem|*.key|*.p12|*.pfx|*.jks|*.keystore|*.kdbx|*/id_rsa*|*/id_ed25519*|*/.npmrc|*/.pypirc|*/.netrc|*/.git-credentials|*/credentials|*/credentials.*|*/secrets.*|*service-account*.json)
        echo "GESPERRT (Geheimnis) $f"; continue;;
    esac
    [ -f "$f" ] && [ ! -L "$f" ] || { echo "FEHLT/VERKNÜPFUNG $f"; continue; }
    if grep -aEq -e '-----BEGIN [A-Z ]*PRIVATE KEY|sk-[A-Za-z0-9_-]{20,}|gh[pousr]_[A-Za-z0-9]{30,}|github_pat_[A-Za-z0-9_]{30,}|(AKIA|ASIA)[A-Z0-9]{16}|AIza[A-Za-z0-9_-]{35}|xox[abprs]-[A-Za-z0-9-]{10,}|[sr]k_live_[A-Za-z0-9]{16,}|eyJ[A-Za-z0-9_-]{10,}\.eyJ[A-Za-z0-9_-]{10,}|://[^/ :@]+:[^/ @]+@' -- "$f"; then
      echo "GESPERRT (Geheimnis) $f"
    elif grep -aEiq -e '(passwor[dt]|passwd|secret|token|api[_-]?key)["'\'']?[[:space:]]*[:=][[:space:]]*["'\'']?[^[:space:]"'\'']{6,}' -- "$f"; then
      echo "ANSEHEN $f"
    else
      echo "OK $(wc -c < "$f" | tr -d ' ') $(sha256sum "$f" 2>/dev/null | cut -c1-64 || true) $f"
    fi
  done
}
printf '%s\n' "ordner/datei1.txt" "datei2.md" | pruefen
```

- `OK`: darf gespeichert werden (Ausgabe: Bytes, SHA-256, Pfad).
- `ANSEHEN`: Stelle prüfen. Nur Code oder ein Platzhalter: speichern. Echter Wert oder Zweifel: nicht speichern.
- `GESPERRT`: nicht speichern und melden.
- Fehlt `sha256sum` (macOS), `shasum -a 256` verwenden.

Die Prüfung sieht nicht in Office-Dateien, PDFs, Bilder und Archive hinein. Diese nur
speichern, wenn bekannt ist, dass sie keine Geheimnisse enthalten. Andere Build-Ordner des
Projekts (siehe `.gitignore`) ebenfalls auslassen.

## 2. Eigene oder fremde Datei

Im Projektordner auf OneDrive liegt `_claude-gespeichert.txt`, eine Zeile je Datei:
`<sha256>  <relativer Pfad>`. Existiert eine Zieldatei schon, ihren SHA-256 bestimmen:

| Zieldatei | Vorgehen |
|---|---|
| Inhalt gleich der neuen Datei | nichts tun, als "unverändert" melden |
| SHA-256 stimmt mit dem Eintrag in der Liste überein | eigene Datei, darf aktualisiert werden |
| kein Eintrag oder anderer SHA-256 | fremd oder vom Nutzer geändert: nicht überschreiben |

Bei fremden Dateien die neue Fassung daneben als `name (Claude JJJJ-MM-TT HHMM).ext`
speichern und das melden. Nach jedem erfolgreichen Speichern den Eintrag in der Liste
ergänzen oder ersetzen, die übrigen Zeilen behalten.

## 3. Speichern

Ist `CLAUDE_CODE_REMOTE` gleich `true`, läuft die Sitzung in der Cloud, sonst auf dem PC.

### Auf dem PC

OneDrive-Hauptverzeichnis suchen:

```bash
for d in "$OneDriveConsumer" "$OneDrive" "$HOME/OneDrive" "$HOME"/Library/CloudStorage/OneDrive*; do
  [ -n "$d" ] && [ -d "$d" ] && { echo "$d"; break; }
done
```

Nichts gefunden: den Nutzer nach dem Ordner fragen, keinen neuen OneDrive-Ordner erfinden.
Gibt es mehrere (privat und Arbeit) und der Zielordner liegt nur in einem davon, diesen nehmen.

Unterordner mit `mkdir -p` anlegen. Neue Dateien mit `cp -n` kopieren, `cp` ohne `-n` nur
für eigene Dateien nach Schritt 2. Danach mit `cmp` Quelle und Ziel vergleichen. Erst wenn
`cmp` keinen Unterschied meldet, ist die Datei gespeichert. Das Hochladen übernimmt der
OneDrive-Client, das lässt sich hier nicht prüfen.

### In der Cloud

Werkzeuge des Microsoft-365-Connectors verwenden (`mcp__Microsoft_365__...`, bei Bedarf
zuerst über ToolSearch laden). Fehlen sie oder scheitert die Anmeldung, deutlich sagen:
"Nicht in OneDrive gespeichert: Der Microsoft-365-Connector ist nicht verfügbar." Dann die
betroffenen Dateien nennen und keinen anderen Dienst als Ersatz benutzen.

1. `read_resource` mit `drive:///users/me` liefert die `driveId`.
2. Zielordner per Pfad lesen: `file:///{driveId}/<Zielordner>/<Projektname>`.
   Bei `NOT_FOUND` die fehlenden Ebenen einzeln mit `sharepoint_create_folder` anlegen
   (`conflictBehavior: "fail"`). Nur `NOT_FOUND` heißt "fehlt", bei anderen Fehlern abbrechen
   und melden.
3. Neue Datei: `sharepoint_upload_file` mit `parentItemId`, `conflictBehavior: "fail"`,
   `expectedBytes` und `contentBase64: "sha256:<SHA-256>:<absoluter Pfad>"`. Die App setzt
   den Dateiinhalt selbst ein.
   Eigene Datei aktualisieren: `sharepoint_update_file` mit `itemId` und `ifVersion`.
   Wird der Dateiverweis nicht angenommen, bei Textdateien stattdessen `content` verwenden.
4. Prüfen: die Datei mit `read_resource` und `?as=file` am Ende der URI zurücklesen und den
   SHA-256 (Feld `file.sha256` der Antwort) mit dem Original vergleichen. Kommt kein SHA-256 zurück, genügt bei
   Textdateien der gleiche Inhalt, sonst die gleiche Größe in der Ordnerliste. Dann in der
   Meldung sagen, dass nur Inhalt oder Größe geprüft wurde.
5. Zuletzt `_claude-gespeichert.txt` hochladen oder aktualisieren.

Grenze: etwa 7 bis 10 MB je Datei. Größere Dateien nicht zerteilen oder verkleinern, sondern
melden: "Zu groß für den Upload: <Datei> (<Größe>)". Bei Ratenbegrenzung kurz warten und
einmal wiederholen.

## 4. Melden

Kurz am Ende der Antwort, nur zutreffende Zeilen:

```
Gespeichert in OneDrive › <Zielordner>/<Projektname>/
- ordner/datei1.txt (neu)
- datei2.md (aktualisiert)
Unverändert: …
Nicht gespeichert: <Datei> – <Grund>
```

Klappt nur ein Teil, beides nennen. Klappt nichts, damit beginnen.
