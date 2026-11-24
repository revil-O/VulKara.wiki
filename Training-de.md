# Training

![Training](images/screenshots/de/training.jpg)

Bringt einem Modell mit deinen eigenen Bildern eine Person, ein Objekt oder einen Stil bei und erzeugt eine neue LoRA.

1. Gib der LoRA einen **Namen**. Aus dem Namen wird ein **Trigger-Wort** gebildet (zum Beispiel `paper_cranes_zqx`);
   du kannst es ändern.
2. **Modell für das Training**: SDXL (Diffusers-Runtime), FLUX.2 [klein], Krea 2, Z-Image oder ERNIE-Image (MLX-Runtime).
3. **Bilder**: 10–30 gute Bilder reichen. Verwende **Bilder hinzufügen** oder **Ordner hinzufügen**. Bei einem Ordner
   werden `.txt`-Dateien mit demselben Namen wie ein Bild als dessen Bildbeschreibung verwendet. Jede Bildbeschreibung
   beginnt mit dem Trigger-Wort. Beschreibe in den Bildbeschreibungen, was *nicht* gelernt werden soll, etwa Hintergrund
   oder Kleidung.
4. **Voreinstellung**: *Schnelltest* (100 Schritte), *Standard* (500), *Gründlich* (1200). Du kannst auch Schritte
   (10–5000), Auflösung (512/768/1024), Rank (8/16/32) und Lernrate einstellen.
5. **Training starten**. Zuerst durchläuft jedes Bild den Inhaltsfilter, wie Ergebnisse auch (*Bilder werden geprüft*;
   ist *Nacktheit in Ergebnissen erlauben* aus, gar keine Nacktheit); deine Bilder werden nur angesehen, nie verändert
   oder entfernt. Besteht eines nicht, startet das Training nicht, und das Feld nennt die Bilder, die herausmüssen. Die
   Bildbeschreibungen und das Trigger-Wort werden wie ein Prompt geprüft. Danach zeigt das Feld Phase, Schritt,
   Loss-Kurve und Restzeit. Der Mac bleibt wach, und das Erstellen pausiert während des Trainings.

Wenn es fertig ist, öffnet **Stärken vergleichen** die neue LoRA im Vergleich. Ungefähre Zeiten auf einem M2: SDXL
etwa 2,5 s pro Schritt bei 768 px, FLUX.2 [klein] 4B etwa 15 s, 9B etwa 30 s, Krea 2 etwa 45 s; auf dem Mac mini M4 mit 16 GB Z-Image Turbo etwa 17 s und ERNIE-Image Turbo etwa 21 s bei 512 px.

**Z-Image**: Auch Z-Image Turbo und Z-Image (Base) lassen sich trainieren. Für Turbo wird einmal ein Hilfsadapter
(`zimage_turbo_training_adapter` von ostris, Apache-2.0, 0,3 GB) in den Ordner für Hilfsdateien geladen und geprüft; er
erhält Turbos wenige Schritte während des Trainings. Er ist für kurze Trainings gedacht (eine Person, ein Gegenstand,
ein Stil); sehr lange Läufe können Turbo sie trotzdem nehmen, darum wird der Hinweis über *Standard* hinaus zum **!**.
Auf einem Mac mit 16 GB wird das Basismodell in 4 Bit trainiert (etwa 10 GB, kein Swap), ab 24 GB in 8 Bit.
**ERNIE-Image** (Turbo und Base) trainiert ohne Hilfsadapter, ebenso auf 16 GB in 4 Bit (etwa 11 GB) und ab 24 GB in
8 Bit.

![Training mit Z-Image Turbo](images/screenshots/de/training_zimage.jpg)
