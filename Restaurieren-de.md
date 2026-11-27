# Restaurieren

![Restaurieren](images/screenshots/de/restore.jpg)

![Ein von KI erstelltes Foto, künstlich gealtert und von VulKara restauriert: Staub und Kratzer entfernt, Details repariert, das Gesicht restauriert](images/restore_example.jpg)

**Mehrere Bilder auf einmal** geht auch hier, wie auf Verbessern: Jedes Bild wird als Ganzes mit den gewählten
Schritten und der Notiz restauriert (eine gemalte Maske und die Vorschau gehören zu einem Bild und entfallen; die
Gesichter werden in jedem Bild gesucht). Das KI-Modell wird für den ganzen Stapel einmal geladen: Auf einem Mac mini
mit 16 GB brauchten sechs Bilder mit *Starke Schäden* 153 s für das erste und etwa 120 s für jedes weitere.

![Ein Stapel Bilder auf Restaurieren](images/screenshots/de/restore_batch.jpg)

Restauriert alte Fotos: Farbstiche, verblasste Farben, weiche und unscharfe Bilder und Gesichter, Kratzer, Knicke,
Flecken, Löcher und Schwarzweiß. Wähle das Foto (oder zieh es auf das Feld) und klicke auf **Restaurieren** oder drücke ⌘↩.
Ein schwarzweißes oder getöntes Foto wird erkannt, und *Schwarzweißfoto kolorieren* wird dafür eingeschaltet.

Ein Foto mit Farbprofil (Display P3, Adobe RGB oder HDR wie *Rec. 2020 PQ*, das manche Vergrößerungs-Apps und
iPhones schreiben) wird zuerst in sRGB umgewandelt; ohne sein Profil gelesen, sähe es flau und grau aus. Das gilt für
jede Seite, die ein Bild annimmt.

**Schritte** (beliebig kombinierbar):

| Schritt | Wie |
| --- | --- |
| **Farbstich und Kontrast korrigieren** | Ohne Modell: Weißabgleich (ein roter oder gelber Stich wird neutralisiert; ein getöntes Schwarzweißfoto wird neutral grau), Tonwerte und lokaler Kontrast nur auf der Helligkeit. Helle Töne werden komprimiert statt abgeschnitten, so behält ein weißes Kleid seine Falten. **Stärke** 20–100 % (Standard 80 %). |
| **Schäden reparieren (KI)** | Ein FLUX.2-Modell bearbeitet das Foto (Modelle → Empfohlen: FLUX.2 [klein]). **Schritte des Modells** 2–12. Ohne Bemalung malt es das ganze Foto neu: Weiche Kleidung, Blätter und Hintergründe bekommen echte Details, Gesichter können aber zu denen anderer Menschen werden; deshalb werden die Gesichter aus dem Foto vor der Reparatur übernommen, wenn *Gesichter restaurieren* eingeschaltet ist. **Konsistenz-LoRA (FLUX.2 [klein] 4B)**, standardmäßig an: Die LoRA von lrzjason (Apache-2.0, 0,4 GB, einmalig heruntergeladen) hält die Reparatur näher am Foto, Kratzer verschwinden gründlicher; sie braucht etwa 1,7 GB mehr Speicher. Andere Modelle reparieren ohne sie. Bei FLUX.2 [klein] 9B und einem Schwarzweiß- oder Sepiafoto erscheint ein Hinweis: 9B färbt es bei der Reparatur ein, 4B mit der Konsistenz-LoRA behält seine Farbe. |
| **Staub und Kratzer entfernen** | Ohne eigenes Modell: Kleine Flecken und dünne Kratzer, die sich von ruhiger Umgebung abheben, werden gefunden und aus ihrer Umgebung aufgefüllt (LaMa). Blätter und Stoff bleiben unberührt, ebenso Augen und Mund. **Empfindlichkeit** 0–100 % (Standard 50 %); ein höherer Wert findet schwächere Flecken, ab und zu aber auch ein kleines Detail des Fotos (die Vorschau zeigt es). |
| **Weiche Details neu aufbauen (KI)** | Real-ESRGAN (das Hilfsmodell von Vergrößern, 64 MB) baut Kanten und Texturen des ganzen Fotos neu auf: Es wird um so viel verkleinert, wie es weich ist (**Weichheit des Fotos** × 1,25–3, Standard × 2), und wieder auf das Vierfache vergrößert. **Stärke** 20–100 %. Es schärft, was das Foto noch zeigt; ganz verlorene Textur (Stoff, Blätter) ergänzt nur *Schäden reparieren (KI)*. |
| **Gesichter restaurieren (KI)** | CodeFormer (0,4 GB, einmalig heruntergeladen) restauriert unscharfe Gesichter, die aus dem Foto vor den KI-Schritten übernommen werden. **Originalgetreu** 50–100 % (Standard 90 %): Niedrigere Werte erfinden mehr Details. **Stärke** 20–100 % (Standard 60 %). Gesichter kleiner als etwa 14 Pixel bleiben unberührt. Die Lizenz von CodeFormer erlaubt nur nicht kommerzielle Nutzung. **Gesichtsmodell**: CodeFormer (Standard, schärfer, mehr Kontrast, glättet ältere Haut) oder RestoreFormer++ (0,3 GB, einmalig heruntergeladen, Apache-2.0: weicher, behält mehr von den Falten älterer Gesichter; „Originalgetreu“ gilt dafür nicht). Beide brauchen etwa eine Drittelsekunde pro Gesicht. |
| **Schwarzweißfoto kolorieren** | DDColor (0,9 GB, einmalig heruntergeladen) fügt der Helligkeit des Fotos Farbe hinzu, so kann sich keine Form und kein Detail ändern. **Farbstärke** 50–150 %. |
| **Weniger Körnung, schärfere Details** | Ohne Modell: Die Helligkeit wird entrauscht und ihre Kanten geschärft, die Farbe nur leicht geglättet. **Stärke** 10–100 %. |

**Die Gesichter**, die CodeFormer restauriert, werden als abgerundete, nummerierte Rahmen über dem Foto gezeigt. Zieh einen
Rahmen auf das Gesicht, wo die Erkennung danebenliegt, oder lass ein Gesicht mit seinem **×** aus; **Erneut suchen**
setzt die Rahmen zurück. Die Gesichter findet YuNet (ein kleiner Gesichtsdetektor, einmalig heruntergeladen).

**Größe des Ergebnisses**: *Wie das Foto* oder *Doppelte Größe*.

**Vorschau** restauriert schnell nur einen Teil des Fotos: den Ausschnitt, in den du hineingezoomt hast (⌘-Scrollen),
sonst das größte Gesicht (oder die Mitte), höchstens 768 Pixel. Sie wird nicht im Verlauf gespeichert. Über dem
Hinweisfeld zeigt der **Vergleichsregler** die neueste Vorschau oder das neueste Ergebnis des Fotos über dem Original:
links der Linie die Änderung, rechts davon das Original; zieh die Linie (oder bewege sie mit ← →, wenn sie den Fokus
hat), ⌘-Scrollen zoomt beide.

**Auf einem Mac mit 16 GB** funktioniert die KI-Reparatur ebenfalls: Sie malt mit etwa einem Megapixel in den
Proportionen des Fotos, und ihr Ergebnis wird auf die Größe des Fotos zurückgebracht, so braucht ein großer Scan nicht
mehr Arbeitsspeicher als ein gewöhnliches FLUX.2-[klein]-Bild (ein Foto mit 768 × 1024 bei 12 GB freigehaltenem
Speicher: 5 Minuten auf einem M2).

**Schäden bemalen**: Male mit dem Pinsel (wie beim Inpainting) über Kratzer, Knicke, Flecken und Löcher. Dort repariert
die KI; überall sonst bleibt das Foto, wie es ist. Bevor die KI das Foto sieht, werden die bemalten Stellen von LaMa aus
ihrer Umgebung aufgefüllt (ein kleines Füllmodell, Apache 2.0, einmalig heruntergeladen; ohne es wird einfacher
aufgefüllt), sodass das Modell sie nur noch verfeinern muss. Ohne Bemalung darf die KI das ganze Foto anfassen,
innerhalb der erlaubten Veränderung.

**Leitplanken** für den KI-Schritt:

- **Original außerhalb der bemalten Schäden beibehalten**: Das Ergebnis wird aus dem Original und den reparierten
  Stellen zusammengesetzt.
- **Ergebnisse mit veränderten Gesichtern ablehnen**: Die Gesichter des Ergebnisses werden mit denen des Fotos verglichen.
- **Erlaubte Veränderung** (1–30 %, Standard 6 %): wie stark sich die Struktur des Fotos ändern darf.
- **Regeln für die KI**: feste Regeln, die immer mitgeschickt werden (nur Schäden entfernen; Bildaufbau, jede Person,
  jedes Gesicht, jeden Ausdruck, jede Haltung und die Haare, Kleidung, Gegenstände und Schrift beibehalten; nichts
  hinzufügen, entfernen oder erfinden), und deine **eigenen Regeln**, z. B. *Hausnummer beibehalten*. Eigene Regeln
  gelten für alle Restaurierungen.

Eine Reparatur, die eine Leitplanke verletzt, wird mit Begründung abgelehnt.

**Vorlagen** setzen Schritte, Leitplanken und den Hinweis für die üblichen Arten alter Fotos: *Schwarzweiß, beschädigt*,
*Schwarzweiß zu Farbe*, *Farbstich (rot oder gelb)*, *Verblasstes Farbfoto*, *Nur kolorieren* und *Starke Schäden
(Knicke, Löcher)*. Unter dem Hinweisfeld speichert **Als Vorlage speichern** die aktuellen Schritte, Leitplanken und
den Hinweis unter einem eigenen Namen; eigene Vorlagen erscheinen nach den mitgelieferten und werden mit ihrem **×**
gelöscht.

Der **Hinweis** ist ein dreizeiliges Textfeld (an seiner rechten unteren Ecke lässt es sich höher ziehen) für das, was
das Foto zeigt, z. B. *ein Hochzeitsfoto aus den 1950ern*; er hilft der KI.

### Scans: Fotos aus einem Flachbett-Scan

![Scans](images/screenshots/de/scans.jpg)

**Scans** (im Menü unter Restaurieren) schneidet die Fotos aus Flachbett-Scans aus: Das Weiß des Scannerdeckels drumherum
fällt weg, jedes Foto wird gerade gestellt, und mehrere Fotos auf einem Scan werden zu je einer Datei. Zieh PNG- oder
JPEG-Scans auf die Seite oder wähle mit **Scans laden …** Dateien oder einen ganzen Ordner; die Fotos werden sofort
gefunden, ohne KI (etwa eine Sekunde für einen A4-Scan mit 600 dpi).

Jedes Foto bekommt einen nummerierten Rahmen. Zieh den Rahmen, um ihn zu verschieben, seine Ecken und Kanten, um die
Größe zu ändern, und den runden Griff darüber, um ihn von Hand gerade zu stellen. **↻** dreht ein Foto, das quer oder
kopfüber lag, um 90° im Uhrzeigersinn; der Pfeil in der Mitte zeigt, welche Seite oben wird. **×** entfernt einen
Rahmen, mit **Neuer Rahmen** ziehst du einen über ein Foto, das nicht gefunden wurde (das kann bei einem hellen Foto
auf weißem Deckel passieren). Ein weißer Papierrand alter Abzüge wird mit dem Deckel abgeschnitten. Ein Foto, das in zwei Rahmen geteilt wurde (ein heller Streifen
quer hindurch): beide entfernen, einen neuen ziehen; zwei Fotos mit weniger als etwa einem Millimeter Abstand: je einen
Rahmen ziehen.

**Alle exportieren** speichert jedes Foto als PNG mit dem Namen seines Scans, z. B. *Album 3 – Foto 1.png*, im
Export-Ordner (Einstellungen → Ordner → *Ausgeschnittene Scans*, Standard `~/VulKara/scans`). Die Nummern folgen der
Lage der Fotos auf dem Scan, zeilenweise von oben. Ein 16-Bit-Scan ergibt 16-Bit-Fotos; DPI und Farbprofil bleiben
erhalten. Eine vorhandene Datei wird nie überschrieben: Die neue bekommt (2), (3) …

**In Restore wiederherstellen** schickt alle exportierten Fotos als Stapel an Restaurieren, mit eingeschaltetem **Auch
in den Export-Ordner**: Jedes restaurierte Foto wird dort als *… – restauriert.png* abgelegt, neben dem ausgeschnittenen
Foto, das unverändert bleibt. Restaurierte Fotos haben 8 Bit je Farbe.
