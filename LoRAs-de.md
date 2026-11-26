# LoRAs

![LoRAs](images/screenshots/de/lora.jpg)

Eine LoRA ist eine kleine Erweiterung (meist 20–400 MB), die einem Modell einen Stil, eine Figur oder ein Objekt
beibringt. Die Seite LoRA zeigt alle installierten LoRAs, sortiert nach Familie (SD 1.x, SDXL, SD 3.5, FLUX.1, Chroma,
FLUX.2, FLUX 3, Krea 2 …). Du kannst sie nach Familie filtern und ihre Namen, Trigger-Wörter und Kategorien durchsuchen.

**Das Feld einer LoRA:**

- **Name**: Der Stift gibt der LoRA einen eigenen Namen in der App, siehe [Namen in der App](Modelle-de#namen-in-der-app).
- **Trigger-Wörter**: Wörter, die die LoRA im Prompt einschalten. Das Feld zeigt, woher sie stammen (*von Civitai*,
  *aus den Trainingsdaten*, *von dir bearbeitet*). Ein Klick auf ein Wort kopiert es, **×** entfernt es und
  **+ hinzufügen** fügt eines hinzu.
- **Kategorie**: deine eigene Gruppierung, die die Suche nutzt.
- **Von der Seite**: was die Ersteller der LoRA auf Civitai oder Hugging Face geschrieben haben: Beschreibung, Tags,
  Versionshinweise, Lizenz und kommerzielle Nutzung. Es wird einmal gelesen, zwischengespeichert und lässt sich mit der
  Pfeiltaste aktualisieren.
- **Eine neuere Version**: Bei einer LoRA von Civitai sagt die Seite, wenn es neuere Versionen für dieselbe Basis gibt (sie fragt Civitai einmal pro Sitzung); **Installieren** legt eine davon neben die LoRA, mit der Version im Namen.
- **Empfohlene Einstellungen**: Stärke, Schritte, Guidance, Sampler und Clip Skip, wie von den Erstellern angegeben oder
  aus ihren Beispielbildern ermittelt.
- **Prompts der Ersteller**: Beispiel-Prompts. **Ausprobieren** öffnet sie im Stärkenvergleich.
- **So wird sie verwendet**: eine kurze Anleitung für gute Ergebnisse mit dieser LoRA.
- **Trainingsdaten**: womit die LoRA trainiert wurde (Auflösung, Bilder, Epochen, Schritte, Lernrate) und die am
  häufigsten verwendeten Tags. Ein Klick auf einen Tag fügt ihn als Trigger-Wort hinzu.

### Stärken vergleichen

![Stärken vergleichen](images/screenshots/de/lora_compare.jpg)

**Stärken vergleichen** (der Tab oben oder die Taste im Feld einer LoRA) erstellt dasselbe Bild mit demselben Seed bei
mehreren LoRA-Stärken, zum Beispiel `0, 0.5, 1` (0 = ohne die LoRA, bis zu 8 Werte zwischen −2 und 3). Eine
**Zweite LoRA** derselben Familie lässt sich gleichzeitig vergleichen. **Modell** bietet die installierten Modelle an,
zu denen die LoRA passt; Schritte, Guidance und Größe sind die des Modells. **In den Prompt einfügen** fügt die
Trigger-Wörter hinzu, und ein leerer Seed bedeutet einen zufälligen Seed für den ganzen Vergleich. So siehst du schnell,
wie stark eine LoRA sein sollte.

Um eine LoRA zu verwenden, füge sie im Bereich **LoRAs** einer Erstellungsseite hinzu und schreib ihr Trigger-Wort in
den Prompt.

### Zu welchem Modell eine LoRA gehört

Eine LoRA funktioniert nur mit der Art Modell, für die sie trainiert wurde. VulKara ermittelt das beim Import einer LoRA:

1. aus ihrer **Struktur**, den Namen und Größen ihrer Schichten;
2. wo die Schichten mehrere Möglichkeiten lassen oder nichts verraten, aus ihren **Metadaten** (was das
   Trainingswerkzeug in die Datei geschrieben hat);
3. dann aus ihrer **Quelle**: dem Basismodell, das Civitai nennt, oder dem `base_model` eines Hugging-Face-Repositorys.

Eine LoRA, bei der nichts davon Auskunft gibt, wird mit einer Meldung abgelehnt; sie wird nie vorsichtshalber als SDXL
abgelegt. Wo eine Familie Modelle verschiedener Größen hat, wird auch die Unterbasis festgehalten: LoRAs für
FLUX.2 [klein] 4B, [klein] 9B und FLUX.2 [dev] werden auseinandergehalten (ihre Schichten haben andere Größen), ebenso
Wan 5B und 14B. Die Erstellungsseiten bieten nur LoRAs an, die zum gewählten Modell passen.

Wenn eine LoRA geladen wird, zählt die Engine außerdem, wie viele ihrer Schichten ihren Platz im Modell gefunden haben.
Unter 90 % stoppt der Auftrag mit einer klaren Meldung (*The LoRA … does not fit this … model: only 62 % of its layers
(…) found their place*), statt ein Bild mit einer halb angewendeten LoRA zu erstellen.

**Welche LoRA-Dateien geladen werden**: LoRA-, LoCon- und DoRA-Dateien in den Formaten der gängigen Trainer: kohya /
OneTrainer, ai-toolkit, diffusers / SimpleTuner und von ComfyUI gespeicherte Dateien. Dateien mit Namen, die die
Runtime nicht selbst liest, werden beim Laden umgewandelt: FLUX.1- und Chroma-LoRAs mit den originalen Blocknamen von
ComfyUI, peft-Dumps, SDXL-LoRAs von ai-toolkit (`lora_transformer_`), Dateien mit gemischten Namensstilen,
Qwen-Image-2.1-LoRAs von ai-toolkit (ihre zusammengefasste MLP-Schicht wird in zwei geteilt) und Z-Image-LoRAs mit den
Namen von ComfyUI oder kohya (ihre zusammengefasste Attention-Schicht wird in drei geteilt; auch mit der MLX-Runtime,
die eine Z-Image-LoRA unter 90 % ebenfalls ablehnt). LyCORIS-Dateien vom Typ **LoKr** und **LoHa** werden mit der
Diffusers-Runtime noch nicht unterstützt: Eine solche LoRA stoppt den Auftrag mit *LoKr/LoHa LoRAs are not supported
yet*.

LoRAs von Familien, die die App noch nicht ausführen kann (zum Beispiel HiDream, Lumina 2, HunyuanVideo), werden auf
dieser Seite und auf der Seite Modelle unter ihrer Familie gezeigt, aber keine Erstellungsseite bietet sie an.

Einmal, beim ersten Start einer Version mit besserer Erkennung, prüft VulKara alle installierten LoRAs und Modelle
erneut (dafür wird die Diffusers-Runtime gebraucht; sonst wird auf sie gewartet). Eine LoRA, die unter der falschen
Familie oder ohne ihre Unterbasis abgelegt ist, ein Chroma-Checkpoint, der als FLUX.1 abgelegt wurde, oder eine
Z-Image-LoRA, deren Kennzeichnung noch sagt, dass kein Modell sie nutzen kann, wird korrigiert; jedes geänderte
Manifest wird daneben als `lora.json.bak` oder `model.json.bak` aufbewahrt. Die Änderungen stehen im Protokoll.

### LoRAs in ein neues Modell einbacken

**In ein neues Modell einbacken …** (auf der Seite LoRA, in der Übersicht einer LoRA und neben *Stärken vergleichen*,
sowie auf der Seite Training, wenn eine LoRA fertig ist) macht aus einem Basismodell und einer oder mehreren LoRAs mit
ihrer Stärke ein eigenständiges Modell. Das neue Modell braucht keine LoRA mehr, funktioniert wie jedes andere Modell
und erscheint unter Modelle mit den Trigger-Wörtern der LoRAs; wenn es verwendet wird, kommen diese Wörter in den
Prompt, so wie es die LoRAs getan hätten. Seine Karte nennt die Basis und die LoRAs, aus denen es gemacht wurde. Die
Basis bleibt, wie sie ist.

- Das neue Modell ist so groß wie seine Basis (SD 1.5 etwa 2 GB, SDXL etwa 7 GB). Unveränderte Teile einer
  Diffusers-Basis (die Text-Encoder, wenn keine LoRA sie ändert) werden verknüpft statt kopiert, wo die Festplatte es
  erlaubt.
- Das Einbacken braucht etwa die Größe der Basis an freiem Arbeitsspeicher; das geladene Modell wird dafür entladen,
  und die Warteschlange muss leer sein. Auf einem Mac mit 16 GB passen SD 1.5 und SDXL; FLUX.2 [klein] 4B (etwa
  10 GB) nur, wenn sonst wenig geöffnet ist. Ein Modell, das nicht passt, wird abgelehnt, bevor irgendetwas geladen
  wird, mit dem Speicher, den es braucht.
- In komprimierte Modelle (GGUF-, FP8-, NF4-, Q4/Q8-Dateien) lässt sich keine LoRA einbacken, ebenso wenig in
  ComfyUI-Modelle: Die Liste zeigt sie ausgegraut mit Begründung. Importiere die Basis zuerst unquantisiert.
- Auf einem M2 dauerte das Einbacken einer LoRA in SD 1.5 12 s; das gebackene Modell liefert dieselben Bilder wie die
  Basis mit der LoRA (mittlere Abweichung 3,5 von 255, Rundung bei 16 Bit).

**Als eine Datei exportieren**: Das Dateisymbol auf der Karte eines gebackenen Modells (und jedes SD-1.x- oder
SDXL-Modells im Ordnerformat) schreibt es als einen `.safetensors`-Checkpoint im Originalformat, wohin du willst.
Andere Apps (ComfyUI, Automatic1111, Forge) laden ihn wie jeden heruntergeladenen Checkpoint. Die Warteschlange muss
leer sein; ein SDXL-Modell braucht dafür etwa 7 GB Arbeitsspeicher und Festplattenplatz.
