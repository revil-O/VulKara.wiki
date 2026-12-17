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

**Abfotografierte Bilder und Dokumente.** Ein Bild an der Wand, ein Plakat, eine Seite auf dem Tisch: **Abfotografiert …**
(neben **Scans laden …**) oder ein auf die Seite gezogenes JPEG-, PNG- oder HEIC/HEIF-Foto eines Handys wird nicht als
Flachbett-Scan gelesen, sondern als abfotografiertes Bild. VulKara sucht die Seite als Viereck und schneidet sie in
einem Schritt als gerades Rechteck aus. Der Rahmen hat **vier Ecken, die du einzeln ziehst**, und in der App schaltest
du einen Rahmen zwischen *Rechteck* und *Viereck* um. Das **Seitenverhältnis** bestimmt die Form des Ergebnisses: *Wie
gefunden* (aus dem Viereck selbst geschätzt), *A4*, *A5*, *Letter*, *10 × 15* oder *Quadrat*. Tipp: War das Foto genau
von vorn nach hinten gekippt, ist die Schätzung unsicher; wähle dann ein Papierformat. Die Seite muss sich vom Untergrund
abheben und mindestens etwa ein Fünftel des Fotos füllen; wird sie nicht gefunden, stellst du den Rahmen von Hand ein.

![Scans: ein abfotografiertes Bild](images/screenshots/de/scans_photographed.jpg)

**Alle exportieren** speichert jedes Foto als PNG mit dem Namen seines Scans, z. B. *Album 3 – Foto 1.png*, im
Export-Ordner (Einstellungen → Ordner → *Export-Ordner*, Standard `~/VulKara/scans`; Entwickeln nutzt denselben Ordner). Die Nummern folgen der
Lage der Fotos auf dem Scan, zeilenweise von oben. Ein 16-Bit-Scan ergibt 16-Bit-Fotos; DPI und Farbprofil bleiben
erhalten. Eine vorhandene Datei wird nie überschrieben: Die neue bekommt (2), (3) …

**In Restore wiederherstellen** schickt alle exportierten Fotos als Stapel an Restaurieren, mit eingeschaltetem **Auch
in den Export-Ordner**: Jedes restaurierte Foto wird dort als *… – restauriert.png* abgelegt, neben dem ausgeschnittenen
Foto, das unverändert bleibt. Restaurierte Fotos haben 8 Bit je Farbe.

### Entwickeln: RAW- und HEIC-Fotos

![Entwickeln](images/screenshots/de/develop.jpg)

**Entwickeln** (im Menü unter Scans) entwickelt RAW-Fotos (DNG, NEF/NRW, CR2/CR3, ARW/SRF/SR2, RAF, RW2, ORF, PEF, SRW,
3FR, IIQ, ERF, MOS, X3F) und die HEIC/HEIF-Fotos von Handys, ohne die Originale anzufassen: Die Einstellungen jedes
Fotos liegen in VulKaras Datenordner, neben deinen Fotos wird nichts geschrieben. Es nutzt Apples Core Image auf dem
Mac, also gibt es kein Modell und nichts herunterzuladen. Welche Kameras funktionieren, hängt von der macOS-Version ab
(macOS 27.2 kennt 917 Kameramodelle); eine Kamera, die macOS nicht kennt, wird deutlich gemeldet. Die Seite gibt es nur
in der App, nicht in der Remote-Web-Oberfläche.

Zieh Fotos auf die Seite oder wähle mit **Fotos laden …** (später **Fotos hinzufügen**) Dateien oder einen ganzen
Ordner. Wähle ein Foto in der Liste und ändere es mit den Reglern; die Vorschau folgt in Sekundenbruchteilen.

**Ordner und Tasten.** Ein gezogener oder gewählter Ordner liefert seine Fotos, nach Namen mit Zahlen sortiert (IMG_2
vor IMG_10), nicht die seiner Unterordner; einer ohne Fotos sagt das. VulKara bekommt nur Zugriff auf die Fotodateien selbst, nie auf den Ordner. Bei fokussierter Liste
wählen **↑** und **↓** das vorige oder nächste Foto (**Pos1** und **Ende** das erste und letzte), **Entf** nimmt das
gewählte aus der Liste (nie von der Festplatte; **Widerrufen** in der Meldung holt es an seinen Platz zurück, mit Haken
und Einstellungen) und die **Leertaste** hakt es an oder ab; tippst du in einem Feld, etwa
dem Namen eines Presets, bleiben die Pfeiltasten beim Feld. Ein angeklickter Zuschnittrahmen bewegt sich mit den
Pfeiltasten um 1 % des Fotos (mit **⌥** um 0,2 %); mit **⇧** ändern die Pfeiltasten stattdessen seine Größe, auch bei festem
Seitenverhältnis.

**Die Fotoliste.** Jede Zeile hat drei Bedienelemente nebeneinander, alle mit dem Dateinamen benannt: das Foto selbst (öffnet es), ein Kästchen zum Anhaken und ein Knopf, der es aus der Liste nimmt; die Liste ist keine Listbox, darum erreichen VoiceOver und andere Screenreader jedes Element mit der **Tabulatortaste** und lesen seinen Namen vor. Die Tasten oben gelten wie bisher.

- **Auto** lässt macOS Werte vorschlagen; sie werden zu normalen Reglerwerten, die du ändern kannst. **Zurücksetzen**
  geht zurück zu den Werten der Kamera, Zuschnitt und Drehen eingeschlossen.
- **Licht**: *Belichtung*, *Kontrast*, *Lichter*, *Tiefen* und *Lichter zurückholen* (braucht macOS 26 oder neuer und
  eine Kamera, die es anbietet).
- **Farbe**: *Temperatur*, *Tönung*, *Dynamik*, *Sättigung*.
- **Rauschen und Schärfe**: *Rauschen (Helligkeit)*, *Rauschen (Farbe)*, *Schärfe*, *Details* und *Moiré*, wo die
  Kamera sie anbietet. **Objektiv**: *Objektivkorrektur*, nur wo das Foto sie unterstützt.
- **Zuschneiden und drehen**: ein Seitenverhältnis (oder *Frei*), eine Vierteldrehung im Uhrzeigersinn und
  *Geraderichten*; der dunkle Teil wird abgeschnitten.
- **Vorher / Nachher** vergleicht das Foto mit der Version der Kamera.
- **Voreinstellungen** merken sich die Regler unter einem Namen (speichern, anwenden, löschen), nie Zuschnitt oder
  Drehen.
- **Andere Fotos**: **Auf alle übertragen** kopiert die Einstellungen dieses Fotos auf die anderen (oder auf die
  angehakten); Zuschnitt und Drehen gehen nur mit dem Kästchen **mit Zuschnitt und Drehen** mit.

Der **Export** speichert die Fotos als JPEG (sRGB, Qualität 92) oder TIFF 16 Bit (Display P3) im Export-Ordner
(Einstellungen → Ordner → *Export-Ordner*, derselbe Ordner wie bei Scans). Eine vorhandene Datei wird nie
überschrieben: Die neue bekommt (2), (3) … Alle Fotoangaben der Kamera, auch der GPS-Ort, bleiben in den exportierten
Fotos erhalten. Während Bilder erzeugt werden, wartet der
Export (*Wartet, bis die Bilder fertig sind …*) und läuft danach los; **Stopp** beendet ihn. Ein Foto, dessen Datei
verschoben oder umbenannt wurde oder dessen Laufwerk nicht verbunden ist, meldet der Export sofort als *nicht gefunden*.

Lassen sich einzelne Fotos nicht exportieren (beschädigte Datei, volles oder geschütztes Ziel), werden die übrigen
trotzdem gespeichert; die Seite meldet *n gespeichert, m fehlgeschlagen* mit einer Liste der Dateien und Gründe und
behält die Meldung bis zum nächsten Export. **Weiter zu Restore** und **Weiter zu Enhance** fragen dann erst, ob es nur
mit den gespeicherten weitergehen soll. Nach **Stopp** meldet die Seite *n gespeichert, m nicht exportiert* und listet
die nicht exportierten Fotos; das Stoppen zählt nicht als Fehler, und die beiden Tasten fragen auch dann erst nach.

**Weiter zu Restore** und **Weiter zu Enhance** exportieren zuerst und öffnen genau diese Dateien dort als Stapel.
Restore schreibt seine Ergebnisse ebenfalls in den Export-Ordner (wie bei Scans); Ergebnisse von Enhance kommen wie
gewohnt in den Verlauf.

Auf einem Mac mini M4 mit 16 GB dauert die erste Vorschau eines 24-Megapixel-Fotos etwa 0,3 s, jede weitere Änderung
einen Bruchteil davon, und sechs Fotos von 24 bis 61 Megapixeln werden in 2,0 s als JPEG oder 3,5 s als TIFF 16 Bit
exportiert ([Messungen](https://github.com/revil-O/VulKara/blob/main/docs/MEASUREMENTS.md)).
