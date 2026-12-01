# Web-Keyboard Studio

Ein Keyboard mit 72 Tasten (C2–B7) und Noteneditor, der komplett im Browser läuft. Alles steckt in einer einzigen HTML-Datei, ohne Installation, Server oder Abhängigkeiten.

**▶ Direkt im Browser ausprobieren: https://cdro.github.io/WebKeyboard/**

Alternativ `index.html` herunterladen und lokal im Browser öffnen (Chrome, Edge, Firefox oder Safari).

## Funktionen

### Spuren
- **Beliebig viele Spuren** (Instrument oder Schlagzeug), untereinander im selben Takt und Tempo
- Jede Spur hat eigene Instrumente bzw. ein eigenes Schlagzeug-Kit und ein eigenes Notensystem
- **Spurleiste:** Klick wählt die Spur (die Klang-Leiste und alle Eingaben gelten dann für sie), Doppelklick benennt um, **M** = stumm, **S** = solo, Regler = Lautstärke der Spur, **⧉** = Spur duplizieren (mit Noten und Klang), ✕ = löschen (mit Rückfrage, rückgängig machbar)
- **Spuren verschieben:** Reiter am Griff **⠿** an eine andere Stelle ziehen oder **Alt+↑ / Alt+↓** für die aktive Spur. Die Reihenfolge im Notenblatt folgt sofort.
- Ein Klick in das Notensystem einer Spur macht sie ebenfalls aktiv. Stumme Spuren werden grau dargestellt.

### Schlagzeug
- **4 Kits** (pro Spur genau eines): Rock / Akustik, Elektronisch (808), Jazz (Besen), Percussion (Latin)
- Übliche Schlagzeug-Notation: jedes Instrument hat seine Position im System, Becken und Hi-Hat mit x-Köpfen, Bassdrum und Hi-Hat-Pedal mit Hals nach unten
- Eingabe über die **Pads** in der Klang-Leiste, die Tasten **A S D F …** (auf den Pads angezeigt), die Klaviertasten nach **General-MIDI-Belegung** (C2 = Bassdrum, D2 = Snare, F♯2 = Hi-Hat …) oder per Klick ins System
- Eine Schlagzeug-Note nach oben/unten ziehen wechselt das Instrument

### Klänge
- **13 Instrumente** in der Instrumenten-Leiste, nach Familien gruppiert: Piano, E-Piano, Orgel (Tasten) · Glockenspiel, Marimba (Mallets) · Retro Synth, Synth-Glocke (Synth) · Akustik, E-Clean, Crunch, Distortion, Palm-Mute (Gitarren) · Streicher (Orchester)
- **Layering:** Ein Klick schaltet ein Instrument zu oder ab, ein Doppelklick spielt nur dieses Instrument. Alle eingeschalteten Instrumente spielen jede Note zusammen. Beim Zuschalten erklingt ein kurzer Probeton.
- **Lautstärke pro Instrument:** Jedes eingeschaltete Instrument hat einen eigenen Regler.
- **Klang-Oktave** (Normal / +1 / +2, pro Spur): Spielt die Spur 1 oder 2 Oktaven höher. Das Notenbild ändert sich dabei nicht.
- **WAV-Export** des ganzen Stücks mit allen hörbaren Spuren (Menü **Datei**)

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
- **Kopieren, Ausschneiden, Einfügen** (Strg+C / X / V oder Buttons ✂ ⧉ 📋): Eingefügt wird ab dem Schreib-Cursor, mit allen Abständen. Noten aus einer Spur landen in der aktiven Spur, Noten aus mehreren Spuren wieder in ihren jeweiligen Spuren. Mehrmals Einfügen hängt hintereinander an.
- **Duplizieren** (Strg+D oder ×2): setzt eine Kopie direkt hinter die Auswahl. Beginnt die Auswahl am Taktanfang, rückt die Kopie taktweise weiter.
- **Taktleiste** oben im Notenblatt: Klick setzt den Schreib-Cursor (ohne Note), Doppelklick auf eine Taktnummer wählt den ganzen Takt in allen Spuren, Shift+Klick erweitert die Auswahl auf mehrere Takte.
- **→ In Spur…:** verschiebt die Auswahl in eine andere Spur gleicher Art.
- **Rückgängig / Wiederholen** (↶ ↷ oder Strg+Z / Strg+Y) für alle Änderungen an Noten und Notensystem, auch für Laden und „Alles löschen“
- **Alles löschen** im Menü **Datei**, mit Rückfrage

### Notensystem
Die Einstellungen der aktiven Instrumenten-Spur liegen im Fenster **⚙ Notensystem**:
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
| Strg/Cmd + C / X / V | Kopieren / Ausschneiden / Einfügen |
| Strg/Cmd + D | Auswahl duplizieren |
| Alt + ↑ / ↓ | aktive Spur nach oben / unten verschieben |
| Strg/Cmd + Z | Rückgängig |
| Strg/Cmd + Y oder Strg/Cmd + Shift + Z | Wiederholen |
| ? | Hilfe & Tastenkürzel |
| A S D F … (Schlagzeug-Spur) | Schlagzeug-Instrumente wie auf den Pads angezeigt |

## Dateiformat (JSON)

Im Menü **Datei** erzeugt **💾 Speichern** eine JSON-Datei, **📂 Laden** öffnet sie wieder. Ältere Formate werden automatisch umgewandelt:

| Version | Merkmale | Hinweis beim Laden |
|---|---|---|
| v4 | `items` mit `startTick`, Taktart in `timeSig` | wird umgewandelt |
| v5 | `events` mit `tick`, keine Versionsnummer | unverändert |
| v6 | wie v5, `version: 6` | Vorzeichen wurden in v6 nur angezeigt, aber nicht gespielt. Beim Laden wird die Tonhöhe passend zum Vorzeichen angepasst. |
| v7 | eine Spur | zusätzlich `sounds` (Layering), `soundVolumes` (Lautstärke je Instrument, 0–1), `octave` (Klang-Oktave), `staff` (Notensystem) und `staffManual` pro Note. Wird als eine Instrumenten-Spur geladen. |
| v8 | aktuelles Format | `tracks`: Liste der Spuren mit `id`, `name`, `kind` (`melodic`/`drums`), `sounds`, `soundVolumes`, `octave`, `kit`, `staff`, `mute`, `solo`, `volume`. Jede Note hat ein Feld `track`. Bei Schlagzeug-Noten ist `midi` die General-MIDI-Nummer des Instruments (36 = Bassdrum, 38 = Snare, 42 = Hi-Hat …). Fehlende Felder bekommen Standardwerte. |

Zeiteinheit: 1 Tick = 1/32-Note (Viertel = 8 Ticks). `midi` ist immer die klingende Tonhöhe.

## Beispiele

Im Ordner [`examples/`](examples/):

- `komposition-v4.json`, `komposition-v4-2.json`: zwei Varianten einer kurzen Melodie im alten v4-Format
- `mein-song-v7.json`: eine Weiterentwicklung der Melodie im Format v7, zwei Oktaven höher, mit Synth und Synth-Glocke im Layering, Staccato und Haltebögen
- `band-demo-v8.json`: zwei Takte mit drei Spuren – Melodie (Synth + Synth-Glocke), Distortion-Gitarre mit Powerchords (Violinschlüssel 8vb) und Rock-Schlagzeug

## Lizenz

[MIT](LICENSE)
