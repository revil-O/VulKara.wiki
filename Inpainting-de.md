# Inpainting

![Inpainting](images/screenshots/de/inpaint.jpg)

Malt einen Teil eines Bildes neu und behält den Rest.

1. Wähle das Bild.
2. **Malen** über den Teil, der sich ändern soll. **Radieren** nimmt Farbe weg. **Größe** stellt den Pinsel ein (1–30 %
   der kürzeren Bildseite). Der Pfeil-Button widerruft den letzten Strich, der Papierkorb entfernt alle Farbe.
3. Beschreibe, was im bemalten Teil erscheinen soll, oder lass den Prompt leer, um nur etwas zu entfernen.
4. **Veränderung** (Standard 100 %): Niedrigere Werte behalten mehr vom Vorhandenen.

Inpainting können SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image, FLUX.2 [klein] und Fibo 2.0.
*SDXL Inpainting* (bei den empfohlenen Modellen) ist dafür trainiert und fügt Neues sauber ein, etwa 1½ Minuten pro
Bild auf einem Mac mini mit 16 GB; FLUX.2 [klein] 4B braucht etwa 2 Minuten und malt die meisten Details; *FLUX.1 Fill [dev]* (ebenfalls empfohlen, braucht ein Hugging-Face-Token) fügt am saubersten ein, etwa 13–14 Minuten. Bei FLUX.1 [dev] oder [schnell] weist die Seite darauf hin, dass ein schwacher Umriss des bemalten Teils bleiben kann. Mit leerem
Prompt wird der bemalte Teil entfernt: LaMa füllt ihn zuerst aus seiner Umgebung, das Modell überarbeitet das nur
(**Veränderung** höchstens 40 %), so wird dort nichts Neues erfunden. Fibo 2.0 malt den bemalten Teil so neu, wie der Prompt es sagt
(*eine kleine rote Hütte*), und nutzt **Veränderung** nicht; außerhalb der Maske bleibt das Bild Pixel für Pixel erhalten.
