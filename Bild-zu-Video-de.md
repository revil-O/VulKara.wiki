# Bild zu Video

![Bild zu Video](images/screenshots/de/video.jpg)

Macht aus einem Bild ein kurzes Video. Dafür braucht es die ComfyUI-Runtime und ein Wan-2.2-Modell (Modelle →
Empfohlen).

- **Startbild**: das erste Einzelbild. Das Video übernimmt seine Proportionen.
- **Prompt**: was passiert, etwa Bewegung, Kamera und Stimmung: *the astronaut slowly waters the plants, gentle
  camera push in*.
- **Länge**: 1–5 Sekunden.
- **Auflösung**: 480p oder 720p.

Video dauert viel länger als Bilder. Auf einem M2 mit 24 GB brauchte ein Clip von einer Sekunde in 480p etwa
8 Minuten, ein Clip von fünf Sekunden 110 Minuten (Wan 2.2 14B, 4 Schritte); die Engine hielt 7 bis 10 GB.
