# Pose-Editor

![Pose-Editor](images/screenshots/de/pose.jpg)

Baut Pose-Skelette (OpenPose: Körper, Hände und Gesicht) für die Steuerung *Pose* in Text zu Bild.

- **Zieh** einen Punkt, um ihn zu verschieben. **⇧-Ziehen** verschiebt die ganze Person oder nur die gegriffene Hand
  bzw. das gegriffene Gesicht. Wer ein Handgelenk bewegt, bewegt seine Hand; wer die Nase bewegt, bewegt das Gesicht.
- **Doppelklick** auf einen Punkt blendet ihn aus, etwa für eine Hand hinter dem Rücken. Ausgeblendete Punkte werden
  gestrichelt gezeigt, ein weiterer Doppelklick blendet sie wieder ein.
- **Personen**: Person 1…n. **Vorlage** bietet Ganzkörperposen (Stehend, T-Pose, Arme hoch, Gehend, Laufend, Sitzend,
  Model, Laufsteg, Drehung, Vorgebeugt, Nachdenklich, Kniend, Vierfüßlerstand, Liegend, Zurückgelehnt) und Porträts
  (lächelnd, Hand am Kinn, Hände am Gesicht, winkend, Peace-Zeichen …). **Hinzufügen** fügt eine Person mit der Vorlage
  hinzu, **Anwenden** gibt der ausgewählten Person die Vorlage, **Spiegeln** spiegelt sie, **Entfernen** löscht sie.
- **Hände**: Offen, Entspannt, Faust, Zeigend, Peace, Daumen hoch, OK, Flach, geschlossen, Zeigefinger an der Wange,
  Locker gekrümmt.
- **Gesicht**: Neutral, Lächeln, Offener Mund, Überrascht, Traurig, Augen geschlossen.
- **Drehen und skalieren**: ±15° und ×1,1 / ÷1,1, für die Person oder den ausgewählten Teil.
- **Aus einem Foto**: erkennt die Personen auf einem Foto. Dafür wird die Diffusers-Runtime gebraucht. *Foto zeigen*
  legt das Foto unter die Skelette.
- **In „Text zu Bild“ verwenden** schickt das Skelett als Pose-Steuerbild, zusammen mit seiner Größe. **PNG speichern**
  speichert es als Datei.

Posen funktionieren mit SD 1.5 (nur Körper), SDXL und FLUX.1. Entferne das Gesicht einer Person, deren Gesicht verdeckt
sein wird.
