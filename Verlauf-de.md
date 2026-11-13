# Verlauf

![Verlauf](images/screenshots/de/history.jpg)

Jeder fertige Auftrag, der neueste zuerst, mit allen seinen Einstellungen. Ein Bild, das nicht mehr dort liegt, wo es
gespeichert wurde (andere Platte, verschobener Ordner), wird über seinen Namen im Ordner `pictures` des Verlaufs oder
im Bilderordner wiedergefunden; der Verlauf merkt sich dann den neuen Pfad (Ergebnisse und Favoriten; die Datei davor bleibt als
`entries.jsonl.before-repair-<Datum>` erhalten).

- **Suchen** findet Wörter in Prompts, Modellnamen und Bezeichnungen.
- **Auswählen**: Ein Klick wählt einen Eintrag aus, ⌘-Klick fügt einen hinzu oder nimmt ihn heraus, ⇧-Klick wählt einen
  Bereich, ⌘A wählt alle und Esc hebt die Auswahl auf.
- **Öffnen**: Doppelklick, ↩ oder die Leertaste öffnet die große Ansicht.
- **⌫** legt die ausgewählten Einträge nach einer Rückfrage **in den Papierkorb**, samt ihren Dateien.

Das Feld eines einzelnen Eintrags zeigt das Bild groß (bis zur halben Fensterbreite; ein Bild im Hochformat nur so hoch wie ein quadratisches) und darunter im linken Drittel alle
seine Tasten untereinander: **Favorit**, **Speichern unter**, **Im Finder anzeigen**, **Teilen** und **Bild kopieren** für
jedes Bild, dann die drei Tasten des Eintrags. Daneben stehen, durch eine Linie getrennt, die Einstellungen, dann Prompt und negativer Prompt unter eigenen Überschriften.
Sie bleiben stehen, auch während die große Ansicht offen ist. **Laufzeit** zeigt, wie lange der Auftrag lief (mit Laden),
und seine Sekunden pro Schritt (Einträge ab 0.7.10): ein Bild, das viel länger brauchte als die vorigen, fällt so auf.

- **Diese Einstellungen verwenden** übernimmt Prompt, Modell, Stil, Größe, Seed, LoRAs und alle anderen Einstellungen
  wieder in die Seite, von der der Auftrag kam. Das Modell wird auch dann wiedergefunden, wenn sein Ordner verschoben
  wurde.
- **Eintrag entfernen** nimmt den Eintrag aus dem Verlauf; die Dateien bleiben.
- **In den Papierkorb legen** entfernt den Eintrag und legt seine Dateien in den Papierkorb von macOS.

**Teilen** öffnet das Teilen-Menü von macOS: Mail, Nachrichten, AirDrop und jede App, die sich dort anbietet, etwa
WhatsApp oder Telegram. **Bild kopieren** legt das Bild in die Zwischenablage, um es in jede App einzufügen, auch in
Signal oder Threema.

Der Verlauf liegt in einem eigenen Ordner, der sich in den Einstellungen ändern lässt.

### Favoriten

![Favoriten](images/screenshots/de/favorites.jpg)

Jedes Bild hat in seiner linken oberen Ecke ein kleines **Herz**, in den Ergebnissen der Seiten und im Verlauf. Es
erscheint, wenn der Zeiger über dem Bild ist; ein Klick markiert das Bild als Favorit, und das Herz bleibt, gefüllt.
Ein weiterer Klick nimmt die Markierung wieder weg. Hat ein Auftrag mehrere Bilder erstellt, wird jedes einzeln
markiert; im Feld des Verlaufs hat jedes Bild seine eigene Taste **Favorit**.

Die Seite **Favoriten**, ein eigener Eintrag in der *Bibliothek* der Navigationsleiste, zeigt nur die markierten Bilder, die neuesten zuerst, und funktioniert wie der Verlauf:
Suche, Auswahl, große Ansicht und Feld sind dieselben. Ein Bild, dessen Herz entfernt wird, verschwindet von der Seite.
Die Markierungen werden mit dem Verlauf gespeichert, ein entfernter Eintrag nimmt seine Favoriten also mit.
