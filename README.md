# Web-Keyboard Studio

Ein Keyboard mit 72 Tasten (C2–B7) und Noteneditor, der komplett im Browser läuft. Alles steckt in einer einzigen HTML-Datei, ohne Installation, Server oder Abhängigkeiten.

**▶ Direkt im Browser ausprobieren: https://cdro.github.io/WebKeyboard/**

Alternativ `index.html` herunterladen und lokal im Browser öffnen (Chrome, Edge, Firefox oder Safari).

## Funktionen

### Klänge
- **9 Sounds:** Grand Piano, E-Piano (Rhodes), Retro Synth, Kirchenorgel, Glockenspiel, Synth-Glocke (FM), Marimba, Akustikgitarre, Streicher
- **Layering:** Im Sound-Feld lassen sich mehrere Sounds gleichzeitig auswählen. Ein Klick schaltet einen Sound an oder aus. Alle gewählten Sounds spielen dann jede Note zusammen.
- **Klang-Oktave:** Spielt alles 1 oder 2 Oktaven höher. Das Notenbild ändert sich dabei nicht.
- **WAV-Export** des ganzen Stücks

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

### Notensystem
- **Klaviersystem** (2 Systeme) oder **Einzelsystem**
- **Schlüssel pro System:** Violin, Bass, Alt, Tenor, Violin 8va, Violin 15ma (Glockenspiel), Violin 8vb (Gitarre). Der Schlüssel ändert nur die Darstellung, gespielt wird immer die echte Tonhöhe.
- **Trennpunkt** (C3–C5): Bis hierhin kommen Noten automatisch ins untere System.
- **System: Auto / Oben / Unten:** ordnet ausgewählte Noten fest einem System zu
- Das Notenblatt wächst bei sehr hohen oder tiefen Noten automatisch mit.

## Tastenkürzel

| Taste | Funktion |
|---|---|
| Leertaste | Abspielen / Stopp |
| A–L, W E T Y U O | Klaviertasten C4–D5 |
| ↑ / ↓ | Auswahl um ½ Ton transponieren |
| Shift + ↑ / ↓ | Auswahl um 1 Oktave transponieren |
| Alt + Ziehen | in Halbtönen verschieben |
| Strg/Cmd + A | alle Noten auswählen |
| Entf / Backspace | Auswahl löschen |

## Dateiformat (JSON)

Mit **💾 Speichern** wird eine JSON-Datei erzeugt, **📂 Laden** öffnet sie wieder. Ältere Formate werden automatisch umgewandelt:

| Version | Merkmale | Hinweis beim Laden |
|---|---|---|
| v4 | `items` mit `startTick`, Taktart in `timeSig` | wird umgewandelt |
| v5 | `events` mit `tick`, keine Versionsnummer | unverändert |
| v6 | wie v5, `version: 6` | Vorzeichen wurden in v6 nur angezeigt, aber nicht gespielt. Beim Laden wird die Tonhöhe passend zum Vorzeichen angepasst. |
| v7 | aktuelles Format | zusätzlich `sounds` (Layering), `octave` (Klang-Oktave), `staff` (Notensystem) und `staffManual` pro Note |

Zeiteinheit: 1 Tick = 1/32-Note (Viertel = 8 Ticks). `midi` ist immer die klingende Tonhöhe.

## Beispiele

Im Ordner [`examples/`](examples/):

- `komposition-v4.json`, `komposition-v4-2.json`: zwei Varianten einer kurzen Melodie im alten v4-Format
- `mein-song-v7.json`: eine Weiterentwicklung der Melodie im aktuellen Format, zwei Oktaven höher, mit Synth und Synth-Glocke im Layering, Staccato und Haltebögen

## Lizenz

[MIT](LICENSE)
