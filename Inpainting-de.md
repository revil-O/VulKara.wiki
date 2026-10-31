# Inpainting

![Inpainting](images/screenshots/de/inpaint.jpg)

Malt einen Teil eines Bildes neu und behält den Rest.

1. Wähle das Bild.
2. **Malen** über den Teil, der sich ändern soll. **Radieren** nimmt Farbe weg. **Größe** stellt den Pinsel ein (1–30 %
   der kürzeren Bildseite). Der Pfeil-Button widerruft den letzten Strich, der Papierkorb entfernt alle Farbe.
3. Beschreibe, was im bemalten Teil erscheinen soll, oder lass den Prompt leer, um nur etwas zu entfernen.
4. **Veränderung** (Standard 100 %): Niedrigere Werte behalten mehr vom Vorhandenen.

Inpainting können SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image und Fibo 2.0. Spezielle Inpainting-Modelle
wie *SD 1.5 Inpainting* ergeben die saubersten Ränder. Fibo 2.0 malt den bemalten Teil so neu, wie der Prompt es sagt
(*eine kleine rote Hütte*), und nutzt **Veränderung** nicht; außerhalb der Maske bleibt das Bild Pixel für Pixel erhalten.
