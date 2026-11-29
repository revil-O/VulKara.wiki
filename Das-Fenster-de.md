# Das Fenster

| Bereich | Was er tut |
| --- | --- |
| **Navigationsleiste** (links) | Gruppiert die Seiten, jede Gruppe in einem eigenen Farbton: *Start*; *Erstellen* (neue Bilder): Text, Bild, Leinwand, Video, Illusion; *Bearbeiten* (ein vorhandenes Bild): Inpainting, Verbessern, Vergrößern, Restaurieren, Scans, Entwickeln; *Werkzeuge*: Pose, LoRA, Training; *Bibliothek*: Modelle, Verlauf, Favoriten, Tipps. In einem Fenster, das dafür zu niedrig ist, wird die Leiste breiter und zeigt die Gruppen in zwei Spalten. Die Symbole unten öffnen Einstellungen, Protokolle, Änderungen, Lizenzen und Über. |
| **Arbeitsbereich** (Mitte) | Die Eingabe der Seite (Prompt, Bild, Leinwand) und darunter die Ergebnisse dieser Seite. Ein Ergebnis, dessen Datei gelöscht oder verschoben wurde, erscheint als *Datei fehlt*; <img src="images/icons/x.svg" width="14" height="14" alt="×"> entfernt es aus der Liste. |
| **Einstellungsbereich** (rechts) | Modell, Stil, Größe und alles andere, was das Ergebnis prägt. |
| **ⓘ** und **!** | Kleine orange Plaketten, deren Text sich öffnet, wenn der Zeiger darauf steht: **ⓘ** (ein Ring) ist reine Information, **!** (gefüllt) zeigt an, dass die App etwas anders als üblich macht, z. B. Werte, die vom Vorschlag des Modells abweichen, oder ein Modell, das per Streaming von der SSD läuft. |
| **Auftragsleiste** (unten) | Der laufende Auftrag: Fortschritt, Restzeit, Sekunden pro Schritt und **Abbrechen**. Vier Chips zeigen, was der Mac gerade tut: den Arbeitsspeicher, den VulKara und seine Engines belegen, CPU und GPU als Pegelanzeigen sowie die Caches für SSD-Streaming mit dem freien Platz auf ihrem Datenträger (orange unter 20 GB). Ein Klick darauf öffnet **Hardware**. **Warteschlange** öffnet die Liste aller Aufträge. |

Seiten bleiben erhalten, wenn du zwischen ihnen wechselst. Ein halb geschriebener Prompt ist noch da, wenn du
zurückkommst, ebenso eine Leinwand oder eine Pose. Jede Seite zum Erstellen merkt sich ihre Einstellungen auch über
einen Neustart hinweg.

### Die Warteschlange

- Aufträge laufen **einer nach dem anderen**, in der Reihenfolge, in der sie hinzugefügt wurden. Du kannst weitere
  Aufträge hinzufügen, während einer läuft.
- **Bilder** > 1 fügt pro Bild einen Auftrag hinzu. Die Seeds zählen vom gewählten Seed aus hoch, oder von einem
  zufälligen, sodass sich jedes Bild einer Serie erneut erstellen lässt.
- In der Warteschlange stoppt **Abbrechen** den laufenden Auftrag, und **Entfernen** nimmt einen wartenden oder
  fertigen Auftrag aus der Liste. **Erledigte entfernen** leert die Liste der fertigen Aufträge.
- Wenn der letzte wartende Auftrag fertig ist, spielt der Mac einen kurzen Ton. Das lässt sich unter Einstellungen →
  Inhalte → *Signalton abspielen, wenn die Warteschlange abgearbeitet wurde* ausschalten.
- Während ein LoRA trainiert wird, startet kein Auftrag.
- Das Schließen des Fensters hält die Aufträge nicht an: VulKara läuft mit seinem Symbol in der Menüleiste weiter (der
  laufende Auftrag, sein Fortschritt und wie viele warten; **VulKara öffnen**, **Monitor**, **Auf Update prüfen …**, **Einstellungen**).
  **VulKara beenden** (⌘Q oder im Menü des Symbols) beendet es samt Engines; ist der Fernzugriff an, bleibt die
  Fern-Weboberfläche bis dahin erreichbar, und das Menü des Symbols sagt es. **Einstellungen …** im App-Menü hat ⌘, .
