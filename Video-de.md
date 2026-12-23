# Video

![Video](images/screenshots/de/video.jpg)

Macht ein kurzes Video. Das können zwei Arten von Modellen (Modelle → Empfohlen):

- **LTX-2.3** (MLX-Runtime): ein Video **mit Ton**, nur aus dem Prompt oder aus einem Startbild. Gemma 3 12B liest
  den Prompt; es ist ein Hilfsmodell mit 8,1 GB und wird einmal mit dem Button neben Erstellen geladen (oder auf der
  Seite Modelle). Auf einem Mac mini M4 mit 16 GB brauchte ein Clip von zwei Sekunden in 896 × 512 etwa 5 Minuten,
  einer von fünf Sekunden etwa 10; dabei waren 8 bis 9,6 GB belegt.
- **LTX-2.5** (MLX-Runtime): das neuere LTX, ebenfalls mit Ton, aus dem Prompt oder einem Startbild, bis 720p. Das
  Textmodell (Gemma 4) ist im Paket (30,2 GB), ein Hilfsmodell gibt es nicht; das Paket ist zugangsbeschränkt: Nimm
  zuerst die Lizenz auf Hugging Face an, ein Zugangstoken ist nötig. Auf einem Mac mini M4 mit 16 GB brauchte ein Clip
  von zwei Sekunden etwa 5 Minuten, einer von fünf Sekunden 8 bis 10, einer von 20 Sekunden 35 (768 × 512) bis
  52 Minuten (704 × 704); belegt waren bei jeder Länge 9,1 bis 9,7 GB. Lizenz: LTX-2.x Community License, frei unter
  10 Mio. US-Dollar Jahresumsatz.
- **Wan 2.2** (ComfyUI-Runtime): aus einem Startbild, ohne Ton. Auf einem M2 mit 24 GB brauchte ein Clip von einer
  Sekunde in 480p etwa 8 Minuten, einer von fünf Sekunden 110 Minuten (Wan 2.2 14B, 4 Schritte); die Engine hielt
  7 bis 10 GB.

- **Startbild**: das erste Einzelbild; das Video übernimmt seine Proportionen. Wan braucht eines, LTX-2.3 und LTX-2.5
  starten auch nur aus dem Prompt.
- **Prompt**: was passiert, etwa Bewegung, Kamera, Stimmung und bei LTX der Ton: *a red fox trots through fresh
  snow at sunrise, soft crunching footsteps and distant birdsong*.
- **Länge**: 1–5 Sekunden, mit LTX-2.3 und LTX-2.5 bis 20 Sekunden (auf einem Mac mini M4 mit 16 GB brauchten 10 s etwa 15 Minuten, 20 s etwa 35 in 768 × 512; LTX-2.5 in 704 × 704 etwa 21 und 52; der Speicher bleibt gleich).
- **Automatisch** (nur LTX-2.5, anfangs aus): Das Modell wählt die Länge nach der Beschreibung, höchstens bis zur Höchstlänge des Macs (20 s); der Regler ruht so lange. Im Test wählte es für drei Prompts 3,7 bis 5,7 s, je etwa 8 bis 11 Minuten.
- **Bildrate** (LTX-2.3, LTX-2.5): 24 oder 30 fps.
- **Auflösung**: 480p oder 720p, mit LTX-2.3 auf einem Mac ab 24 GB auch 1080p (LTX-2.5 bis 720p, bis es auf 24 GB gemessen ist; LTX-2.3 rundet die Seiten auf Schritte von 64 px; auf 16 GB brauchte 1080p den ganzen Speicher und etwa eine Stunde für 5 s).
- **Mit Ton** (LTX-2.3, LTX-2.5): aus macht das Video ohne Tonspur.
