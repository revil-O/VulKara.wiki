# Erste Schritte

### Installieren

VulKara wird als DMG geliefert. Öffne es und zieh VulKara in den Ordner *Programme*. App und DMG sind mit einer
Developer ID signiert und von Apple notariell beglaubigt, daher fragt macOS nur einmal, ob eine aus dem Internet
geladene App geöffnet werden soll. Eine Version, die signiert, aber nicht beglaubigt ist, wird beim ersten Start auf
einem anderen Mac von Gatekeeper blockiert: Öffne **Systemeinstellungen → Datenschutz & Sicherheit**, scrolle zur
Meldung über VulKara und klicke auf **Dennoch öffnen** (oder klicke im Finder bei gedrückter Control-Taste auf die App
und wähle **Öffnen**). Das ist nur einmal nötig.

Mit [Homebrew](https://brew.sh) lässt sich VulKara auch im Terminal installieren: `brew install --cask revil-O/tap/vulkara`. Neue Versionen holst du dann
mit `brew upgrade --cask vulkara`.

### Der Startbildschirm

Beim Start erscheint ein Fenster mit dem Schmiedebild: Der Runenhammer schlägt auf den Amboss, die Funken werden zu
leuchtenden Pixeln, und aus ihnen wird die Walküre geschmiedet. Der Name verbindet beide: Vulcanus, der römische Gott
der Schmiede, und Kára, eine Walküre der nordischen Sage. Unter dem Namen stehen der Slogan, die Version und das
Copyright; das Bild trägt unten rechts das EU-Symbol *AI GENERATED*. Hinter dem Bild lädt währenddessen die App
(*Wird vorbereitet …*); sobald sie bereit ist und der Startbildschirm fünf Sekunden lang zu sehen war, schließt er sich
von selbst und die App öffnet sich. Ein Klick (oder ↩ oder die Leertaste) schließt ihn früher, sobald die App bereit
ist. Der Startbildschirm ist ein eigenes kleines Fenster: Auch mit *Tabs bevorzugen: Immer* in den macOS-Einstellungen
öffnet er sich nicht als Tab des Hauptfensters.

### Die Seite „Start“

![Seite „Start“](images/screenshots/de/start.jpg)

Die Seite „Start“ zeigt drei Schritte. Jeder Schritt bekommt ein Häkchen, sobald er erledigt ist:

1. **Runtime installieren** (Einstellungen → Runtimes). Eine Runtime ist die Software, die die Modelle ausführt.
   Beginne mit **Diffusers (Apple GPU)**: Sie führt die meisten Modelle aus und außerdem den Import, die
   Pose-Erkennung und den Inhaltsfilter. **MLX** ist schneller für FLUX- und Z-Image-Modelle und die einzige Runtime
   für Krea 2, Ideogram 4 und FLUX 3 Image Klein. **ComfyUI** ist optional und wird für Video, Vergrößern sowie Anima-, Lumina-2-, Pony-V7-, MOSS-Image-, Ming-Image- und Fibo-2.0-Modelle gebraucht.
2. **Modell besorgen** (Modelle → Empfohlen). Für einen ersten Versuch nimm *SDXL 1.0* oder *DreamShaper XL v2 Turbo*
   auf einem Mac mit 16 GB Arbeitsspeicher, oder *Stable Diffusion 1.5* auf einem mit 8 GB.
3. **Dein erstes Bild erstellen** (Text). Beschreibe das Bild und drücke **Erstellen** oder ⌘↩. Der Schritt wird
   abgehakt, wenn das erste Bild fertig ist (oder wenn der Verlauf schon eines enthält), und bleibt abgehakt, auch
   wenn der Verlauf geleert wird.

Unter den Schritten zählt die Seite die installierten Runtimes, Modelle und LoRAs.

Das Menü oben rechts stellt die Sprache der App ein (*System*, English, Deutsch, Español, Português (Brasil),
Português (Portugal)), dieselbe
Wahl wie **Einstellungen → Darstellung → Sprache**.

**Systemvoraussetzungen:** macOS 14 (Sonoma) oder neuer auf Apple-Chip (M1 oder neuer), mindestens 8 GB Arbeitsspeicher (16 GB oder mehr für
SDXL, 32 GB oder mehr für die großen FLUX-Modelle) und freier Platz auf der SSD für die Runtimes (je etwa 1–1,5 GB)
und für die Modelle (je 2–35 GB).

**Intel-Macs** bekommen eine eigene Fassung (`VulKara-<Version>-x64.dmg`, ebenfalls ab macOS 14). Sie rechnet SD 1.x,
SD 2.x und SDXL auf dem Prozessor, ohne Grafikchip (SD 1.5 bei 512 px: etwa 15–17 s pro Schritt auf einem MacBook Pro
von 2017 mit 8 GB); MLX, ComfyUI, Training und neuere Modelle wie FLUX, Chroma oder Z-Image gibt es dort nicht. Ihr
PyTorch 2.2.2 ist das letzte für Intel-Macs und hat bekannte Sicherheitslücken, die sich nicht mehr beheben lassen:
Die Intel-Fassung liest deshalb keine PyTorch-Pickle-Dateien (`.ckpt`, `.pt`, `.pth`, `.bin`), nur `.safetensors` und
`.gguf`, führt keinen Code aus, der mit einem Modell kommt, und lehnt einen Modellordner mit Python-Dateien ab. Nimm
Modelle aus Quellen, denen du vertraust.
