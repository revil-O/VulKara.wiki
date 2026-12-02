# Text zu Bild

![Text zu Bild](images/screenshots/de/text.jpg)

Beschreibe das Bild im Prompt-Feld und drücke **Erstellen** (oder ⌘↩). Die Ergebnisse erscheinen unter dem Prompt als
Kacheln. Ein laufender Auftrag zeigt seinen Fortschritt auf seiner Kachel, ein wartender seinen Platz in der Reihe.
Klicke auf eine Kachel, um sie in der [großen Ansicht](Die-grosse-Ansicht-de#18-die-große-ansicht) zu öffnen.

- **×** in der Ecke einer Kachel nimmt sie aus der Liste (das Bild bleibt im Verlauf); bei einem laufenden Auftrag
  bricht es ihn ab. Abgebrochene und fehlgeschlagene Aufträge werden genauso entfernt.
- Eine Auftragskachel zeigt das Wesentliche. Der Zeiger auf ihrem **ⓘ** öffnet alle Details: den vollständigen Prompt,
  Größe, Schritte und Seed, einen Hinweis, wie das Bild entstanden ist, und bei einem fehlgeschlagenen Auftrag den
  ganzen Fehler.
- Ein **ⓘ** auf einem Bild öffnet dessen Hinweis auf dieselbe Weise, etwa wenn es mit Diffusers statt mit MLX erstellt
  wurde.
- **Schnell (8 Schritte)** (FLUX.1 [dev] und seine Finetunes, unter „Schritte“): das Bild in 8 statt 20–50 Schritten,
  mit alimamas Turbo-Alpha-LoRA und der Guidance 3,5 seiner Karte; Schritte und Guidance setzt die Option. Auf einem Mac
  mini mit 16 GB dauerte ein Bild mit 1024 px 4:18 statt 11:04 min (28 Schritte); die Bildaufteilung ändert sich, die
  Qualität bleibt. Der LoRA wird einmal mit dem Knopf neben der Option in deine LoRAs geladen (694 MB, die
  nicht-kommerzielle Lizenz von FLUX.1 [dev]).
- **Prompt-Upsampler** (FLUX 3 Image Klein, Text zu Bild, neben „Erstellen“): FLUX 3 ist auf ausführliche
  Szenenbeschreibungen trainiert; der Upsampler von Black Forest Labs (4 Bit, MLX) schreibt aus deinem Prompt zuerst
  eine solche – Motiv, Umgebung, Licht, Kamera, Farben. Ein Prompt, der schon alles beschreibt, geht unverändert,
  ebenso der Prompt einer Bearbeitung mit Bild. Er wird einmal geladen (5,7 GB), mit dem Button neben der Option oder
  auf der Seite Modelle (Helfermodelle); er belegt den Speicher nur für den Prompt (etwa 30 s) und wird danach
  freigegeben, und die Beschreibung, die er geschrieben hat, wird zur Notiz des Bildes.

  ![Text zu Bild mit FLUX 3: die Option Prompt-Upsampler neben „Erstellen“](images/screenshots/de/generate_upsampler.jpg)

- **Prompt-Enhancer** (ERNIE-Image, Text zu Bild, neben „Erstellen“): Dieselbe Option startet bei ERNIE-Image den
  Enhancer von Baidu (Ministral 3 3B, 16 Bit, 7,7 GB einmal geladen), der einen kurzen Prompt zu einer ausführlichen
  Beschreibung umschreibt; ausgeschaltet geht der Prompt, wie er geschrieben ist. Die Beschreibung wird zur Notiz des
  Bildes; auf einem 16-GB-Mac wird das Bildmodell entladen, während der Enhancer schreibt. Er schreibt Englisch, egal in welcher Sprache der Prompt
  ist; etwa eine Minute auf einem M2.

- **EU-KI-Kennzeichnung** (neben „Erstellen“): setzt das Symbol der Europäischen Kommission für KI-Inhalte sichtbar in
  die rechte untere Ecke jedes Bildes. *AI GENERATED* für Bilder aus einem Prompt (Text, Illusion), *AI MODIFIED*, wo
  ein Bild von dir verändert wird (Bild, Inpainting), oder das runde *AI*. **Automatisch** nimmt das schwarze Symbol
  auf einer hellen Ecke und das weiße auf einer dunklen; *Dunkel* und *Hell* legen es fest. Größen klein, mittel und
  groß; **Dezent** ist das Symbol mit 50 % Transparenz. Eine Vorschau zeigt das gewählte Symbol. Es wird eingesetzt,
  sobald der Inhaltsfilter das Bild durchgelassen hat; den Hinweis trägt jedes Bild ohnehin in seiner Datei. Nicht
  für Videos.
- Ein gekennzeichnetes Bild behält eine Kopie ohne Kennzeichnung (im versteckten Ordner `.unlabelled` daneben). Dient
  es als Eingabe für Bild, Inpainting, Verbessern, Vergrößern oder Restaurieren, wird diese Kopie genommen, sodass das
  neue Bild eine einzige Kennzeichnung bekommt, statt dass die alte durchscheint. Wird ein Verlaufseintrag mit seinen
  Dateien in den Papierkorb gelegt, wandert die Kopie mit.

  ![Der Schalter für die Kennzeichnung](images/screenshots/de/ai_label.jpg)

  ![Die Details eines Auftrags, geöffnet mit dem Zeiger auf seinem ⓘ](images/screenshots/de/job_details.jpg)

| Einstellung | Bereich | Was sie bewirkt |
| --- | --- | --- |
| **Modell** | installierte Bildmodelle | Das Modell bestimmt den Großteil des Aussehens. Unter [Modell wechseln](#modell-wechseln) steht, was sich damit ändert. |
| **Stil** | 20 Stile in 4 Gruppen | Bettet den Prompt in eine Stilvorlage ein, siehe [Stile](Stile-de#4-stile). |
| **Größe** | 1:1, 4:3, 3:2, 16:9, 3:4, 2:3, 9:16 | Jede Kachel zeigt ihre Proportionen. Die Größe wird passend zur Pixelzahl gewählt, auf die das Modell trainiert wurde. Breite und Höhe lassen sich auch direkt wählen. |
| **Schritte** | 1–80 | Mehr Schritte bringen mehr Details, bis zu einem gewissen Punkt. 20–30 passt für die meisten Modelle; Turbo-Modelle brauchen 4–8, mehr dauert nur länger. |
| **Guidance** | 0–20, in Schritten von 0,1 | Wie genau das Bild dem Prompt folgt. Das Lineal über dem Regler markiert 0, 5, 10, 15 und 20. SDXL arbeitet am besten mit 5–7, SD 1.5 mit 7–9, FLUX mit 3–4. |
| **Steuerung** | Keine, Pose, Tiefe, Kanten, Strichzeichnung, Skizze, Kachel | Lenkt den Bildaufbau mit einem Steuerbild, siehe unten. Nur sichtbar, wenn das Modell es unterstützt. |
| **Sampler** | je nach Familie | Das Verfahren, das Schritt für Schritt das Rauschen entfernt. *Standard* ist der eigene des Modells. Die zweite Liste legt den Rauschverlauf fest (Karras, Exponential, Beta); sie ist aus, solange der Sampler auf *Standard* steht. |
| **Seed** | Zahl oder leer | Derselbe Seed mit denselben Einstellungen ergibt dasselbe Bild. Leer heißt zufällig; der Würfel-Button stellt wieder auf zufällig. |
| **Seeds** (mehrere Bilder) | Hochzählen oder Jedes zufällig | Hochzählen: Die Bilder bekommen den Seed, dann Seed + 1, + 2 … Jedes zufällig: Jedes Bild bekommt einen eigenen zufälligen Seed. Der Verlauf behält den Seed jedes Bildes, „Erneut erzeugen“ trifft also genau dieses Bild. |
| **Bilder** | 1–20 | Wie viele Bilder erstellt werden, jedes mit eigenem Seed. |
| **LoRAs** | bis zu 3 | Erweiterungen, die dem Modell einen Stil, eine Person oder ein Objekt beibringen, jede mit eigener Gewichtung (−2 bis 2; − und + daneben ändern sie in Zehntelschritten, auch am Handy). Angeboten werden nur LoRAs der Familie des Modells. |
| **Nicht im Bild** | Text | Der Negativ-Prompt: was nicht erscheinen soll. Nur sichtbar, wenn das Modell einen unterstützt. |

### Gesichter verfeinern (SD 1.5, SDXL)

SD 1.5 und SDXL malen kleine Gesichter oft verschwommen oder verzerrt (Ganzkörperbilder, Gruppen, Straßen). Mit
**Gesichter verfeinern** wird nach dem Bild jedes der vier größten Gesichter neu gemalt: der Bereich darum in voller
Bildgröße, mit demselben Modell, Prompt und Seed bei **Stärke** 40 % (20–60 %), und weich zurückgesetzt. Ein Gesicht,
das schon einen großen Teil des Bildes füllt (ein Porträt), bleibt, wie es ist; der Hinweis zum Auftrag nennt, wie
viele Gesichter verfeinert wurden. Der Gesichtsfinder (YuNet, MIT, 0,2 MB) wird einmal geladen; ein weiteres Modell
ist nicht nötig, der Speicher bleibt wie beim Bild selbst.

Auf einem Mac mini mit 16 GB brauchte jedes Gesicht mit SD 1.5 etwa 10–25 s, mit SDXL 40–70 s (MEASUREMENTS 7cf). In
einer Menschenmenge wird ein winziges Gesicht samt Kopf neu gemalt, ein verschwommener Passant kann dann ein anderer
werden. Nur für SD-1.5- und SDXL-Modelle auf der Diffusers-Engine, bei Text zu Bild und Bild zu Bild.

![Gesichter verfeinern](images/screenshots/de/generate_face_detail.jpg)

### Modell wechseln

Das erste Modell einer Seite bringt seine eigenen Schritte, seine Guidance und Größe mit. Danach behält die Wahl eines
anderen Modells die Einstellungen bei, damit sich Modelle mit denselben Werten vergleichen lassen:

- **Schritte, Guidance, Seed und Größe** bleiben, wie sie sind. Weichen sie vom Vorschlag des neuen Modells ab,
  erscheint über den Reglern neben **Modellvorgaben** ein oranges **!**: Der Zeiger darauf zeigt den Vorschlag
  (*Dieses Modell empfiehlt 4 Schritte und Guidance 0, 1024×1024*), und der Button stellt ihn ein.
- **Woher der Vorschlag kommt**: Nennt die Modellkarte sie, werden die Schritte, die Guidance, der Sampler, der
  Sigma-Verlauf und der Negativ-Prompt des Herstellers beim Import gelesen und zu den eigenen Vorgaben des Modells;
  der Hinweis nennt dann auch den Sampler (*Der Hersteller empfiehlt den Sampler DPM++ SDE Karras.*), und
  **Modellvorgaben** stellt ihn mit ein. Sagt die Karte nichts, bleiben die Werte, die VulKara für die Familie des
  Modells vorsieht.
- **Werte, für die das Modell nicht gemacht ist**, bekommen ein oranges **!** neben *Schritte* oder *Guidance*, mit
  einem Button, der den eigenen Wert des Modells einstellt: mehr als doppelt so viele Schritte, wie ein destilliertes
  Modell vorsieht (*Gemacht für 4 Schritte: Mehr dauern länger, ohne das Bild zu verbessern.*), Guidance bei einem
  Modell, das keine hat (FLUX.1 [schnell], ein destilliertes FLUX.2 [klein]), und Guidance über 1 bei einem Modell,
  das ohne sie gemacht wurde (SDXL Turbo, Z-Image-Turbo, Chroma1-Flash), wo jeder Schritt doppelt läuft. Auf der
  Leinwand steht das **!** neben *Schritte*.
- Nur eine **Größe**, die das neue Modell nicht berechnen kann, ändert sich, und zwar auf die nächstliegende, die es
  in denselben Proportionen kann (SD 1.5 geht bis 768 px). Zurück bei einem Modell, das sie kann, kehrt die zuvor
  gewählte Größe zurück, sofern du sie zwischendurch nicht geändert hast.
- **Sampler**: Der gewählte Sampler bleibt gewählt. Ein Modell, das ihn nicht hat, läuft mit seinem Standard; ein
  oranges **!** neben *Sampler* sagt das, wenn der Zeiger darauf steht. Beim Zurückwechseln kommt er wieder.
- **Nur die Sampler des Herstellers**: Nennt die Modellkarte die Sampler, mit denen der Hersteller das Modell nutzt,
  zeigt die Liste nur diese, mit *Standard* (dem empfohlenen) zuerst; ein (i) neben *Sampler* sagt das. Nennt die Karte
  keinen, bleibt die volle Liste.
- Was das neue Modell nicht annehmen kann, entfällt: LoRAs einer anderen Familie und eine Steuerungsart, die es nicht
  hat. Der eigene Negativ-Prompt eines Modells wird nur eingetragen, wenn das Feld leer ist.
- Ein Modell, das die App erkannt hat, aber noch nicht ausführen kann, meldet das auf der Seite, bevor etwas gesendet
  wird.

### Steuerbilder (ControlNet)

**Steuerung** behält den Bildaufbau eines Steuerbildes bei:

![Eine im Pose-Editor gezeichnete Pose (links) und das damit erstellte SDXL-Bild (rechts)](images/controlnet_example.jpg)


| Art | Steuerbild | SD 1.5 | SDXL | SD 3.5 M | SD 3.5 L | FLUX.1 |
| --- | --- | :-: | :-: | :-: | :-: | :-: |
| Pose | ein Skelett aus dem [Pose-Editor](Pose-Editor-de#11-pose-editor) oder ein Foto, dessen Pose erkannt wird | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> |
| Tiefe | eine Tiefenkarte oder ein Foto, dessen Tiefe geschätzt wird | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> |
| Kanten (Canny) | weiße Kanten auf Schwarz oder ein Foto, dessen Kanten nachgezogen werden | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> |
| Strichzeichnung | eine Strichzeichnung oder ein Foto, das zu einer wird | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> |
| Skizze | eine grobe Skizze oder ein Foto, das auf eine reduziert wird | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> |
| Kachel | ein Bild, dessen Inhalt erhalten bleibt, während Details neu gemalt werden | | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | | <img src="images/icons/check.svg" width="14" height="14" alt="ja"> | |

- Lass **Es ist ein Foto: zuerst aufbereiten** eingeschaltet, wenn das Steuerbild ein normales Foto ist. Schalte es
  aus, wenn das Steuerbild schon ein Skelett, eine Tiefenkarte oder ein Kantenbild ist.
- **Tiefenmodell** (bei Tiefe und einem Foto): *Small* (schnell, Standard) oder *Base* (feinere Kanten: Haare, Pflanzen, dünne Masten; 0,2 s, einmal geladen, 390 MB, nicht kommerzielle Lizenz).
- **Gewichtung** (0–2) legt fest, wie streng das Ergebnis dem Steuerbild folgt.
- Das Steuerungsmodell wird beim ersten Einsatz heruntergeladen.

### Text und Layouts (MOSS-Image)

MOSS-Image schreibt Text ins Bild (Englisch und Chinesisch): in Anführungszeichen, mit Zeilenumbrüchen, wo sie
hingehören. Ein Layout legt fest, wo etwas steht: Der Prompt ist dann das JSON, das ComfyUIs Node *MOSS-Image Layout
Prompt* schreibt, mit einer Beschreibung des ganzen Bildes und einem Eintrag je Kasten. Ein Kasten ist `[oben, links,
unten, rechts]` in Pixeln von der Bildmitte aus (ein Poster mit 768 px reicht von −384 bis 384); ein Eintrag ist `text`
(mit dem zu schreibenden Text), `object` oder `character`:

```json
{"summary":{"caption":"A poster for a bakery, warm morning light, clean typography"},
 "items":[{"label":"text","caption":"headline in bold serif letters","text":"FRESH BREAD","bbox":[-340,-300,-220,300]},
          {"label":"object","caption":"a round loaf of sourdough bread on a wooden board","bbox":[-150,-250,250,250]},
          {"label":"text","caption":"small caption line","text":"baked every morning","bbox":[300,-200,360,200]}],
 "bbox_coord_space":"abs_centralized","bbox_format":"yxyx"}
```

Als Prompt einfügen: Das Bild folgt den Kästen. Bild zu Bild und LoRAs gehen wie bei anderen Modellen (ComfyUI
bildet die Schichten einer LoRA auf die zusammengelegten Modelldateien ab).

### Design und Text (Ming-Image)

Ming-Image 0.2 Design (inclusionAI, MIT) ist für Gestaltung gemacht: Poster, Produktbilder, UI-Entwürfe und Text im
Bild. Setz jedes Wort, das erscheinen soll, in Anführungszeichen und sag, was es ist (Überschrift, Unterzeile, Knopf)
und wie es aussieht. Es läuft mit ComfyUI und den Einstellungen des Herstellers, 12 Schritte und Guidance 1 (also kein
Negativ-Prompt), auf Macs mit 16 oder 24 GB bei 1024 px und ab 32 GB bei 2048 px. Auf einem Mac mini M4 mit 16 GB
dauert ein Bild bei 1024 px etwa 7 Minuten (etwa 21,5 s pro Schritt); dort kann sein Text-Encoder (12,8 GB) beim Lesen
eines neuen Prompts auslagern, das zeigt die Karte mit einem orangen **!**, und der Auftrag vermerkt es. Derselbe Prompt
noch einmal geht schneller. Bild zu Bild funktioniert: Bei Stärke 0,5 behält es den Aufbau des Fotos und ändert Licht
und Jahreszeit, bei 0,8 malt es eine neue Szene im selben Aufbau. LoRAs werden für Ming-Image nicht angeboten: Seine
LoRAs lassen sich von denen für Z-Image nicht unterscheiden.

Ein Bildteil, den du selbst importierst (eine GGUF-Datei, die bf16- oder int8-Datei von Comfy-Org), wird als Ming-Image
erkannt und bekommt Text-Encoder und VAE aus dem Repository von Comfy-Org. Ming-Dateien, die ein früheres VulKara für
Z-Image gehalten hat, werden beim nächsten Start zu Ming-Image umgeordnet: Text-Encoder und VAE werden vor ihrem ersten
Bild geladen, und die Z-Image-Teile, die das Modell nicht mehr braucht, wandern in den Papierkorb.
