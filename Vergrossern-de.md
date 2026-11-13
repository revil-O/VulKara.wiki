# Vergrößern

![Vergrößern](images/screenshots/de/upscale.jpg)

Vergrößert ein Bild auf das 2- oder 4-Fache und fügt Details hinzu, mit Real-ESRGAN x4plus (64 MB, BSD-3, beim ersten
Einsatz heruntergeladen) über die ComfyUI-Runtime.

- **Vergrößern**: vorgegebene Kacheln ×1,5, ×2, ×2,2, ×2,5, ×3, ×3,5 und ×4 sowie ein Regler in Schritten von 0,1 für
  alles dazwischen. Das Modell arbeitet immer mit 4×; ein kleinerer Faktor verkleinert sein Ergebnis danach (sauberer
  als normales Vergrößern).
- Ein Bild mit mehr als 2048 px an der längeren Seite wird zuerst auf 2048 verkleinert; das Ergebnis ist trotzdem der
  gewählte Faktor mal dein Bild, bis zum Vierfachen des verkleinerten (der Hinweis zum Ergebnis sagt das).
- Die große Ansicht jedes Bildes hat einen Button **Vergrößern**, der das Bild hierher schickt.

### Verbessern: Fotowerkzeuge

![Verbessern](images/screenshots/de/enhance.jpg)

**Verbessern** (unter Bearbeiten) bearbeitet ein Foto mit kleinen Modellen auf diesem Mac: kein Prompt, kein
Diffusionsmodell, und jedes Ergebnis durchläuft wie jedes andere die Warteschlange, den Inhaltsfilter und den
Verlauf. Die Liste rechts zeigt jedes Werkzeug mit ein paar Worten und wo es läuft: **GPU** (die originalen
PyTorch-Gewichte über spandrel) oder **CPU** (ein ONNX-Modell), auf einem violetten oder petrolfarbenen Etikett. Seine
(i)-Plakette enthält den Rest: das Modell, was es im Einzelnen tut, Größengrenzen und Downloadgröße und unter einer
Linie die Lizenz, ihren Hinweis und die Quelle.

| Werkzeug | Was es tut | Läuft auf | Größe · Lizenz |
| --- | --- | --- | --- |
| **Schärfen (NAFNet)** | entfernt Unschärfe aus verwackelten oder leicht unscharfen Fotos | CPU | 92 MB · MIT |
| **Entrauschen (SCUNet)** | entfernt das Rauschen echter Fotos (hohe ISO, wenig Licht) | GPU | 72 MB · Apache-2.0 |
| **Vergrößern ×4 (SwinIR)** | vergrößert echte Fotos auf das Vierfache und stellt feine Details neu her; ein Bild mit mehr als 2048 px an der längeren Seite wird zuerst auf 2048 verkleinert (der Hinweis zum Ergebnis sagt das), sodass Ergebnisse höchstens 8192 px erreichen | GPU | 67 MB · Apache-2.0 |
| **JPEG-Bereinigung (FBCNN)** | entfernt die Blöcke und Säume starker JPEG-Kompression; ermittelt die Qualität selbst | GPU | 288 MB · Apache-2.0 |
| **Hintergrund entfernen (BiRefNet)** | das Hauptmotiv auf transparentem Hintergrund oder seine Maske | CPU | 115 MB · MIT |
| **Objekte auswählen (SAM 2.1)** | auf das klicken, was ausgewählt werden soll (⌥-Klick auf das, was nicht dazugehört) | CPU | 155 MB · Apache-2.0 |

- **Herunterladen** holt ein Werkzeug einmalig von seinem Herausgeber in einer festen, geprüften Version (ein Hugging-Face-Commit
  oder eine GitHub-Release-Datei mit ihrer Prüfsumme); alle sechs sind frei nutzbar, auch kommerziell. Das
  Papierkorb-Symbol legt ein installiertes Werkzeug in den Papierkorb. Die GPU-Werkzeuge brauchen die
  Diffusers-Runtime mit spandrel: Bei einer älteren Runtime wird das Update unter Einstellungen → Runtimes angeboten.
- **Stärke** mischt das Ergebnis von Schärfen, Entrauschen oder Vergrößern mit dem Original (100 % = nur das Ergebnis
  des Werkzeugs).
- **JPEG-Qualität** (JPEG-Bereinigung): *Automatisch* lässt das Werkzeug schätzen, wie stark das Bild komprimiert
  wurde. Kacheln 10–90 und ein Regler stellen sie von Hand ein: Eine niedrigere Qualität bereinigt kräftiger (Blöcke,
  Säume, aber auch feine Details), eine höhere sanfter.
- **Charakter** (Entrauschen): *Natürlich* bleibt nah am Foto; *Scharf* nutzt die GAN-Gewichte von SCUNet, knackiger,
  mit feiner Struktur, die dort erfunden wird, wo das Rauschen war. Scharf wird beim ersten Einsatz einmalig
  heruntergeladen (72 MB).
- **Charakter** (Vergrößern ×4): *Standard* ist SwinIR; *Natürlich (langsam)* nutzt 4xBHI_dat2_real von Philip
  Hofmann (CC BY 4.0), das die natürlichste Struktur erhält (Asphalt, Ziegel, Laub), aber etwa dreimal so lange braucht;
  bei stark verrauschten Bildern kann aus dem Rauschen ein feines Gitter werden, dort ist Standard besser. Es wird beim
  ersten Einsatz einmalig heruntergeladen (140 MB). Auf einem Mac mini mit 16 GB wurde ein Foto mit 512 px samt
  erstem Herunterladen in etwa 24 s zu 2048 px (MEASUREMENTS 7ce).

  ![Vergrößern ×4 mit Natürlich (langsam)](images/screenshots/de/enhance_natural.jpg)
- **Vergrößern** (Werkzeuge, die vergrößern, etwa Vergrößern ×4): dieselben vorgegebenen Kacheln und derselbe Regler
  wie auf der Seite „Vergrößern“; das Ergebnis ist so viel Mal so groß wie dein Bild.
- **Hintergrund entfernen**: *Transparent* ergibt ein PNG mit transparentem Hintergrund, *Maske* die Maske in Schwarz
  und Weiß.
- **Objekte auswählen**: Jeder Klick verfeinert die Auswahl, die über dem Bild erscheint (alles andere abgedunkelt).
  **Freistellen** und **Maske speichern** machen daraus ein Bild; **Im Inpainting bemalen** öffnet die Seite
  „Inpainting“ mit dem Bild und der Auswahl bereits als Maske gemalt, bereit zum Neumalen.
- **Modelldatei importieren**: andere Fotomodelle, sofern ihre Lizenz es erlaubt. PyTorch-Gewichte (.pth,
  .safetensors) laufen auf der GPU, wenn spandrel die Architektur kennt (ESRGAN, SwinIR, HAT, DAT, NAFNet, SCUNet,
  FBCNN, SPAN, OmniSR und andere; Farbbild hinein und heraus, Vergrößerung auf das 1-, 2-, 3-, 4- oder 8-Fache);
  .pth-Dateien werden gelesen, ohne Code auszuführen, den sie enthalten könnten. ONNX-Modelle laufen auf der CPU und
  werden vorher geprüft: ein Bild hinein (1 × 3 × Höhe × Breite), ein Bild heraus (gleich groß oder 2-, 3-, 4- oder
  8-mal größer) oder eine Maske, Werte 0–1 oder 0–255; Modelle mit eigenen Operatoren werden abgelehnt. Große Bilder
  werden in Kacheln bearbeitet.
- Ungefähre Zeiten auf einem M2 für ein Foto mit 768 × 768: JPEG-Bereinigung 2 s, Entrauschen 4 s, Hintergrund
  entfernen 8 s, Schärfen 15 s, Vergrößern ×4 35 s; ein Klick beim Auswählen ein paar Hundertstelsekunden.
