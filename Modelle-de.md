# Modelle

**Empfohlen** beginnt mit dem Mac, auf dem die App läuft (zum Beispiel *MacBook Pro (13-inch, M2, 2022) · 24 GB*); ein
Modell, das nur per Streaming von der SSD passt, zeigt *SSD-Streaming* mit einem **!**.

Die Seite Modelle hat fünf Tabs: **Installiert**, **Empfohlen**, **Hinzufügen**, **Radar** und **Updates**. Downloads und Importe laufen
nacheinander und werden oben auf der Seite mit ihrem Fortschritt gezeigt. Modelle und LoRAs werden nur installiert,
solange auf dem Modelllaufwerk mindestens 50 GB frei sind; mit weniger lehnt der Import ab und nennt den freien Platz
(die Finder markieren solche Karten und installieren sie nicht). Kommen bei einem Download 3 Minuten lang keine Daten
an, wird er abgebrochen und einmal neu versucht; hängt er wieder, endet der Import mit dem Hinweis, die
Internetverbindung zu prüfen (schon vollständig geladene Dateien bleiben erhalten). Ein langsamer Download läuft weiter,
solange Daten ankommen.

### Installiert

![Installierte Modelle](images/screenshots/de/models.jpg)

#### Hilfsmodelle

![Hilfsmodelle](images/screenshots/de/models_helpers.jpg)

**Hilfsmodelle** (oder *Alle*, unter den Modellen und LoRAs) zeigt die kleinen Modelle, die die Werkzeuge der App
nutzen, in einer eigenen Farbe, jedes mit einem Bild dessen, was es tut: den **Inhaltsfilter** (Nacktheit und
Altersschätzung), **Restaurieren** (LaMa füllt Schäden auf, DDColor koloriert), die **Pose- und Tiefenerkennung**
(DWPose, Depth Anything), die **ControlNets** jeder Modellfamilie, **Real-ESRGAN** für Vergrößern und die
**Fotowerkzeuge** von Verbessern. Die Zahl sagt, wie viele davon auf diesem Mac sind.

- Jedes wird ohnehin heruntergeladen, wenn es zum ersten Mal gebraucht wird; **Herunterladen** holt es vorab (nützlich,
  bevor du offline gehst).
- **In den Papierkorb legen** gibt seinen Platz frei; es kommt zurück, wenn es das nächste Mal gebraucht wird. Der
  Inhaltsfilter ist *Erforderlich*: Er prüft jedes Ergebnis und kann nicht entfernt werden.
- Jedes Hilfsmodell wird in einer festen, geprüften Version geholt (Commit und SHA-256), nie ungesehen in einer neueren;
  eines, das schon vorher heruntergeladen wurde, wird einmal geprüft.

**Installiert** listet alles auf diesem Mac, nach Art gruppiert: **Bildmodelle**, **Videomodelle** und **LoRAs**, jede
Gruppe mit eigener Farbe und ihrer Anzahl. *Alle / Modelle / LoRAs* und die Suche grenzen die Liste ein. Eine
Modellkarte zeigt ihre Architektur und den Arbeitsspeicher, den sie braucht, *braucht etwa … GB RAM (berechnet)*: das
(i) daneben erklärt, dass er aus dem Modell mit seiner Komprimierung gerechnet ist, plus Reserve für macOS und andere
Programme, eine LoRA-Karte die Familie (und
Unterbasis), für die sie gedacht ist, und ihre Trigger-Wörter, dazu ein Etikett *ComfyUI* oder *Video*, wo es zutrifft.
Die Tasten auf einer Karte:

- <img src="images/icons/layers.svg" width="14" height="14" alt="LoRAs"> (nur Modelle): LoRAs für dieses Modell auf Civitai oder Hugging Face, siehe [LoRAs für ein Modell](#loras-für-ein-modell).
- der Pfeil öffnet seine Quellseite auf Hugging Face oder Civitai;
- der Stift gibt ihm einen eigenen Namen in der App, siehe [Namen in der App](#namen-in-der-app);
- **Im Finder anzeigen** zeigt seinen Ordner, und **In den Papierkorb legen** entfernt es (es lässt sich aus dem
  Papierkorb zurücklegen). Ein Modell, das als Ordner an Ort und Stelle hinzugefügt wurde, wird nur abgemeldet; seine
  Dateien bleiben, wo sie sind.

### Von einem anderen Mac kopierte Modelle

Ein Import trifft Entscheidungen für den Mac, auf dem er läuft: den Speicherplan, ob eine FP8-Datei als 8-Bit-GGUF
gespeichert wird, die komprimierten Kopien für später. Ein Modellordner, der von einem anderen Mac kopiert wurde (zum
Beispiel auf einem Mac mit 24 GB importiert und auf einen mit 16 GB kopiert), wurde nicht hier importiert und läuft
deshalb hier nicht: Seine Karte zeigt *Auf einem anderen Mac importiert* mit einem **!**, das sagt, welcher Mac (anhand
seines Arbeitsspeichers), und ein Auftrag, ein Einbacken oder ein Training damit wird mit demselben Rat abgelehnt. Zwei
Tasten auf seiner Karte:

- **Erneut importieren** legt die Kopie in den Papierkorb und importiert das Modell auf diesem Mac erneut von seiner
  Quelle, unter demselben Namen: die Datei auf diesem Mac (wenn sie noch am selben Ort liegt), das Hugging-Face-Repository
  oder die Civitai-Seite. Zuerst wird es geprüft; ein Modell, das hier nicht importiert werden kann (zu groß für diesen
  Mac), bleibt, wie es ist.
- **Entfernen** legt es in den Papierkorb.

Ohne seine Originaldatei (eine Datei, die nicht auf diesem Mac liegt, ein gebackenes Modell) gibt es nur **Entfernen**:
Entferne es und importiere das Modell aus seiner Datei unter **Hinzufügen**. Jeder Import vermerkt den Mac, auf dem er
gemacht wurde, in `model.json` (`imported_on`: eine aus dem Mac gebildete ID, nicht seine Seriennummer oder UUID, und
sein Arbeitsspeicher); ältere Importe werden am Arbeitsspeicher erkannt, für den ihr Plan gemacht wurde.

**Unvollständige Modelle.** Ein Modell, dessen Ordner keine Gewichtsdateien enthält (ein abgebrochener Import oder gelöschte Dateien), trägt auf seiner Karte *Unvollständig – erneut importieren oder entfernen* mit einem **!**, das den Grund nennt; ein Auftrag, ein Einbacken oder ein Training damit wird mit einem klaren Satz abgelehnt statt mit einem Engine-Fehler. **Erneut importieren** und **Entfernen** wirken wie oben beschrieben; ohne bekannte Quelle gibt es nur **Entfernen**. Ein Modell, dessen Dateien auf einem nicht angeschlossenen Laufwerk liegen, wird nicht markiert.

**Speicher knapp.** Qwen-Image 2.1 (Diffusers) trägt auf einem Mac mit 16 GB die Marke *Speicher knapp*: Sein Speicherplan enthält die Spitze beim Lesen eines neuen Prompts (gemessen etwa 12,3 GB, [Messungen](https://github.com/revil-O/VulKara/blob/main/docs/MEASUREMENTS.md) 7do), etwas mehr, als der Plan frei lässt. Das **!** erklärt es, auch die einmalige Umwandlung in 8 Bit beim ersten Start, die den Swap nutzt. Bei 24 GB ist die Marke gerechnet, nicht gemessen. Früher importierte Modelle bekommen die Marke durch die einmalige Prüfung der Bibliothek beim ersten Start dieser Version.

### Modellfamilien

| Familie | Runtime | Hinweise | Modell / Bilder kommerziell |
| --- | --- | --- | --- |
| Stable Diffusion 1.5, 2.x | Diffusers | auch Inpainting-Checkpoints | ja / ja (Open RAIL, Nutzungsbeschränkungen) |
| SDXL, inkl. Turbo, Pony, Illustrious, NoobAI | Diffusers | LoRAs von Pony, Illustrious und NoobAI werden von reinen SDXL-LoRAs unterschieden; auch Inpainting-Checkpoints (9 Kanäle); eine Checkpoint-Datei wird einmal zu einem Diffusers-Ordner (beim Import, ein älterer Import beim ersten Laden), der beim Laden auf 16 GB weniger Swap braucht | ja / ja (Open RAIL++) |
| Stable Diffusion 3.5 Medium / Large | Diffusers | | mit Auflagen (unter 1 Million USD Umsatz) |
| FLUX.1 [schnell] / [dev] | Diffusers oder MLX | auch GGUF-Dateien | schnell ja / ja; dev nein / ja |
| Chroma (Chroma1-HD, -Base, -Flash, Fine-Tunes) | Diffusers | echte Guidance mit Negativ-Prompt (zwei Durchgänge pro Schritt, daher langsamer als FLUX.1; Chroma1-Flash braucht 12 Schritte und keine Guidance – etwa 7 Minuten pro Bild bei 1024 px auf einem M2 mit 24 GB statt etwa 52); auf M1/M2 in float16 gerechnet, etwa 40 % schneller als bfloat16; safetensors und GGUF; Einzeldateien nehmen T5 und VAE von FLUX.1 | ja / ja (Apache 2.0) |
| FLUX.2 [klein] 4B / 9B, FLUX.2 [dev] | Diffusers; [klein] auch MLX; [klein] 4B auch als fertiges MLX-Paket in 4 Bit (Text zu Bild) | Bild zu Bild nimmt das Bild als Referenz; LoRAs nach Größe getrennt | 4B ja / ja; 9B und [dev] nein / ja |
| Qwen-Image (und sein Update 2512) | Diffusers | GGUF-Dateien oder das Repository; echte Guidance | ja / ja (Apache 2.0) |
| Qwen-Image 2.1 | Diffusers (diffusers 0.41, Einstellungen → Runtimes → Aktualisieren); ein eigener Import ab 36 GB auch MLX (Text zu Bild; gerechnet, nicht gemessen) | GGUF-Dateien oder das Repository; erstellt und bearbeitet | nein / nein (Qwen Research License) |
| Z-Image (Z-Image-Turbo, Z-Image Base, Fine-Tunes) | Diffusers; das Repository auch MLX (Text zu Bild); Z-Image Turbo auch als fertiges MLX-Paket in 4 Bit (Text zu Bild) | Turbo: 9 Schritte ohne Guidance; Base: etwa 30 Schritte mit Guidance 3–5 und einem Negativ-Prompt (der Name oder das Basismodell bei Civitai sagt, welches; Guidance bis 1 ist aus); safetensors (auch FP8) und GGUF, Einzeldateien bekommen den Qwen3-Text-Encoder und das VAE aus dem Turbo- oder Base-Repository; Bild zu Bild und Inpainting mit Diffusers. Getestet auf einem M2 mit 24 GB: Turbo etwa 5½ Minuten pro Bild bei 1024 px mit MLX (8 Bit), 6½ mit Diffusers; Base etwa 33 Minuten bei 30 Schritten mit Guidance (MLX); LoRAs mit kohya- und ComfyUI-Namen in beiden Runtimes | ja / ja (Apache 2.0) |
| Krea 2 | MLX | | mit Auflagen (unter 1 Million USD Umsatz, Inhaltsfilter erforderlich) |
| FLUX 3 Image Klein (destilliert, Base) | MLX (flux3-mlx) | das Repository von Black Forest Labs (18,9 GB Download, etwa 19 GB RAM) oder die MLX-Repositories von VisualInference in 6 Bit (8,4 GB, läuft auf 16-GB-Macs) und 8 Bit (9,6 GB); destilliert: 16 Schritte ohne Guidance, Base: 50 Schritte mit Guidance 3,5; Bild zu Bild nimmt das Bild als Referenz; LoRAs in den Namen von Black Forest Labs, diffusers und kohya; etwa 6 Minuten pro Bild bei 1024 px auf einem M2 mit 24 GB | nein / mit Auflagen (unter 5 Millionen USD Umsatz, Inhaltsfilter und KI-Kennzeichnung) |
| Ideogram 4 | MLX | lehnt Nacktheit von sich aus ab | nein / nein |
| Anima | ComfyUI | | nein / ja |
| Lumina 2 (NetaYume, Neta Lumina) | ComfyUI | der System-Prompt, den das Modell erwartet, kommt von selbst vor den Prompt (die Anime-Fine-Tunes nutzen ihren eigenen); etwa 30 s pro Schritt bei 1024 px auf einem M2 mit 24 GB | ja / ja (Apache 2.0) |
| ERNIE-Image (Turbo, SFT) | MLX | stark bei Text im Bild, Postern und Comics; Turbo 8 Schritte ohne Guidance, etwa 6 Minuten pro Bild bei 1024 px (4 Bit) auf einem M2 mit 24 GB; eigener Prompt-Enhancer auf Wunsch (Option Prompt-Enhancer neben „Erstellen“, 7,7 GB einmal geladen); Text zu Bild | ja / ja (Apache 2.0) |
| Fibo 2.0 Edit Turbo (auch Dev) | ComfyUI; MLX (8 Bit) | Das 8B-Modell von Bria AI; Qwen3-VL 4B liest Prompt und Bild (8 Bit, auf der CPU), der Transformer in 8 Bit, gerechnet in float16; bearbeitet ein Bild nach Anweisung (Bild zu Bild), nur innerhalb einer Maske (Inpainting, AI Canvas) und malt neue Bilder, 4 Schritte ohne Guidance (Dev: 50 Schritte, Guidance 5, zwei Durchläufe pro Schritt: etwa eine Stunde pro neuem Bild, zwei pro Bearbeitung): etwa 6 Minuten pro Bearbeitung und 3 pro neuem Bild bei 1024 px auf einem M2 mit 24 GB; eine Bearbeitung braucht etwa 14,5 GB, also nicht für Macs mit 16 GB; dort läuft die MLX-Version (8-Bit-Dateien von mflux-community: etwa 11 GB, der Text-Encoder nur für den Prompt, etwa 7 Minuten pro Bearbeitung); bis zu vier Bilder zusammen (Weitere Bilder), LoRAs im Diffusers- oder ComfyUI-Layout (jede Runtime bekommt ihres, einmal umgewandelt) | nein / nein (CC BY-NC 4.0) |
| MOSS-Image (auch die 8-Schritt-Version mit DMD) | ComfyUI | Text im Bild (Englisch und Chinesisch), Poster und Layouts; Qwen 3.5 9B liest den Prompt (4 Bit, auf der CPU), der Transformer in 8 Bit, gerechnet in float16 (Größen bis 2048 px); die Einstellungen des Herstellers: 50 Schritte, Guidance 3, Schicht 22 im negativen Zweig ausgelassen, etwa 48 s pro Schritt bei 1024 px auf einem M2 mit 24 GB (40 Minuten pro Bild); die 8-Schritt-Version ohne Guidance etwa 4½ Minuten; höchstens 8,4 GB auf 16 GB; Text zu Bild, Bild zu Bild und LoRAs; Layouts als JSON (Kapitel 3) | ja / ja (Apache 2.0) |
| Ming-Image 0.2 Design | ComfyUI | das 6B-Modell von inclusionAI für Gestaltung, Poster und Text im Bild; Ling-mini-2.0 liest den Prompt (W4A8, 12,8 GB), der Bildteil in 8 Bit (die Dateien von Comfy-Org; ein selbst importierter Bildteil, auch GGUF, bekommt denselben Text-Encoder und VAE); die Einstellungen des Herstellers: 12 Schritte, Guidance 1, Euler; 1024 px auf 16 und 24 GB, 2048 px ab 32 GB; etwa 21,5 s pro Schritt bei 1024 px auf einem Mac mini M4 mit 16 GB (etwa 7 Minuten pro Bild), dort kann der Text-Encoder auslagern; Text zu Bild und Bild zu Bild, keine LoRAs | ja / ja (MIT) |
| AuraFlow, Pony V7 | ComfyUI; das Repository Diffusers | auf ComfyUI der Transformer als GGUF (Ponys Q8_0 / Q4_0); Prompts werden wie in Ponys Workflow auf 768 Token aufgefüllt; etwa 50 s pro Schritt bei 1024 px auf einem M2 mit 24 GB; die Repositories (fal/AuraFlow-v0.3, purplesmartai/pony-v7-base) auf Diffusers, dort mit 16 GB in 8 Bit; LoRAs für ComfyUI laufen auf beiden | mit Bedingungen (Pony License) |
| Wan 2.2 5B / 14B (Video) | ComfyUI | aus einem Startbild | ja / ja (Apache 2.0) |
| LTX-2.3 (Video mit Ton) | MLX (ltx-2-mlx) | die 4-Bit-MLX-Dateien von dgrauet (20,5 GB) und Gemma 3 12B als Hilfsmodell (8,1 GB); aus dem Prompt oder einem Startbild, 1–5 s mit 24 fps, auf 8 + 3 Schritte destilliert; etwa 5 Minuten für 2 s und 10 für 5 s in 896 × 512 auf einem Mac mini M4 mit 16 GB, höchstens 9,6 GB | mit Bedingungen (unter 10 Mio. US-Dollar Umsatz) |
| LTX-2.5 (Video mit Ton) | MLX (ltx-2-mlx) | das 4-Bit-MLX-Paket von dgrauet (30,2 GB, zugangsbeschränkt: Lizenz auf Hugging Face annehmen, Zugangstoken), das Textmodell Gemma 4 darin; aus dem Prompt oder einem Startbild, 1–20 s oder „Automatisch“, 24 oder 30 fps, bis 720p, auf 8 + 3 Schritte destilliert; etwa 5 Minuten für 2 s, 8–10 für 5 s und 35–52 für 20 s (768 × 512 bis 704 × 704) auf einem Mac mini M4 mit 16 GB, höchstens 9,7 GB | mit Bedingungen (LTX-2.x Community License, unter 10 Mio. US-Dollar Umsatz) |

Die Seite Lizenzen enthält die vollständigen Bedingungen. *Bevorzugte Runtime* in den Einstellungen entscheidet
zwischen Diffusers und MLX, wo beide ein Modell ausführen können.

### Namen in der App

Der Stift auf einer Karte (und im LoRA-Feld) gibt einem Modell oder einer LoRA einen eigenen Namen, zum Beispiel
*Juggernaut XL – Fotos* für `JuggernautXL_v7_f8_SDXL`. Nur die App verwendet diesen Namen, in den Modelllisten, der
Auftragsleiste, dem Verlauf und der großen Ansicht. Der Ordner und seine Dateien behalten ihre Namen, sodass Aufträge,
der Verlauf und *Diese Einstellungen verwenden* das Modell weiterhin finden. Die Karte zeigt den Ordnernamen unter dem
neuen, und die Suche findet beide Namen. Lass das Feld leer und speichere, um den Ordnernamen zurückzuholen. Der Name
wird als `display_name` in der `model.json` des Modells gespeichert (`lora.json` bei LoRAs), sodass er bei einer
Neuinstallation der App nicht verloren geht.

### LoRAs für ein Modell

![LoRAs für ein Modell](images/screenshots/de/lora_finder.jpg)

<img src="images/icons/layers.svg" width="14" height="14" alt="LoRAs"> auf der Karte eines Modells listet LoRAs, die auf Civitai oder Hugging Face für dieses Modell gemacht wurden,
die meistgeladenen zuerst. **LoRAs finden** über den Karten tut dasselbe, ohne zuerst ein Modell zu wählen. Die Liste
folgt der Basis des Modells: Ein Pony- oder Illustrious-Checkpoint bekommt Pony- oder Illustrious-LoRAs (anhand dessen,
was Civitai über den Checkpoint sagt, oder anhand seines Namens), ein FLUX.1-[dev]-Modell bekommt FLUX.1-[dev]-LoRAs,
ein FLUX.2-[klein]-9B-Modell bekommt [klein]-9B-LoRAs. Das Menü neben dem Quellenschalter wählt eine andere Basis, und
das Suchfeld (Return) grenzt die Liste ein.

Jede Karte zeigt eine Vorschau, die Ersteller, die Basis, Downloads, Likes, Trigger-Wörter, die Größe und eine Zeile
zur Lizenz. **Installieren** legt die LoRA in die Downloads oben auf der Seite; danach erscheint sie unter LoRAs und auf
der Seite LoRA. Bei einem Hugging-Face-Repository mit mehreren Dateien wählt das Menü auf der Karte die Datei. Bei einer Civitai-LoRA oder einem Civitai-Modell mit mehreren Versionen wählt das Menü **Version** eine aus (Name, Basis, Datum; *für eine andere Basis*, *installiert*); Bild, Triggerwörter und Größe folgen der Wahl. Eine zweite Version von etwas Installiertem kommt daneben, mit der Version im Namen. Manche
LoRAs brauchen ein Zugriffstoken oder eine auf ihrer Seite akzeptierte Lizenz; die Karte sagt es dann. Der Pfeil öffnet
die Seite der LoRA im Browser.

Solange Nacktheit nicht erlaubt ist (Einstellungen → Inhalte), werden LoRAs und Bilder für Erwachsene ausgeblendet:
die, die Civitai als für Erwachsene markiert, so taggt oder benennt, und Hugging-Face-Repositorys mit dem Tag
*not-for-all-audiences*. Ist Nacktheit erlaubt, werden als für Erwachsene markierte Vorschauen unscharf gezeigt, bis du
sie anklickst. Die Listen werden ohne Token von den öffentlichen Seiten beider Websites gelesen und zehn Minuten lang
aufbewahrt; eine Suche sendet nichts außer der Basis und den Suchwörtern.

### Modelle finden

![Modelle finden](images/screenshots/de/model_finder.jpg)

**Modelle finden** über den Karten sucht auf Civitai oder Hugging Face nach ganzen Modellen, die auf einem Basismodell
aufbauen: Checkpoints auf Civitai, Fine-Tunes auf Hugging Face (ein Repository im Diffusers-Aufbau wird ganz
übernommen, sonst die Checkpoint-Datei auf oberster Ebene; das Menü auf der Karte wählt eine andere Datei). Das Menü
neben dem Quellen-Schalter wählt die Basis, sortiert nach den wichtigsten Modellgruppen (Stable Diffusion, SDXL,
FLUX, Qwen-Image, Z-Image, Krea · Ideogram · ERNIE, Anima · Lumina · Pony V7, Wan); die LoRA-Liste nutzt dieselben Gruppen. *Alle Basismodelle*, der erste Eintrag und der Start von *Modelle finden*, sucht ohne Basis auf ganz Civitai oder Hugging Face; die Suchwörter grenzen ein. ControlNets,
IP-Adapter, Upscaler und LoRAs, die Hugging Face ebenfalls als Fine-Tunes führt, sind ausgeblendet. *Dateiformate* über den Karten erklärt, was bf16, fp8, GGUF, fp32, NF4 und Ähnliches auf einem Mac
bedeuten und wie der Import mit jedem umgeht.

Die Karten sind dieselben wie bei LoRAs: Vorschau, Ersteller, Basis, Downloads, Likes, Größe und Lizenz.
Die Prüfung des Imports läuft für jede Karte
und ergänzt den Arbeitsspeicher, den das Modell braucht; ein Modell, das für diesen Mac zu groß ist, ist mit
*SSD-Streaming* markiert (das orange **!** erklärt es): Es läuft gestreamt von der SSD, langsamer, in voller Qualität.
**Installieren** legt das Modell in die Downloads oben. Inhalte für Erwachsene werden wie
bei LoRAs behandelt.

### Empfohlen

![Empfohlene Modelle](images/screenshots/de/models_recommended.jpg)

**Empfohlen** listet getestete Modelle, mit dem kleinsten Mac, auf den sie passen (*Mac ab … GB RAM*; bei manchen Paketen der kleinste, auf dem sie getestet wurden),
verglichen mit dem Arbeitsspeicher dieses Macs, und ihrer Downloadgröße. Ein Modell, das mehr Arbeitsspeicher braucht, als der Mac hat, wird entsprechend markiert:

| Gruppe | Modelle |
| --- | --- |
| **Basismodelle** | Stable Diffusion 1.5 (+ Inpainting), SD 2.1, SDXL 1.0 (+ Inpainting), SDXL Turbo, SD 3.5 Medium / Large, FLUX.1 schnell (4/8 Bit), Chroma1-Flash (schnell), Z-Image-Turbo, ERNIE-Image-Turbo, MOSS-Image, Ming-Image 0.2 Design, Fibo 2.0 Edit Turbo, FLUX.2 [klein] 4B / 9B, FLUX.2 [klein] 4B (MLX, 4 bit), Z-Image Turbo (MLX, 4 bit), LTX-2.3 / LTX-2.5 (Video) |
| **Community-Modelle** | GonzaLomo Chroma, DreamShaper 8, Realistic Vision 5.1, Counterfeit, DreamShaper XL Turbo, Juggernaut XL v9, RealVisXL V5.0, Animagine XL 4.0, NoobAI-XL 1.1, JANKU Illustrious XL, Anima Turbo, NetaYume Lumina v4, MOSS-Image 8-step (DMD) … |
| **Explizite Modelle** | nur gelistet, wenn Nacktheit in den Einstellungen erlaubt ist |

Manche Modelle brauchen ein Zugriffstoken (Einstellungen → Zugriffstoken) oder eine auf ihrer Hugging-Face-Seite
akzeptierte Lizenz. Die Zeile sagt es dann und verlinkt auf die Seite. Die Lizenz zu akzeptieren liegt bei dir; die App
tut das nie für dich.

**MLX-Pakete in 4 Bit**: *FLUX.2 [klein] 4B (MLX, 4 bit)* und *Z-Image Turbo (MLX, 4 bit)* sind fertige 4-Bit-Pakete
von mflux-community (Apache 2.0) für die MLX-Runtime. Sie laden 4,6 bzw. 5,9 GB statt der vollen Modelle, auf deinem
Mac wird nichts umgewandelt, und sie passen auf einen Mac mit 16 GB. Sie machen nur Bilder aus Text, wie der Tag *Nur
Text-zu-Bild (MLX)* und sein **ⓘ** auf der Karte sagen: Bild zu Bild, Inpainting und die KI-Leinwand bieten sie nicht
an, und ein Auftrag mit Ausgangsbild, Maske, Referenzen oder Steuerbild bricht mit einem Hinweis ab. Dafür
installierst du das volle Modell neben dem Paket. Auf Intel-Macs erscheinen sie nicht. Auf einem Mac mini M4 mit 16 GB
(MEASUREMENTS 7dk) war klein 4B in etwa 50 s installiert und machte ein Bild mit 1024 px in 49 s (das erste mit dem
Laden in 62 s), mit höchstens 7,0 GB; Z-Image Turbo war in etwa 55 s installiert und brauchte 145 s pro Bild (das
erste 155 s), höchstens 8,3 GB. Pro Schritt sind sie so schnell wie die vollen Modelle mit MLX; sie sparen den ersten
Start: Das erste Bild von Z-Image Turbo kam 70 s früher als aus dem vollen 16-Bit-Repository.

### Hinzufügen

![Ein Modell hinzufügen](images/screenshots/de/models_add.jpg)

**Hinzufügen** importiert ein Modell oder eine LoRA, die nicht in der Liste steht:

| Quelle | Eingabe |
| --- | --- |
| **Hugging Face** | Repository, z. B. `stabilityai/sdxl-turbo`, optional eine Datei darin (`.safetensors`, `.gguf`) |
| **Civitai** | die URL der Modellseite (mit `modelVersionId` für eine bestimmte Version); `.safetensors`- und `.gguf`-Dateien |
| **Datei** | eine `.safetensors`-, `.gguf`- oder `.ckpt`-Datei auf dem Mac |
| **Ordner** | ein Modellordner im Diffusers-Layout oder ein Modellordner dieser App. Er wird an Ort und Stelle genutzt und nicht kopiert. |

**Prüfen** zeigt, bevor irgendetwas heruntergeladen wird, was das Modell ist (Modell oder LoRA, Architektur), die
Downloadgröße, wie viel Arbeitsspeicher es braucht, ob es komprimiert wird, ob zuerst seine Lizenz akzeptiert werden muss,
und die Trigger-Wörter einer LoRA. Ein Hugging-Face-Repository ohne vollständiges Modell (kein Diffusers-Layout, nur
Einzeldateien wie GGUF-Quantisierungen) antwortet mit der Liste seiner Modelldateien und ihrer Größen; ein Klick auf eine
Datei prüft diese. **Herunterladen** (Hugging Face, Civitai) oder **Importieren** (Datei, Ordner) startet es dann; das
Namensfeld und das Komprimierungsmenü daneben sind optional.

Qwen-Image 2.1 ist beim Prüfen und auf seiner Karte mit *Nur Forschung* markiert; das **!** daneben sagt, dass seine
Lizenz (Qwen Research License) nur Forschung und Erprobung erlaubt: Weder das Modell noch seine Bilder dürfen
kommerziell genutzt werden. Downloads von Hugging Face laufen ohne Xet, die neuere Übertragung von Hugging Face: Damit
stand ein Download auf dem Mac mini 26 Minuten still, ohne sie kamen die beiden MLX-Pakete (9,8 GB) in 2:14 min
(MEASUREMENTS 7dk).

Bei einem Civitai-Link nennt die Prüfung auch die Versionen des Modells: Das Menü prüft eine andere, Versionen, die dieser Mac nicht ausführen kann, sind ausgegraut und nennen den Grund.

**Von einer Hugging-Face-Seite**: Ein Link `vulkara://import/hf?repo=besitzer/name` (ab 0.11.0, z. B. „Use this
model“ auf Hugging Face, sobald VulKara dort gelistet ist) öffnet Hinzufügen mit eingetragenem Repository; geprüft
wird erst, wenn du auf Prüfen klickst, heruntergeladen erst, wenn du auf Herunterladen klickst. Steht schon etwas
anderes im Formular, fragt VulKara vor dem Ersetzen; während ein Import läuft, wird der Link nicht übernommen (ein
Hinweis sagt es). Andere Links werden nicht beachtet.

Was beim Import passiert:

- **Namen**: Ohne eigenen Namen wird ein Dateiimport nach der Datei benannt, die oft die Variante verrät
  (`flux1-schnell-Q4_K_S`). Eine Datei mit einem allgemeinen Namen (`model.safetensors`, `pytorch_lora_weights.safetensors`,
  `adapter_model.safetensors` …) wird stattdessen nach ihrem Hugging-Face-Repository benannt.
- **Schon vorhandene Dateien**: Text-Encoder, VAEs und andere Teile, die ein anderes installiertes Modell schon hat
  (dieselbe Datei, dieselbe Größe), werden von dort verknüpft oder kopiert, statt erneut heruntergeladen zu werden. Ein
  Chroma-Checkpoint als Einzeldatei nimmt zum Beispiel den T5-Text-Encoder und das VAE von FLUX.1.
- **Speicherplanung**: Der Importer ermittelt, wie viel Arbeitsspeicher das Modell höchstens braucht (*braucht etwa … GB RAM* auf seiner
  Karte), und vergleicht das mit dem Arbeitsspeicher dieses Macs abzüglich der Reserve (Einstellungen → *Für andere Apps
  freigehaltener Arbeitsspeicher*). Passt es nicht, speichert die **Komprimierung** große Teile in 8 oder 4 Bit; reicht
  auch das nicht und erlaubt das Modell es, wird es für SSD-Streaming markiert (siehe unten). Ein Modell, das immer noch
  nicht passt, wird mit *Braucht mehr Arbeitsspeicher, als dieser Mac hat* markiert, und **Trotzdem importieren**
  importiert es dennoch.
- **In Stufen**: Vor dem Streaming läuft ein Modell, das nicht neben seinen Text-Encoder passt, in Stufen: Ein neuer
  Prompt wird mit dem Text-Encoder allein kodiert (das Modell ist so lange nicht im Speicher), danach wird das Modell
  in 8 Bit geladen und macht das Bild. Ein Prompt aus dem Prompt-Cache braucht keinen der beiden Schritte. So läuft
  Qwen-Image 2.1 auf einem Mac mit 16 GB: etwa so schnell wie gestreamt in 16 Bit (1 830 s statt 1 700–1 860 s bei
  1024 px und 40 Schritten), mit weniger Speicher und ohne pro Bild rund 380 GB von der SSD zu lesen. *Immer* unter
  Einstellungen → Engine → *Große Modelle Stück für Stück von der SSD laden* streamt stattdessen in 16 Bit.
- **In 4 Bit**: Vor dem Streaming behält ein Modell, das weder in 16 noch in 8 Bit passt, seinen Denoiser in 4 Bit im
  Arbeitsspeicher (einmal in einem eigenen Prozess komprimiert und gespeichert; das erste Bild dauert ein paar Minuten
  länger). Auf dem Mac mini mit 16 GB lief FLUX.1 dev bei 768 px mit 18,9 s je Schritt statt 34,4 s gestreamt,
  FLUX.2 [klein] 9B mit 17,0 statt 22,3 s, ohne von der SSD zu lesen; bei 1024 px beide so schnell wie gestreamt.
  *Immer* streamt stattdessen in 16 Bit.
- **SSD-Streaming**: Ein 16-Bit-Modell, das nicht in den Arbeitsspeicher passt, kann trotzdem laufen: Sein Denoiser wird
  einmal, Block für Block, in den *Cache für SSD-Streaming* geschrieben (etwa doppelt so groß wie das Modell, im Ordner
  des Modells oder in dem in den Einstellungen festgelegten Ordner), und während ein Bild entsteht, wird jeder Block
  direkt vor seiner Ausführung geladen. Das ist langsam, da jeder Schritt den ganzen Denoiser von der SSD liest, aber es
  läuft, wo sonst nichts passt. Eine schnelle interne SSD ist viel schneller als eine externe Festplatte. Wenn schon der
  Text-Encoder allein keinen Platz lässt (Qwen-Image 2.1 auf einem Mac mit 16 GB), wird er einmal komprimiert (auf 8 Bit; nur wo auch das nicht passt, auf 4 Bit)
  und zwischengespeichert; das erste Bild dauert dafür einige Minuten länger. Auf einem Mac mit 16 GB kommt die Speicherspitze von Qwen-Image 2.1 (gemessen: etwa 12,3 GB bei 768²) beim Kodieren eines neuen Prompts, wenn der 8-Bit-Text-Encoder geladen wird, nicht beim Erzeugen des Bildes (etwa 10,7 GB); die einmalige Komprimierung lädt die 16-Bit-Gewichte in einem eigenen Prozess und kann den Swap eine Weile nutzen. Was der Text-Encoder aus einem Prompt macht, bleibt auf der Platte (`prompt_cache` im Datenordner von VulKara, bis 2 GB, die am wenigsten genutzten fallen zuerst weg): Derselbe Prompt braucht danach, auch nach einem Neustart, keinen Text-Encoder. GGUF-Dateien (und FP8-Dateien, die beim
  Import zu GGUF werden) streamen ebenfalls: Beim ersten Mal wird die Datei in den Streaming-Cache entpackt, was ein
  paar Minuten dauert und so viel Festplattenplatz braucht wie das 16-Bit-Modell.
- **MLX übergibt an Diffusers**: Die MLX-Runtime kann nicht streamen. Hat sie zu wenig Arbeitsspeicher für ein FLUX.1-,
  FLUX.2-[klein]- oder Z-Image-Modell (z. B. FLUX.1 [dev] auf einem Mac mit 16 GB), läuft der Auftrag mit Diffusers
  weiter, das es von der SSD streamt; spätere Aufträge mit diesem Modell gehen direkt dorthin. Die Auftragskachel sagt es,
  solange er läuft, seine Bilder tragen ein **ⓘ**, das es zeigt, wenn der Zeiger darauf steht, und die große Ansicht und
  der Verlauf zeigen es als *Hinweis*. Krea 2, das nur MLX ausführt, gibt auf einem kleinen Mac seinen Text-Encoder
  nach dem Lesen des Prompts frei: So passt es in 16 GB, und ein neuer Prompt lädt das Modell erneut. Das dauert etwa
  12 Sekunden, da das 4-Bit-Modell beim ersten Start einmal daneben gespeichert wird (`mlx_q4` im Ordner des Modells,
  etwa 9 GB), wenn die Festplatte Platz hat. Z-Image, ERNIE-Image und FLUX.2 [klein] mit MLX werden beim ersten Start
  genauso gespeichert (`mlx_q8` oder `mlx_q4`; Z-Image Turbo 8 Bit etwa 10 GB, klein 4B 4,3 GB); spätere Starts lesen
  nur noch das (Z-Image Turbo auf einem Mac mini M4: 10 statt 30 GB, das erste Bild 188 statt 214 Sekunden).
  Ein selbst importiertes Qwen-Image 2.1 läuft nur dort über MLX, wo es passt: ab 36 GB, in 4 Bit, mit freigegebenem
  Text-Encoder nach dem Prompt (höchstens etwa 26,5 GB mit den 3 GB, die es messbar über dem Plan braucht; gerechnet,
  nicht gemessen). Auf 16, 24 und 32 GB bleibt es wie
  bisher bei Diffusers, und der Auftrag sagt *Zu groß für MLX auf diesem Mac: weiter mit Diffusers*; auf einem Mac
  mini M4 mit 16 GB brauchte dort ein Bild mit 768 px und 8 Schritten 6:41 min (MEASUREMENTS 7dk). Über MLX macht es
  Bilder aus Text; Bearbeiten mit einem Bild bleibt bei Diffusers. Eine LoRA, die MLX nicht anwenden kann, schickt den
  Auftrag ebenfalls zu Diffusers (*MLX kann diese LoRA nicht anwenden: weiter mit Diffusers*).

  ![Hinweis im Verlauf: mit Diffusers statt MLX erstellt](images/screenshots/de/history_note.jpg)

### Radar

![Modell-Radar](images/screenshots/de/models_radar.jpg)

**Radar** zeigt neu veröffentlichte Bildmodelle und sagt zu jedem, was VulKara damit tun würde. Es ist aus, bis du es
einschaltest (**Einschalten** im Tab oder Einstellungen → Datenschutz). Dann sucht es einmal pro Woche, ein paar
Sekunden nach dem Start und nie, während Bilder entstehen; **Jetzt suchen** fragt sofort. Es liest nur öffentliche
Listen:

- **Hugging Face**: die neuesten und die gerade beliebten Text-zu-Bild-Modelle im diffusers-, Einzeldatei-, GGUF- oder
  MLX-Format. LoRAs und Adapter bleiben draußen; Feinabstimmungen und Quantisierungen eines Modells werden bei ihm
  gezählt (*3 Ableitungen*) statt einzeln aufgeführt.
- **Comfy-Org** auf Hugging Face: deren Repositorys mit einem Diffusionsmodell.
- **mflux**: die neuen Modelle aus seinen Release-Notizen auf GitHub.
- **Civitai**: Checkpoints auf einem Grundmodell, das VulKara noch nicht kennt (eine Karte je Grundmodell, keine
  Mischungen bekannter Familien; ohne Inhalte für Erwachsene, wenn Nacktheit in den Einstellungen nicht erlaubt ist).

Der Tab beginnt mit einer Erklärkarte: was das Radar ist, die drei Schritte (*Ansehen*, *Prüfen*, *Importieren*), wann
es zuletzt gesucht hat, **Jetzt suchen** und eine Legende aller Stufen. Darunter hat jedes Modell **einen Eintrag**,
auch wenn es an mehreren Stellen liegt (beim Hersteller, bei Comfy-Org, in mflux oder auf Civitai; Kopien anderer
Konten werden nur gezählt, nicht aufgeführt). Ein Eintrag zeigt Name, Stufe, *Installiert*, wenn du das Modell hast,
einen Satz dazu, was die Stufe für dich heißt, eine Zeile mit Eckdaten (Familie, Lizenz, Zahl der Quellen oder Kopien)
und die Knöpfe **Infos**, **Prüfen** (wo es passt) und **Importieren…**. Auch ein Klick auf den Namen öffnet die Infos. **Prüfen** gibt es nur bei Modellen, die noch nicht empfohlen sind und deren Original-Repository das Diffusers-Layout hat, nie bei Kopien; bei einem empfohlenen Modell füllt **Importieren…** das empfohlene Repository ein. Die Stufen:

| Stufe | Bedeutung |
| --- | --- |
| **Empfohlen, auf 16 GB gemessen** | in Empfohlen und auf einem Mac mit 16 GB gemessen |
| **Empfohlen, auf 24 GB getestet** | in Empfohlen, auf einem Mac mit 24 GB getestet |
| **Familie läuft, dieses Modell ungetestet** | nach **Prüfen**: Der Import würde es nehmen; das Ergebnis enthält seinen Speicherplan |
| **Die Runtime kann es, VulKara noch nicht** | eine Familie, die VulKara noch nicht ausführt, oder eine Neuheit von Comfy-Org oder mflux ohne VulKara-Familie |
| **Nicht unterstützt** | nach **Prüfen**: der Grund, den der Import nennt |
| **Ungeprüft** · Familie | Tags oder Grundmodell nennen eine Familie, geprüft wurde noch nichts |
| **Unbekannt** | keine Familie erkennbar |

Ein Name oder ein Tag allein macht ein Modell nie zu „läuft“: höchstens *Ungeprüft*. **Prüfen** (Modelle von Hugging
Face im Diffusers-Aufbau, noch nicht empfohlen) führt die Prüfung des Imports aus, ohne etwas herunterzuladen: Sie
liest die Dateiliste und die Kopfzeilen der Modelldateien (wenige kleine Abrufe) und setzt *Familie läuft* oder *Nicht
unterstützt*; das Ergebnis bleibt gespeichert. Scheitert die Prüfung selbst (keine Verbindung, Lizenz nicht
akzeptiert), zeigt der Eintrag den Fehler und behält seine Stufe. Einträge von Civitai haben kein Prüfen (dafür wäre
ein Download nötig).

**Infos** öffnet ein eigenes Fenster, wie die große Ansicht eines Bildes in der Historie, keine Webseite: Name und
Stufe, *Was heißt das für dich?*, *Worum es geht* (ein kurzer Text aus der Modellkarte, gelesen beim Öffnen des
Fensters und dann gemerkt; fehlt der Abschnitt, ließ er sich nicht lesen), eine Tabelle mit Eckdaten, *Wo es liegt*
(jede Quelle mit Art und Name, dazu die Zahl der Kopien anderer Konten), *Ergebnis der Prüfung mit VulKara*, sobald es
eines gibt, und die Knöpfe **Prüfen**, **Importieren…** und **Schließen**. **Importieren…** bringt das Hauptfenster zu
Modelle → Hinzufügen, mit dem Namen des Modells eingetragen; heruntergeladen wird erst, wenn du dort den Import
startest. **Prüfen** im Fenster prüft den Eintrag in der Liste. Ein installiertes Modell ist mit *Installiert*
markiert. Einträge bleiben 60 Tage. Der Tab zeigt, wann zuletzt gesucht wurde. Ohne Verbindung bleibt die letzte
Liste, und der Tab sagt, dass der letzte Lauf keine Verbindung fand. Auf einem Mac mini M4 dauerte der erste Lauf
etwa 4 Sekunden und fand 59 Modelle.

Wie weit das Radar zurückschaut: Die Hugging-Face-Liste neuer Modelle enthält jeden Text-zu-Bild-Upload, auch LoRAs (im Dezember 2026 etwa 60 am Tag); das Radar liest davon etwa die letzten 8 Tage, neue GGUF-Dateien (kaum LoRAs) über mehrere Wochen. *Empfohlen, auf 24 GB getestet* ist grün wie *auf 16 GB gemessen*, aber umrandet. Prüfst du ein Modell in der Liste, zeigt ein offenes Infofenster dazu das Ergebnis sofort.

### Updates

![Modell-Updates](images/screenshots/de/models_updates.jpg)

**Updates** listet installierte Modelle (unter dem Namen, den die App zeigt), die dort, woher sie kamen, eine neuere Fassung haben; der Tab zeigt ihre
Anzahl. Es ist standardmäßig an (Einstellungen → Datenschutz) und prüft einmal täglich ein paar Sekunden nach dem
Start und nach jedem Import (dann nur das neue Modell), nie, während Bilder entstehen oder etwas installiert wird; **Jetzt prüfen** fragt sofort.
Beim ersten Öffnen des Tabs sagt ein Hinweis, was abgefragt wird, und verlinkt die Einstellung.

- **Hugging Face**: Ein Modell gilt nur als aktualisiert, wenn sich eine seiner Modelldateien im Repository geändert
  hat: Der Import (ab 0.11.6) speichert den Stand des Repositorys und die Prüfsummen der Modelldateien, und die Prüfung
  vergleicht sie. Eine geänderte Beschreibung ist kein Update. Ältere Einzeldatei-Importe vergleichen ihre gespeicherte
  Prüfsumme, außer die Datei wurde beim Import umgewandelt (eine FP8-Datei, als GGUF gespeichert): Ihre Prüfsumme ist
  die der umgewandelten Datei. Solche Importe und ältere Ordner-Importe haben nichts zum Vergleichen und stehen unter
  *Nicht prüfbar*, ebenso Modelle in einem zugangsbeschränkten Repository, das ohne Token nicht antwortet, und
  entfernte Seiten.
- **Civitai**: eine neuere Version desselben Modells (SafeTensor oder GGUF), auch für eine von der Festplatte
  importierte Datei, die die Prüfsummen-Suche auf Civitai zugeordnet hat.

**Aktualisieren** importiert die neuere Fassung wie jeden Import (Speicherplan, Kompression, 50-GB-Regel) unter dem
Namen *Name (Datum)*; das alte Modell bleibt. Ist dieser Import fertig, wird dem alten Modell diese Fassung nicht mehr angeboten, und VulKara fragt, ob das alte Modell entfernt
werden soll: OK legt es in den Papierkorb, Abbrechen behält beide. **Ausblenden** blendet diese Fassung aus; eine
spätere erscheint wieder. LoRAs haben ihre eigene Prüfung auf der Seite LoRA.
