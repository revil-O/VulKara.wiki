# Bild zu Bild

![Bild zu Bild](images/screenshots/de/image.jpg)

Macht aus einem vorhandenen Bild ein neues: eine andere Jahreszeit, ein anderer Stil, eine Skizze, die zum Gemälde
wird.

- **Bild auswählen**: Klicke auf das Feld oder zieh eine Bilddatei darauf (PNG, JPEG, WebP oder BMP). Der Klick öffnet
  die Bildauswahl: deine Ergebnisse aus dem Verlauf, die neuesten zuerst, mit einer Suche (Prompt, Modell, Seite) und
  einem Filter *Favoriten*; ein Klick übernimmt ein Bild. **Vom Datenträger …** öffnet stattdessen den Dateidialog.
- **In das Bild zoomen** (hier und bei Inpainting, Verbessern, Vergrößern und Restaurieren, auch beim Malen einer
  Maske oder beim Auswählen von Objekten): ⌘-Scrollen oder Zusammenziehen/Aufziehen zoomt zum Zeiger hin, bis 800 %;
  Scrollen verschiebt dann das Bild, ebenso Ziehen mit gedrückter Leertaste oder die mittlere Maustaste. Die kleinen
  Bedienelemente unten rechts (sie erscheinen, wenn der Zeiger über dem Bild steht) zoomen heraus, hinein und passen
  das Bild wieder ein. Malen und Klicken funktionieren auch im Zoom.
- **Veränderung** (0,05–1): wie weit sich das Ergebnis vom Bild entfernt. Bei 0,3 ändern sich Farben und Details; bei
  0,6 ändert sich das Motiv, während der Bildaufbau bleibt; über 0,8 bleibt wenig vom Bild übrig. FLUX.2- und
  Qwen-Image-2.1-Modelle nutzen diesen Regler nicht; sie nehmen das Bild als Referenz. Fibo 2.0 auch nicht: Es ändert
  das Bild so, wie der Prompt es sagt (*mach eine verschneite Nacht daraus*), alles andere bleibt. Unter **Weitere
  Bilder** nimmt es bis zu drei weitere Bilder: Im Prompt ist das Bild oben <image_1>, diese sind <image_2> bis
  <image_4> (*zieh der Person in <image_1> das Kleid aus <image_2> an*). Jedes weitere Bild macht die Schritte länger
  und braucht mehr Speicher: Mit vier Bildern dauert ein Schritt 3,5- bis 4-mal so lange wie mit einem (20 bis 23
  Minuten pro Bearbeitung bei 1024 px auf einem M2), auf ComfyUI mit etwa 5 GB mehr Speicher, auf MLX mit etwa 2 GB
  mehr.
- **Bild beibehalten (FLUX.2 [klein] 4B)**: ändert nur, was der Prompt verlangt, und behält den Rest: dieselbe Küste
  in einer verschneiten Nacht, ein roter Mantel, sonst nichts geändert. Ohne die Option malt klein das Bild neu (eine
  andere Küste, ein anderer Hintergrund). Ein starker Stilwechsel fällt schwächer aus (ein Aquarell aus einem Foto
  bleibt nah am Foto). Dafür dient die Konsistenz-LoRA von lrzjason mit halber Stärke (Apache-2.0, 0,4 GB, beim
  ersten Mal geladen); zuerst aus. Etwa 0,3 GB mehr Speicher; 9B bearbeitet ohne sie.
- **Prompt aus Bild**: schreibt einen Prompt für das gewählte Bild: Motiv, Umgebung, Licht, Farben, Stil und Kamera in
  einem englischen Absatz, den du vor dem Erstellen ändern kannst. Das macht Qwen3-VL 2B (Qwen, Apache-2.0) auf diesem
  Mac, auf einem Mac mini M4 in etwa 15 s; es wird einmal geladen (4,1 GB), das geladene Bildmodell wird dafür
  freigegeben, und der Knopf wartet, während ein Auftrag läuft. Ein Prompt, der schon im Feld steht, wird erst nach
  einer Rückfrage ersetzt. Die Farben eines Schwarzweißfotos sind geraten (eine graue Hecke nannte es dunkelgrün).
  Nicht in der Fern-Weboberfläche.
- Das Ergebnis hat die Proportionen des Bildes. Für eine andere Größe aktiviere **Eigene Größe statt der Proportionen
  des Bildes**.
- Alle anderen Einstellungen funktionieren wie bei [Text zu Bild](Text-zu-Bild-de#3-text-zu-bild).

<table>
<tr>
<td><img src="images/lighthouse.jpg" alt="vorher"><br><sub>Text zu Bild</sub></td>
<td><img src="images/lighthouse_snow.jpg" alt="nachher"><br><sub>Bild zu Bild, Veränderung 0,6: <i>the same lighthouse in a snow storm</i></sub></td>
</tr>
</table>
