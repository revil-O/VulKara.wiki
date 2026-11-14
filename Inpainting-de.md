# Inpainting

![Inpainting](images/screenshots/de/inpaint.jpg)

Malt einen Teil eines Bildes neu und behält den Rest.

1. Wähle das Bild.
2. **Malen** über den Teil, der sich ändern soll. **Radieren** nimmt Farbe weg. **Größe** stellt den Pinsel ein (1–30 %
   der kürzeren Bildseite). Der Pfeil-Button widerruft den letzten Schritt, der Papierkorb entfernt alle Farbe. Eine
   dünne weiß-schwarze Linie um das Orange zeigt den Rand der Maske auf hellen wie dunklen Bildern.
3. Beschreibe, was im bemalten Teil erscheinen soll, oder lass den Prompt leer, um nur etwas zu entfernen.
4. **Veränderung** (Standard 100 %): Niedrigere Werte behalten mehr vom Vorhandenen.

![Motiv auswählen](images/screenshots/de/inpaint_select.jpg)

**Motiv auswählen** findet das Motiv des Bildes (eine Person, ein Tier, einen Gegenstand im Vordergrund) mit Apple
Vision auf diesem Mac, ohne Download, und fügt es der Maske hinzu: in unter einer Sekunde, beim ersten Mal nach dem
Start in wenigen Sekunden. **Per Klick auswählen** wählt mit SAM 2.1 aus, was du anklickst, dem Auswahlwerkzeug der
Seite Verbessern (installiere es zuerst dort): Ein Klick fügt hinzu, ⌥-Klick nimmt weg, und die Auswahl wird aus allen
Klicks der Reihe neu bestimmt. Beides kommt zum Gemalten hinzu; **Malen** und **Radieren** wirken wie gewohnt darauf,
und der Pfeil-Button nimmt eine Auswahl oder einen Klick nach dem anderen zurück. Bei einem Bild ohne klares Motiv (einer
Landschaft) erscheint stattdessen ein Hinweis; dann male die Maske oder wähle per Klick aus. Beides geht auch, während
ein Auftrag läuft, und beides gibt es nicht in der Fern-Weboberfläche.

![Mehrere Motive, eines herausgenommen](images/screenshots/de/inpaint_subjects.jpg)

Bei **mehreren Motiven** (Flaschen, Teller, Menschen mit Abstand) bekommt jedes seinen eigenen Umriss, und **Motiv
auswählen** bleibt eingeschaltet: Ein Klick auf ein Motiv nimmt es aus der Auswahl, ein weiterer Klick holt es zurück;
ein herausgenommenes behält einen gepunkteten Umriss, und der Pfeil-Button nimmt einen solchen Klick nach dem anderen
zurück. **Malen**, **Radieren** oder **Per Klick auswählen** beenden das; **Motiv auswählen** schaltet es wieder ein,
solange die Motivauswahl der letzte Schritt ist. Menschen, die eng beieinander sitzen, werden oft als ein Motiv
erkannt; wähle dann einen von ihnen per Klick aus. **Per Klick auswählen** nimmt zuerst das ganze Objekt (die ganze
Person, nicht nur das angeklickte Gesicht); ein Klick auf dieselbe Stelle nimmt einen kleineren Teil davon (den
Oberkörper, dann das Gesicht) und noch einer wieder das Ganze. Auf der Seite Verbessern geht das genauso.

![Entfernen](images/screenshots/de/inpaint_remove.jpg)

**Neu malen | Entfernen**: **Entfernen** nimmt das bemalte Objekt ohne Prompt und ohne Bildmodell heraus; seine Stelle
wird aus der Umgebung gefüllt.

- **Schnell**: LaMa, etwa eine Sekunde auf der CPU; am besten für kleine Objekte vor ruhigem Hintergrund.
- **Gründlich**: RORem, ein Modell, das eigens zum Entfernen trainiert ist (Apache-2.0, 6,5 GB, einmal nach Rückfrage
  geladen). Etwa 25 s mit Laden und 9 GB Speicher auf einem Mac mini mit 16 GB; es gibt das geladene Bildmodell vorher
  frei. Es malt glaubwürdigen Hintergrund in große Flächen.
- **Auto** (Standard): Ist ObjectClear geladen, immer **Mit Schatten**: Auf 28 Bildern mit Gebäuden und Straßen ließen LaMa und RORem den dunklen Schatten unter Autos stehen, auch bei kleinen Autos (MEASUREMENTS 7cb). Ohne ObjectClear: LaMa unter 15 % des Bildes, darüber RORem. Ohne RORem füllt Auto auch große Flächen mit LaMa.
- **Mit Schatten**: ObjectClear, ein Modell, das darauf trainiert ist, ein Objekt samt Schatten und Spiegelung zu
  entfernen (7,3 GB, einmal nach Rückfrage geladen). Male das Objekt an: Ein Schatten auf dem Boden oder eine dunklere
  Spiegelung, die es berührt, verschwindet mit; eine helle Spiegelung male mit an. Außerhalb der bemalten Stelle
  ersetzt es nur, was es heller macht, etwa einen Schatten. Personen, die Apple Vision findet und die du nicht angemalt hast, bleiben, wie sie sind (bis zu vier, meist die vorne). Eine Person direkt neben dem Objekt kann trotzdem verwischt werden: ObjectClear malt den weichen Rand der angemalten Stelle aus seinem eigenen, kleineren Bild; nimm dort „Gründlich“ oder „Vergleichen“. Ab und zu, meist bei grob angemalter Stelle, malt ObjectClear das Objekt neu, statt es zu entfernen; VulKara erkennt das und füllt die Stelle neu wie Auto ohne ObjectClear (die Notiz des Auftrags sagt es). Gesichter anderer Personen bleiben, wie sie sind, wenn der
  Gesichtsfinder von „Restaurieren“ geladen ist und sie findet; ein Gesicht, dessen Augen, Nase oder Mund du übermalst,
  zählt als bemalt. Etwa 1–1,5 min je Bild mit Laden und etwa 8 GB Speicher auf
  einem Mac mini mit 16 GB; es gibt das geladene Bildmodell vorher frei. Nimm es, wenn mit den anderen Verfahren ein
  dunkler Fleck oder ein Spiegelbild stehen bleibt; bei Bildern ohne Schatten bringt es nichts gegenüber „Gründlich“.
  Seine Lizenz (S-Lab License 1.0) erlaubt nur nicht kommerzielle Nutzung.
- **Vergleichen**: je ein Bild mit jedem Verfahren auf diesem Mac („Schnell“, dazu „Gründlich“ und „Mit Schatten“,
  wenn geladen), nebeneinander in den Ergebnissen, damit du das beste behältst. Jedes Verfahren erfindet ab und zu
  etwas, bei großen Flächen öfter: einen Tisch, der weitergeht, wo er endete, einen Gegenstand, den es nie gab. Ein
  Objekt nach dem anderen zu entfernen hilft auch. „Nochmal entfernen“ gibt es nach „Vergleichen“ nicht: Öffne das
  Bild, das du behältst, und mach dort weiter.

Der bemalte Teil wird um 1,5 % der längeren Bildseite vergrößert, seine Farben werden an die Umgebung angeglichen und er
wird weich eingeblendet; außerhalb bleibt das Bild, wie es ist. Ein Schatten des Objekts verschwindet nur, wenn er
mitbemalt ist oder mit **Mit Schatten**. **Nochmal entfernen** entfernt im letzten Ergebnis noch einmal mit derselben
Maske, für Reste. In der Fern-Weboberfläche lassen sich RORem und ObjectClear nur am Mac laden.

Inpainting können SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image, FLUX.2 [klein] und Fibo 2.0.
*SDXL Inpainting* (bei den empfohlenen Modellen) ist dafür trainiert und fügt Neues sauber ein, etwa 1½ Minuten pro
Bild auf einem Mac mini mit 16 GB; FLUX.2 [klein] 4B braucht etwa 2 Minuten und malt die meisten Details; *FLUX.1 Fill [dev]* (ebenfalls empfohlen, braucht ein Hugging-Face-Token) fügt am saubersten ein, etwa 13–14 Minuten. Bei FLUX.1 [dev] oder [schnell] weist die Seite darauf hin, dass ein schwacher Umriss des bemalten Teils bleiben kann. Mit leerem
Prompt wird der bemalte Teil entfernt: LaMa füllt ihn zuerst aus seiner Umgebung, das Modell überarbeitet das nur
(**Veränderung** höchstens 40 %), so wird dort nichts Neues erfunden. Fibo 2.0 malt den bemalten Teil so neu, wie der Prompt es sagt
(*eine kleine rote Hütte*), und nutzt **Veränderung** nicht; außerhalb der Maske bleibt das Bild Pixel für Pixel erhalten.
