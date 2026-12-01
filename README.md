# Web-Keyboard Studio

Ein Keyboard mit 72 Tasten (C2–B7) und Noteneditor, der komplett im Browser läuft. Alles steckt in einer einzigen HTML-Datei, ohne Installation, Server oder Abhängigkeiten.

**▶ Direkt im Browser ausprobieren: https://cdro.github.io/WebKeyboard/**

Alternativ `index.html` herunterladen und lokal im Browser öffnen (Chrome, Edge, Firefox oder Safari).

## Funktionen

### Klänge
- **9 Instrumente** in der Instrumenten-Leiste, nach Familien gruppiert: Piano, E-Piano, Orgel (Tasten) · Glockenspiel, Marimba (Mallets) · Retro Synth, Synth-Glocke (Synth) · Gitarre, Streicher (Saiten)
- **Layering:** Ein Klick schaltet ein Instrument zu oder ab, ein Doppelklick spielt nur dieses Instrument. Alle eingeschalteten Instrumente spielen jede Note zusammen. Beim Zuschalten erklingt ein kurzer Probeton.
- **Lautstärke pro Instrument:** Jedes eingeschaltete Instrument hat einen eigenen Regler.
- **Klang-Oktave** (Normal / +1 / +2): Spielt alles 1 oder 2 Oktaven höher. Das Notenbild ändert sich dabei nicht.
- **WAV-Export** des ganzen Stücks (Menü **Datei**)

### Noten schreiben
- Eingabe über die Klaviertasten, die Computertastatur (A–L, W/E/T/Y/U/O für die schwarzen Tasten) oder per Klick ins Notenblatt
- Notenwerte von 1/1 bis 1/32, punktiert, Staccato, Haltebögen, Pausen
- **Vorzeichen** ♯ ♭ ♮: verändern die Tonhöhe, die Note bleibt auf ihrer Linie
- **Akkorde** mit gemeinsamem Hals. Sekunden werden nach der üblichen Notensatz-Regel auf die andere Halsseite gesetzt.
- Zwei Stimmen (Stimme 2 in Blau, Hals immer nach unten)

### Bearbeiten
- Auswahl per Klick, Shift+Klick, Rahmen ziehen oder **Strg+A**
- Ausgewählte Noten per Drag & Drop verschieben, entlang der Notenlinien oder mit **Alt** in Halbtönen
- **Transponieren** über das Menü: ±½ Ton, ±1 Ton, ±½ Oktave (Tritonus), ±1 Oktave. Die Schreibweise wird dabei sinnvoll gewählt, zum Beispiel H + 1 Ton = C♯ und B + 1 Ton = C.
- **Rückgängig / Wiederholen** (↶ ↷ oder Strg+Z / Strg+Y) für alle Änderungen an Noten und Notensystem, auch für Laden und „Alles löschen“
- **Alles löschen** im Menü **Datei**, mit Rückfrage

### Notensystem
Die Einstellungen liegen im Fenster **⚙ Notensystem**:
- **Klaviersystem** (2 Systeme) oder **Einzelsystem**
- **Schlüssel pro System:** Violin, Bass, Alt, Tenor, Violin 8va, Violin 15ma (Glockenspiel), Violin 8vb (Gitarre). Der Schlüssel ändert nur die Darstellung, gespielt wird immer die echte Tonhöhe.
- **Trennpunkt** (C3–C5): Bis hierhin kommen Noten automatisch ins untere System.
- **System: Auto / Oben / Unten** (in der Werkzeugleiste): ordnet ausgewählte Noten fest einem System zu
- Das Notenblatt wächst bei sehr hohen oder tiefen Noten automatisch mit.

## Tastenkürzel

Die Übersicht gibt es auch in der App über **?**.

| Taste | Funktion |
|---|---|
| Leertaste | Abspielen / Stopp |
| A–L, W E T Y U O | Klaviertasten C4–D5 |
| ↑ / ↓ | Auswahl um ½ Ton transponieren |
| Shift + ↑ / ↓ | Auswahl um 1 Oktave transponieren |
| Alt + Ziehen | in Halbtönen verschieben |
| Strg/Cmd + A | alle Noten auswählen |
| Entf / Backspace | Auswahl löschen |
| Strg/Cmd + Z | Rückgängig |
| Strg/Cmd + Y oder Strg/Cmd + Shift + Z | Wiederholen |
| ? | Hilfe & Tastenkürzel |

## Dateiformat (JSON)

Im Menü **Datei** erzeugt **💾 Speichern** eine JSON-Datei, **📂 Laden** öffnet sie wieder. Ältere Formate werden automatisch umgewandelt:

| Version | Merkmale | Hinweis beim Laden |
|---|---|---|
| v4 | `items` mit `startTick`, Taktart in `timeSig` | wird umgewandelt |
| v5 | `events` mit `tick`, keine Versionsnummer | unverändert |
| v6 | wie v5, `version: 6` | Vorzeichen wurden in v6 nur angezeigt, aber nicht gespielt. Beim Laden wird die Tonhöhe passend zum Vorzeichen angepasst. |
| v7 | aktuelles Format | zusätzlich `sounds` (Layering), `soundVolumes` (Lautstärke je Instrument, 0–1), `octave` (Klang-Oktave), `staff` (Notensystem) und `staffManual` pro Note. Fehlende Felder bekommen Standardwerte. |

Zeiteinheit: 1 Tick = 1/32-Note (Viertel = 8 Ticks). `midi` ist immer die klingende Tonhöhe.

## Beispiele

Im Ordner [`examples/`](examples/):

- `komposition-v4.json`, `komposition-v4-2.json`: zwei Varianten einer kurzen Melodie im alten v4-Format
- `mein-song-v7.json`: eine Weiterentwicklung der Melodie im aktuellen Format, zwei Oktaven höher, mit Synth und Synth-Glocke im Layering, Staccato und Haltebögen

## Lizenz

[MIT](LICENSE)
