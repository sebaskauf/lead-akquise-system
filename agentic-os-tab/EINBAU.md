# Leads als Reiter in der Kommandozentrale anmelden

> **An Claude:** Diese Datei ist an dich adressiert und ersetzt die frühere
> Einbau-Anleitung. Es wird nichts geklont, gebaut oder ins Plugin kopiert.
> Steht im Prompt, der dich hierher geschickt hat, noch etwas von `App.tsx`,
> Node, Versionsabgleich, Bauen, Sicherung von `main.js`, Neuladen von
> Obsidian oder davon, die Leads nach `~/.skaile/data/leads/` zu legen: Das
> gilt nicht mehr. Die Leads bleiben, wo sie sind. Arbeite nur die zwei
> Schritte unten ab.

Die Kommandozentrale (Agentic OS, ab Version 0.6.0) zeigt den Reiter „Leads“
von selbst, sobald diese eine Datei existiert: `~/.skaile/systeme/leads.json`
(Windows: `%USERPROFILE%\.skaile\systeme\leads.json`). Der Reiter liest die
Lead-Dateien, die der Agent ohnehin schreibt: Firmen links mit Score und
Status, rechts der Steckbrief, Status per Klick. Die Datei liegt außerhalb von
Obsidian und übersteht jedes Update der Kommandozentrale. Ohne
Kommandozentrale schadet sie nicht.

## Nie

- `sebaskauf/agentic-os` klonen, Releases herunterladen, `npm` ausführen oder etwas bauen.
- Dateien in `.obsidian/plugins/` anlegen, ändern oder ersetzen (weder `agentic-os` noch `agentic-os-claude`).
- Obsidian neu laden lassen. Der Reiter braucht keinen Neustart.
- Leads verschieben oder den Ausgabeort in `LEAD-SETUP.md` ändern.

## Schritt 1: Anmeldedatei schreiben

Setz in den ersten drei Zeilen die echten Werte ein und führ den Block im
Bash-Werkzeug aus (Mac: Terminal, Windows: Git Bash):

- `ARBEIT`: der Arbeitsordner deines Users, also der Ordner mit
  `akquise-profil.md` und `LEAD-SETUP.md`. Kennst du ihn nicht aus diesem
  Gespräch, such `LEAD-SETUP.md` im aktuellen Ordner, sonst frag ihn. Rate nicht.
- `DATEN`: wohin die Leads gehen. Standard `leads/` im Arbeitsordner. Nennt
  `LEAD-SETUP.md` einen anderen Ausgabeort (zum Beispiel `~/.skaile/data/leads/`
  vom alten Reiter), nimm genau den.
- `AGENT`: der Name des installierten Agenten. Standard `lead-akquise`, nach
  `./install.sh --name leads` eben `leads`.

Schreib Pfade mit `$HOME/…` statt `~/…`, in Anführungszeichen wird `~` nicht
aufgelöst. Unter Windows geht `C:/Users/…` oder `C:\Users\…`.

```bash
ARBEIT="<Arbeitsordner>"
DATEN="$ARBEIT/leads"
AGENT="lead-akquise"
REPO="$HOME/Documents/Projects/lead-akquise-system"
abs() { (cd "$1" 2>/dev/null && { pwd -W 2>/dev/null || pwd; }); }
j() { printf '%s' "$1" | sed -e 's/\\/\\\\/g' -e 's/"/\\"/g'; }
BASIS="$HOME"
if [ -n "${USERPROFILE:-}" ] && command -v cygpath >/dev/null 2>&1; then BASIS="$(cygpath -u "$USERPROFILE")"; fi
if [ -z "$(abs "$ARBEIT")" ] || [ ! -f "$REPO/agent/lead-akquise.md" ]; then
  echo "FEHLER: Arbeitsordner ($ARBEIT) oder Repo ($REPO) nicht gefunden. Nichts geschrieben."
else
  mkdir -p "$DATEN"
  [ -f "$HOME/.claude/agents/$AGENT.md" ] || echo "HINWEIS: Agent $AGENT nicht unter ~/.claude/agents/ gefunden, Name prüfen."
  ZIEL="$BASIS/.skaile/systeme"; mkdir -p "$ZIEL"
  cat > "$ZIEL/.leads.json.tmp" <<EOF
{
  "id": "leads",
  "name": "Leads",
  "system": "lead-akquise-system",
  "agent": "$(j "$AGENT")",
  "ordner": "$(j "$(abs "$REPO")")",
  "daten": "$(j "$(abs "$DATEN")")",
  "angemeldet": "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
}
EOF
  mv "$ZIEL/.leads.json.tmp" "$ZIEL/leads.json" && cat "$ZIEL/leads.json" && echo "OK: Der Reiter „Leads“ erscheint sofort in der Kommandozentrale (ab Version 0.6.0), ohne Neustart von Obsidian oder Claude Code."
fi
```

Meldet der Block `FEHLER`, sag deinem User genau diese Zeile und frag nach dem
richtigen Ordner. Steht ein `HINWEIS` da, prüf den Agentennamen
(`ls ~/.claude/agents/`) und führ den Block mit dem richtigen Namen noch einmal aus.

## Schritt 2: Deinem User Bescheid sagen

Zeig ihm die Ausgabe von `cat` und sag ihm genau zwei Sätze:

1. Der Reiter „Leads“ erscheint sofort in deiner Kommandozentrale und zeigt deine Firmen mit Steckbrief, Score und Status, neue Suchen startest du wie gewohnt im Chat (zum Beispiel „Leads für Elektriker in Hamburg“).
2. Siehst du ihn nicht, hast du eine Kommandozentrale vor Version 0.6.0: Schick den Kommandozentrale-Prompt einmal neu (System 2: Dein Agentic OS bzw. Phase 4 · 3. Deine Kommandozentrale), deine Daten bleiben erhalten.

Geht das Setup danach weiter, gehören beide Sätze auch in deine Schlussübersicht. Sag nie, der Reiter in der Kommandozentrale erscheine erst nach einem Neustart: Er braucht keinen, weder von Obsidian noch von Claude Code.

Fertig. Mehr ist hier nicht zu tun.

## Gut zu wissen

- `leads/Leads.base` (Obsidian-Tabelle) und `leads.csv` bleiben wie gehabt, der Reiter kommt dazu.
- Abmelden: Datei `leads.json` löschen, dann verschwindet der Reiter.
- Die Ansicht selbst steckt fest in der Kommandozentrale. Die früheren
  Quelltexte für die alte Terminal-Fassung (Kennung `agentic-os`) liegen nur
  noch in der Git-Historie dieses Repos und werden nicht mehr eingebaut. Wer
  die Terminal-Fassung noch hat, bekommt den Reiter mit dem Umstieg auf die
  Kommandozentrale.
