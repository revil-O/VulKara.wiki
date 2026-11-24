# Video

![Video](images/screenshots/de/video.jpg)

Macht ein kurzes Video. Das können zwei Arten von Modellen (Modelle → Empfohlen):

- **LTX-2.3** (MLX-Runtime): ein Video **mit Ton**, nur aus dem Prompt oder aus einem Startbild. Gemma 3 12B liest
  den Prompt; es ist ein Hilfsmodell mit 8,1 GB und wird einmal mit dem Button neben Erstellen geladen (oder auf der
  Seite Modelle). Auf einem Mac mini M4 mit 16 GB brauchte ein Clip von zwei Sekunden in 896 × 512 etwa 5 Minuten,
  einer von fünf Sekunden etwa 10; dabei waren 8 bis 9,6 GB belegt.
- **Wan 2.2** (ComfyUI-Runtime): aus einem Startbild, ohne Ton. Auf einem M2 mit 24 GB brauchte ein Clip von einer
  Sekunde in 480p etwa 8 Minuten, einer von fünf Sekunden 110 Minuten (Wan 2.2 14B, 4 Schritte); die Engine hielt
  7 bis 10 GB.

- **Startbild**: das erste Einzelbild; das Video übernimmt seine Proportionen. Wan braucht eines, LTX-2.3 startet
  auch nur aus dem Prompt.
- **Prompt**: was passiert, etwa Bewegung, Kamera, Stimmung und bei LTX-2.3 der Ton: *a red fox trots through fresh
  snow at sunrise, soft crunching footsteps and distant birdsong*.
- **Länge**: 1–5 Sekunden.
- **Auflösung**: 480p oder 720p (LTX-2.3 rundet die Seiten auf Schritte von 64 px).
- **Mit Ton** (LTX-2.3): aus macht das Video ohne Tonspur.
