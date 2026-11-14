# KI-Leinwand

![KI-Leinwand](images/screenshots/de/canvas.jpg)

Eine endlose Fläche, auf der Bilder gemalt, erweitert und übermalt werden. Der orange **Rahmen** markiert, wo das
nächste Bild erscheint. Was **Erstellen** tut, hängt davon ab, was im Rahmen liegt:

| Im Rahmen | Ergebnis |
| --- | --- |
| nichts | ein neues Bild |
| teilweise ein Bild | der leere Teil wird so gefüllt, dass er das Bild fortsetzt (Outpainting) |
| ein Bild mit Maskenstrichen | der maskierte Teil wird neu gemalt |
| ein Bild ohne Maskenstriche | eine Variation (mit **Veränderung** 0,1–0,9) |

Der Bereich rechts erklärt immer, welcher dieser Fälle eintritt.

**Werkzeuge und Tasten:**

| | |
| --- | --- |
| **Verschieben** (V) | Ziehe ein Bild, um es zu verschieben. Ziehe eine Ecke des ausgewählten Bildes, um seine Größe zu ändern: Die gegenüberliegende Ecke bleibt, und die Proportionen bleiben erhalten (⇧ gedrückt halten für freie Proportionen); die Größe steht darunter. Ziehe den Rand des Rahmens oder eine leere Stelle darin, um den Rahmen zu verschieben (er rastet auf 8 px ein). Ziehe auf einer leeren Fläche, um die Ansicht zu verschieben. |
| **In den Rahmen einpassen** | Macht das ausgewählte Bild so groß, wie es in den Rahmen passt, zentriert, mit erhaltenen Proportionen. |
| **Rahmenecken** | Die runden Griffe an den Ecken des Rahmens ändern seine Größe frei: Die gegenüberliegende Ecke bleibt, die Seiten rasten auf 64 px ein, von 256 bis 2048 px und höchstens doppelt so viele Pixel wie beim Modell (SDXL: etwa 2 Megapixel), damit ein Mac mit 16 GB mithält. Der Rahmen zeigt dann *frei*; ein Seitenverhältnis-Button setzt die Größe neu. |
| **Maskenpinsel** (B) | Male im Rahmen den Teil, der neu gemalt werden soll. Die Pinselgröße ist 8–200. |
| Scrollen / Zusammenziehen, ⌘-Scrollen | Scrollen verschiebt die Ansicht; Zusammenziehen/Aufziehen oder ⌘-Scrollen zoomt (5 %–400 %). |
| ⌫ | Entfernt das ausgewählte Bild. |
| ⌘Z | Widerrufen (bis zu 50 Schritte). |
| **Alles zeigen** | Passt die Ansicht an alle Bilder an. |

- **Bild hinzufügen** legt ein Bild an den Rahmen, ausgewählt in der Bildauswahl (aus dem Verlauf oder vom
  Datenträger).
- Unter der Fläche zeigt eine Reihe die Warteschlange und die letzten Ergebnisse dieser Seite, wie auf den anderen
  Seiten: einen wartenden oder laufenden Auftrag mit Fortschritt, ein fertiges Bild zum Öffnen in der großen Ansicht.
  Ein fertiges Bild erscheint außerdem auf der Fläche, dort wo der Rahmen war.
- **PNG exportieren** speichert alle Bilder als eine PNG-Datei.
- **Rahmen** legt die Proportionen fest: 1:1, 3:4, 4:3, 16:9 oder 9:16, oder ziehe an den Ecken des Rahmens für jede
  beliebige Größe.
- Zum Erweitern braucht es ein SDXL-, SD 3.5-, FLUX.1-, Chroma- oder Z-Image-Modell oder ein Inpainting-Modell. Andere
  Modelle sind mit *(nur neue Bilder)* markiert.
- **Erweitern mit FLUX.2 [klein] 4B** nimmt die Outpaint-LoRA von fal (73 MB, beim ersten Mal geladen): Der neue Teil
  setzt Linien, Licht und Personen des Bildes fort, auch eine vom Rand angeschnittene Person. Das Bild selbst bleibt
  pixelgenau, nur der neue Teil wird gemalt; ein Prompt ist freiwillig und wird an den der LoRA angehängt. Etwa
  105–125 s und 10 GB auf einem Mac mini mit 16 GB. Sehr breite Ränder (ein Viertel des Bildes an jeder Seite) können
  in der Farbe abweichen. Ist FLUX.2 [klein] 9B gewählt, läuft das Erweitern ohne eigene LoRAs mit einem installierten
  klein 4B und der LoRA (9B ließ den Rand in 7 von 10 Testbildern verschmiert); die Notiz des Auftrags sagt das. Mit eigenen LoRAs oder
  ohne klein 4B erweitert 9B selbst, ohne verschmierten Rand.

  ![Erweitern mit FLUX.2 [klein] 4B](images/screenshots/de/canvas_extend.jpg)
- Die Leinwand samt ihren Bildern, Ansicht, Prompt und Modell bleibt über einen Neustart hinweg erhalten.
