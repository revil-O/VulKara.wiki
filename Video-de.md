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
- **Länge**: 1–5 Sekunden, mit LTX-2.3 bis 20 Sekunden (auf einem Mac mini M4 mit 16 GB brauchten 10 s etwa 15 Minuten, 20 s etwa 35; der Speicher bleibt gleich).
- **Bildrate** (LTX-2.3): 24 oder 30 fps.
- **Auflösung**: 480p oder 720p, mit LTX-2.3 auf einem Mac ab 24 GB auch 1080p (LTX-2.3 rundet die Seiten auf Schritte von 64 px; auf 16 GB brauchte 1080p den ganzen Speicher und etwa eine Stunde für 5 s).
- **Mit Ton** (LTX-2.3): aus macht das Video ohne Tonspur.
