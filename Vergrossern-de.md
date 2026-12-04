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
| **Stürzende Linien** | richtet die stürzenden Linien von Gebäuden gerade, die von unten oder oben fotografiert wurden, ohne Modell; die leeren Ecken werden abgeschnitten. **Stärke** bestimmt, wie weit (70–90 % wirken oft natürlicher). Ein Foto ohne klare Senkrechten oder fast senkrecht nach oben aufgenommen bleibt, wie es ist | CPU | eingebaut · VulKara |
| **Horizont** | richtet ein schiefes Foto gerade (Horizont, Ufer, Gebäude), ohne Modell. **Automatisch** misst die Schieflage aus den langen Linien des Fotos; ausgeschaltet stellst du den **Winkel** von Hand ein (±15°, Schritte von 0,1°). Ein Foto ohne klaren Horizont oder klare Senkrechten bleibt, wie es ist, und das Ergebnis sagt es | CPU | eingebaut · VulKara Einen dunstigen Horizont (grauer Himmel über grauem Meer) findet die Automatik oft nicht: dann den Winkel von Hand einstellen. |
| **Objektivverzeichnung** | entfernt Tonnenverzeichnung (Weitwinkel, Action-Kameras) und Kissenverzeichnung, auch bei JPEG, HEIC und PNG, ohne RAW. **Automatisch** misst sie aus den langen geraden Linien des Fotos; ausgeschaltet stellt der Regler **Stärke** (−100 bis +100; 0 = nichts, plus = Tonne, minus = Kissen) sie von Hand ein. Ein Foto ohne lange gerade Linien bleibt, wie es ist; Fischaugen-Fotos sind dafür nicht gedacht | CPU | eingebaut · VulKara |
| **Schärfen (NAFNet)** | entfernt Unschärfe aus verwackelten oder leicht unscharfen Fotos | CPU | 92 MB · MIT |
| **Entrauschen (SCUNet)** | entfernt das Rauschen echter Fotos (hohe ISO, wenig Licht) | GPU | 72 MB · Apache-2.0 |
| **Vergrößern ×4 (SwinIR)** | vergrößert echte Fotos auf das Vierfache und stellt feine Details neu her; ein Bild mit mehr als 2048 px an der längeren Seite wird zuerst auf 2048 verkleinert (der Hinweis zum Ergebnis sagt das), sodass Ergebnisse höchstens 8192 px erreichen | GPU | 67 MB · Apache-2.0 |
| **JPEG-Bereinigung (FBCNN)** | entfernt die Blöcke und Säume starker JPEG-Kompression; ermittelt die Qualität selbst | GPU | 288 MB · Apache-2.0 |
| **Hintergrund entfernen (BiRefNet)** | das Hauptmotiv auf transparentem Hintergrund oder seine Maske | CPU | 115 MB · MIT |
| **Objekte auswählen (SAM 2.1)** | auf das klicken, was ausgewählt werden soll (⌥-Klick auf das, was nicht dazugehört) | CPU | 155 MB · Apache-2.0 |

- **Ränder** (Stürzende Linien, Horizont und Objektivverzeichnung): Beim Drehen oder Entzerren eines Fotos bleiben leere
  Ecken. **Zuschneiden** (Standard) schneidet sie weg, das Foto wird etwas kleiner. **Füllen** lässt LaMa, das Modell
  aus Restaurieren, sie aus dem Bild malen; das geht bis etwa 12 % leerer Fläche, bei mehr wird zugeschnitten und das
  Ergebnis sagt es (ebenso, wenn das Modell nicht geladen werden kann). LaMa wird beim ersten Einsatz einmal geladen
  (0,2 GB). **Transparent** lässt die Ecken leer (ein PNG mit durchsichtigen Ecken); der Knopf **Ränder mit Bildmodell
  füllen** unter dem Ergebnis öffnet dann [Inpainting](Inpainting-de#6-inpainting) mit dem Bild und den leeren Ecken als Maske.
  Transparent gibt es für ein einzelnes Bild, nicht im Stapel. Füllen gelingt bei Himmel und ähnlichen Flächen gut;
  bei Gebäuden am Bildrand kann die gefüllte Fläche milchig wirken, dann ist Zuschneiden oder ein Bildmodell besser.
- **Automatisch** (Horizont, Objektivverzeichnung) arbeitet Bild für Bild, auch im Stapel; ein von Hand eingestellter
  Winkel oder eine Stärke gilt für alle Bilder. Was gemessen wurde, steht im Hinweis des Ergebnisses (z. B. *Horizont
  um 2,3° gedreht*).

![Verbessern: Horizont, Objektivverzeichnung und Ränder](images/screenshots/de/enhance_geometry.jpg)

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

- *Detailreich (KI, sehr langsam)* nutzt SeedVR2-3B von ByteDance Seed (Apache-2.0), ein Diffusionsmodell, das über
  die MLX-Laufzeit läuft: Es stellt Gesichter, Laub und feine Strukturen deutlich besser wieder her als die beiden
  anderen, **erfindet aber Details**: Schrift, Kennzeichen und kleine Strukturen können anders herauskommen als im Foto
  (das **!** neben Charakter weist darauf hin). Nicht für Dokumente, Texte oder Beweisfotos. Es wird beim ersten
  Einsatz einmalig heruntergeladen (7,3 GB); ein vorher geladenes Bildmodell wird währenddessen freigegeben. Auf einem
  Mac mini mit 16 GB wurde ein Foto mit 512 px in etwa 40 s zu 1024 px und in etwa 2 Minuten zu 2048 px, mit
  höchstens 11,3 GB Speicher; das Ergebnis hat höchstens 2048 px an der längeren Seite (MEASUREMENTS 7cl).

  ![Vergrößern ×4 mit Detailreich (KI, sehr langsam)](images/screenshots/de/enhance_detailed.jpg)

- **Charakter** (Hintergrund entfernen): *Standard* ist BiRefNet; *Apple Vision (schnell)* nutzt die in macOS
  eingebaute Motiverkennung, dieselbe wie *Motiv auswählen* im Maskenpinsel: etwa 0,2 s statt 5 s und kaum Speicher
  statt etwa 9 GB, nichts herunterzuladen. Bei einem klaren Motiv schneiden beide gleich gut aus (die Kante von Apple
  Vision ist etwas weicher); bei mehreren Dingen behält es alles im Vordergrund (eine ganze Gruppe, den Teller neben
  dem Glas), wo BiRefNet das auffälligste nimmt, und in einem Bild ohne klares Motiv findet es nichts und sagt das:
  dann Standard wählen (MEASUREMENTS 7cm).

  ![Hintergrund entfernen mit Apple Vision (schnell)](images/screenshots/de/enhance_vision.jpg)

**Mehrere Bilder auf einmal.** *Mehrere Bilder …* im leeren Bildfeld (oder mehr als ein Bild ins Feld gezogen) macht
einen Stapel: Die gewählten Bilder oder alle Bilder eines gewählten Ordners (ohne Unterordner), bis zu 100, erscheinen
als Liste. Die Einstellungen rechts gelten für jedes; *Auf alle anwenden* stellt je Bild einen Auftrag in die
Warteschlange, sie laufen nacheinander. *Rest abbrechen* nimmt die noch wartenden heraus. Ein Bild, das das Werkzeug
nicht nimmt (Apple Vision findet kein Motiv), schlägt allein mit seiner Meldung fehl, die anderen laufen weiter.
*Objekte auswählen* braucht Klicks in jedes Bild und geht deshalb nicht im Stapel. Auf einem Mac mini mit 16 GB
brauchte Entrauschen 66 s für 12 Bilder mit 1024 px.

![Ein Stapel Bilder auf Verbessern](images/screenshots/de/enhance_batch.jpg)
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
