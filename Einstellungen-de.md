# Einstellungen

![Einstellungen](images/screenshots/de/settings.jpg)

### Runtimes

| Runtime | Größe | Führt aus |
| --- | --- | --- |
| **Diffusers (Apple GPU)** | ~0,9 GB | SD 1.x/2.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2, Qwen-Image und Qwen-Image 2.1, Z-Image, GGUF- und FP8-Dateien, LoRAs, ControlNet; außerdem den Importer, die Posenerkennung, die Fotorestaurierung und den Inhaltsfilter. Qwen-Image 2.1 braucht diffusers 0.41: Eine vorher installierte Runtime sagt das und bekommt es mit **Aktualisieren** |
| **MLX** | ~1 GB | FLUX-Modelle und Z-Image (als Repository, Text zu Bild), meist schneller und sparsamer; Krea 2, Ideogram 4, FLUX 3 Image Klein und Fibo 2.0 für Macs mit 16 GB; fertige 4-Bit-Pakete von FLUX.2 [klein] 4B und Z-Image Turbo (nur Text zu Bild); ein selbst importiertes Qwen-Image 2.1 ab 36 GB (gerechnet, nicht gemessen) |
| **ComfyUI** | ~1,5 GB | optional: Anima, Lumina 2, Pony V7, MOSS-Image, Ming-Image, Fibo 2.0, Wan-Video, Vergrößern |

Jede Runtime ist eine eigene Python-Umgebung im Runtimes-Ordner. **Aktualisieren** installiert sie neu mit den
Paketen, mit denen diese VulKara-Version getestet wurde – jedes Paket in einer festen Version, sodass ein neues
Release eines davon sie nicht kaputtmachen kann; das repariert auch eine Runtime, die ein defektes Paket bekommen
hat. Nach einem App-Update macht VulKara das beim ersten Start von selbst, wenn die neue Version einen anderen Satz
mitbringt. **Entfernen** löscht die Runtime; die Modelle bleiben, wo sie sind.

#### Update-Prüfung

Einmal am Tag (Einstellungen → Datenschutz, standardmäßig an), ein paar Sekunden nach dem Start und nie, während etwas erstellt oder installiert wird, fragt VulKara
bei pypi.org und GitHub nach neueren Versionen des Kernbestandteils jeder installierten Runtime: diffusers für
Diffusers, mflux für MLX, ComfyUI selbst für ComfyUI. **Jetzt prüfen** fragt sofort; das letzte Ergebnis wird behalten
und beim Öffnen der Seite gezeigt.

- *Update verfügbar: diffusers 0.41.0 → 0.42.1*: **Aktualisieren** installiert diese Version. Ein kleiner Punkt am
  Symbol der Einstellungen zeigt an, dass es eines gibt.
- *Aktuell (…)*: nichts zu tun.
- Ein Update geht nur bis zu den Versionen, mit denen diese VulKara-Version getestet wurde. Ein neueres Release wird
  erwähnt (*… ist erschienen; diese VulKara-Version nutzt …*) und kommt mit einem App-Update, sobald es getestet ist.
- *konnte nicht geprüft werden*: keine Verbindung, oder der Server hat nicht geantwortet; mit der Runtime ist alles in
  Ordnung.

Es wird kein Token gesendet und nichts über deine Dateien; gelesen werden nur die öffentlichen Versionslisten.

#### App-Updates

Alle 15 Minuten, mit derselben Einstellung und nie, während Bilder entstehen (und **Auf Update prüfen** auf der Seite Änderungen, oder **Auf Update prüfen …** im App-Menü und im Menü der Menüleiste: öffnet diese Seite und prüft sofort) fragt VulKara GitHub nach seinem
neuesten Release. Gibt es ein neueres, sagt es eine Karte in der Ecke: **Aktualisieren und neu starten** lädt es,
prüft es (die SHA-256-Prüfsumme, die GitHub für die Datei angibt, die Version darin, die Developer-ID-Signatur der
VulKara-Releases und Gatekeeper) und setzt es an die Stelle der App, sobald VulKara beendet ist; dann startet die neue
Version. **Was ist neu** öffnet die Release-Notizen, **Später** blendet die Karte bis zur nächsten Version aus.
Die Titelzeile jeder Seite zeigt die Version (*v0.7.9*, ein Klick öffnet die Änderungen) oder bei einer neueren
*Update auf Version … vorhanden!*: ein Klick holt die Karte zurück.
Läuft noch etwas (Bilder, Downloads, ein Training, eine
Laufzeit-Installation, eine Bildbeschreibung oder ein Modell-Export), nennt die Karte es und bietet **Danach
aktualisieren** (VulKara aktualisiert und startet neu, sobald es fertig ist; **Nicht warten** nimmt das zurück; solange startet nichts Neues) oder
**Abbrechen und jetzt aktualisieren** (fragt vorher; eine Laufzeit, die gerade installiert wird, läuft noch zu Ende).
Aktualisiert wird nur eine App in einem Ordner, in den sie
schreiben darf (in Programme, nicht aus dem Disk-Image gestartet). Mit Homebrew installiert? Das geht genauso;
`brew upgrade --cask vulkara` auch.

### Ordner

| Ordner | Standard | Hinweis |
| --- | --- | --- |
| Modelle | `~/VulKara/models` | |
| LoRAs | `~/VulKara/loras` | |
| Bilder und Videos | `~/VulKara/images` | Neue Ergebnisse landen hier; frühere bleiben, wo sie sind. |
| Verlauf | Datenordner der App | Ein neuer Ordner erhält eine Kopie des aktuellen Verlaufs. |
| Hilfsmodelle | `~/VulKara` | ControlNets, Posen- und Tiefenerkennung, Inhaltsfilter; werden beim ersten Bedarf heruntergeladen. |
| Runtimes | Datenordner der App | Nach einer Änderung werden die Runtimes im neuen Ordner neu installiert. |
| Cache für SSD-Streaming | im Ordner des jeweiligen Modells | Die Blöcke der Modelle, die Stück für Stück von der SSD geladen werden (etwa die doppelte Modellgröße). Hier wird ein Ordner pro Modell angelegt. Auf einer schnellen internen SSD ist SSD-Streaming schneller als auf einem externen Laufwerk. |

Alle Ordner können auf einem externen Laufwerk liegen. **Auswählen** öffnet den Ordnerdialog von macOS, den einzigen
Weg, einen Ordner festzulegen; **Standard** kehrt zum Standardordner zurück.

### Engine

- **Bevorzugte Runtime**: für Modelle, die sowohl Diffusers als auch MLX ausführen können. Zur Wahl stehen
  Automatisch, Diffusers und MLX.
- **Komprimierung importierter Modelle**: Bei Bedarf, Nie, 8 Bit oder 4 Bit. Das gilt für neue Importe.
- **Für andere Apps freigehaltener Arbeitsspeicher**: 0 bedeutet automatisch (20 %, mindestens 4 GB).
- **Große Modelle Stück für Stück von der SSD laden**: *Bei Bedarf* (Standard), *Immer* oder *Nie*. Lässt Modelle
  laufen, die nicht in den Arbeitsspeicher passen, mit geringerer Geschwindigkeit; siehe [SSD-Streaming](Modelle-de#hinzufügen). Wohin
  die Blöcke kommen, legst du unter Ordner → *Cache für SSD-Streaming* fest.
- **ComfyUI: GGUF-Modelle stückweise von der SSD laden**: an (Standard). ComfyUI gibt den Text-Encoder eines
  Modells nach dem Kodieren des Prompts frei, wenn weniger Speicher übrig ist, als die Einstellungen frei halten. Ein
  ComfyUI-Modell in GGUF (Wan 2.2 14B), das auch so nicht in den Arbeitsspeicher passt, hält nur einen Teil im
  Speicher und liest den Rest für jeden Schritt aus seiner Datei. Pony V7 (Q8_0, 1024 px) passt auf 16 GB jetzt ohne
  seinen Text-Encoder und wird ganz geladen: 47 s pro Schritt statt 65 s stückweise; auf 24 GB 44 s (stückweise wären
  es 50 s). Modelle, die passen, betrifft das nicht; safetensors werden immer ganz gelesen.
- **Speicher im Leerlauf freigeben**: *Nach 10 Min.* (Standard), 5, 30 oder 60 Min. oder *Nie*. Kommt so lange kein
  Job, geben die Engines ihr geladenes Modell frei, und der Speicher steht anderen Programmen zur Verfügung; das nächste
  Bild lädt es wieder. Gemessen mit Z-Image Turbo (MLX): nach einem Bild hielten die Engines 7,5 GB, freigegeben 1,1 GB.
- **Schritt-Cache**: *Aus* (Standard), *Leicht* oder *Stark*. Schritte, die das Bild kaum verändern, verwenden den
  vorigen Schritt wieder, statt vollständig berechnet zu werden; ein gestreamtes Modell liest diese Blöcke dann gar
  nicht erst von der SSD. FLUX.1 [dev] mit 28 Schritten: *Leicht* verwendet etwa 5 Schritte wieder (etwa 1,2× schneller,
  das Bild praktisch gleich), *Stark* etwa 15 (etwa 2× schneller, dasselbe Bild mit etwas weniger feinen Details). Das
  funktioniert für FLUX.1-Modelle mit der Runtime Diffusers; der Cache von diffusers kennt die Blöcke von FLUX.2,
  Qwen-Image 2.1 und Z-Image nicht, und SD 1.x, SDXL und Chroma werden ohnehin vollständig berechnet, für sie ändert die
  Einstellung also nichts (das Protokoll sagt es). Ein Ergebnis mit wiederverwendeten Schritten sagt das in seiner Notiz
  (wie viele von wie vielen).

![Einstellungen → Engine](images/screenshots/de/settings_engine.jpg)

Geänderte Ordner und Engine-Einstellungen erreichen die Engines vor dem nächsten Auftrag: Sie werden dann neu
gestartet, das nächste Modell wird also neu geladen.

### Darstellung

**Hell oder dunkel**: *System* (der Standard) folgt der Einstellung von macOS und wechselt mit ihr; *Hell* und *Dunkel*
halten die App in diesem Modus. Die Fenster der großen Ansicht wechseln mit. Der Startbildschirm bleibt in beiden
dunkel. Die Bildschirmfotos in dieser Anleitung zeigen den hellen Modus.

**Sprache**: *System* (der Standard) nimmt die erste von Englisch, Deutsch, Spanisch und Portugiesisch (Brasilien, Portugal) in der
Sprachliste von macOS (Systemeinstellungen → Allgemein → Sprache & Region), sonst Englisch; oder du wählst eine davon.
Die App wechselt sofort, in allen Fenstern, ohne Neustart. Modell-, LoRA- und Sampler-Namen, Prompts, die Protokolle,
der Problembericht und die Fehlermeldungen der Engines bleiben englisch. Zahlen bekommen das Dezimalzeichen der
Sprache; mit *System* folgen Datumsangaben der Region von macOS.

### Inhalte

- **Nacktheit in Ergebnissen erlauben**: standardmäßig aus. Ist es aus, werden Ergebnisse mit Nacktheit nicht angezeigt,
  und LoRAs und Vorschaubilder für Erwachsene fehlen in den Listen. Unabhängig von diesem Schalter werden sexuelle
  Inhalte mit Minderjährigen immer abgelehnt. Siehe [Inhaltsregeln](Inhaltsregeln-de#21-inhaltsregeln).
- **Signalton abspielen, wenn die Warteschlange abgearbeitet wurde**: standardmäßig an. Er spielt, wenn die ganze
  Warteschlange fertig ist, nicht nach jedem Auftrag.

### Fernzugriff

![Einstellungen → Fernzugriff](images/screenshots/de/settings_remote.jpg)

Öffne VulKara in einem Browser auf einem anderen Gerät im Heimnetzwerk oder via VPN-Verbindung – einem Handy, einem
Tablet, einem zweiten Rechner –, um von dort den aktuellen Bildstatus zu sehen, neue Ideen von unterwegs bereits
einzugeben und zu starten oder fertige Bilder im Verlauf anzusehen und herunterzuladen. Nur dieser Mac rechnet;
nichts geht ins Internet.

- **Fernzugriff erlauben**: standardmäßig aus. An, stellt der Mac die Seiten bereit und die Zeile darunter zeigt
  *Aktiv*.
- **Port**: standardmäßig 8787. Ist er belegt, wird der nächste freie genommen; die Adresse zeigt den tatsächlich
  verwendeten Port.
- **Verschlüsselt (HTTPS)**: standardmäßig an. VulKara legt eine kleine eigene Zertifizierungsstelle dieses Macs an
  und damit das Zertifikat, mit dem die Web-UI läuft; die Links beginnen dann mit https://. Nötig für **Teilen** und
  **Bild kopieren** im Browser, und das Token geht nicht mehr im Klartext durchs Netz. Aus: einfaches HTTP.
- **Erreichbar unter**: ein Link je Netzwerk, in dem der Mac ist, mit dem Zugangstoken schon darin. Öffne ihn auf dem
  anderen Gerät; das Token bleibt dort, wird also nur einmal eingegeben. Das Kopier-Symbol rechts neben einem Link
  kopiert ihn (*Link kopieren*, solange der Zeiger darauf steht), und der **QR-Code** öffnet denselben Link, wenn man
  ihn mit der Kamera eines Handys oder Tablets scannt.
- **Zertifikat für deine Geräte**: Öffne diesen Link einmal auf jedem Gerät und installiere das Zertifikat; danach
  öffnet der Browser die Web-UI ohne Warnung. Auf iPhone oder iPad schalte es anschließend unter Einstellungen →
  Allgemein → Info → Zertifikatsvertrauenseinstellungen ein; auf Android installiere es unter Einstellungen →
  Sicherheit → Verschlüsselung & Anmeldedaten → Zertifikat installieren → CA-Zertifikat. Bis dahin warnt der Browser
  einmal, dass der Seite nicht vertraut wird. Bekommt der Mac eine andere Adresse, macht VulKara ein neues Zertifikat
  von derselben Stelle; installiert werden muss dann nichts erneut. Das Zertifikat gilt nur für Adressen im lokalen
  Netz, nie für andere Websites.
- **Zugangstoken**: ein zufälliger Schlüssel, der beim ersten Einschalten des Fernzugriffs erzeugt wird. **Token
  erneuern** erzeugt sofort ein neues – die alten Links funktionieren nicht mehr und die anderen Geräte brauchen den
  neuen Link.

Ein Browser zeigt nur die Seiten zum Erstellen und Zusehen – Text, Bild, Video, Illusion, Inpainting, Pose, LoRA,
Modelle, Verlauf (ansehen, favorisieren, löschen), Favoriten, Tipps, Änderungen. Auf **Modelle** wählt, findet
(*Modelle finden*, *LoRAs finden*) und installiert er Modelle und LoRAs aus *Empfohlen*, von Hugging Face und Civitai;
Dateien des Macs hinzufügen, umbenennen, exportieren und entfernen bleibt dem Mac vorbehalten, ebenso die
Hilfsmodelle. Die übrigen Seiten, die auf den Mac gehören, bleiben dort (Einstellungen, Training, Verbessern,
Vergrößern, Restaurieren, Scans, Entwickeln, Leinwand, Hardware, Protokolle, Lizenzen, Über): Ein Browser kann keine Einstellungen
ändern, keine Runtimes installieren und keine Datei auf dem Mac erreichen außer den Bildern, die er gezeigt bekommt. Jedes Gerät behält seine eigene Sprache, im
Browser gewählt; die Sprache des Macs bleibt unberührt. Im Browser öffnet **Teilen** das Teilen-Menü des Handys
(WhatsApp, Signal, Telegram, Threema, Mail …), und **Bild kopieren** steht ebenfalls bereit, beides nur über HTTPS;
mit ausgeschaltetem HTTPS werden die Tasten nicht gezeigt.

Mit ausgeschaltetem HTTPS ist die Verbindung einfaches HTTP; nutze sie dann nur in einem Netzwerk, dem du vertraust.
Wenn die URL auf dem Remote-Gerät nicht geöffnet werden kann, erlaube in macOS eingehende Verbindungen für VulKara
(Systemeinstellungen → Netzwerk → Firewall).

### Datenschutz

![Einstellungen → Datenschutz](images/screenshots/de/settings_privacy.jpg)

Prompts, Bilder und Pfade verlassen den Mac nie, und die Nutzungsberichte der Bibliotheken (Hugging Face, diffusers,
transformers) sind abgeschaltet.

Was VulKara aus dem Internet holt, und wann: **Hugging Face** und **Civitai**, wenn du ein Modell, eine LoRA oder ein
Hilfsmodell suchst, installierst oder aktualisierst (Civitai auch für die Prüfsummen-Suche unten, wenn eingeschaltet);
**GitHub** für die Update-Prüfung der App (alle 15 Minuten) und ihrer Laufzeiten (täglich) und für Downloads wie uv, ComfyUI und die
Gesichtsmodelle von Restaurieren; **PyPI**, wenn eine Laufzeit installiert oder aktualisiert wird. Jeder dieser Dienste sieht
die IP-Adresse des Macs und was geholt wird; kein Prompt, Bild oder Pfad wird gesendet, und VulKara hat keine Telemetrie.

Die Seiten der App sehen nur Bilder in VulKaras eigenen Ordnern (Bilder, Modelle, LoRAs), die Bilder des Verlaufs und
die, die du ihr selbst gegeben hast, in einem Dialog ausgewählt oder auf ein Feld gezogen. Andere Bilder auf dem Mac
bleiben außer Reichweite, auch für Code, der vielleicht in eine Seite eingeschleust wird. Ein schon einmal verwendetes
Bild bleibt verfügbar; eines, das nie ausgewählt wurde, zeigt die Meldung *wurde der App nicht übergeben: Wähle es
erneut aus*.

- **Dateien anhand ihrer Prüfsumme auf Civitai nachschlagen**: standardmäßig aus. Ist es an, werden Modelle und LoRAs
  ohne bekannte Herkunft (von der Festplatte importiert) anhand ihres SHA-256 auf Civitai nachgeschlagen: ihre
  Trigger-Wörter, ein Vorschaubild und die Lizenz auf der Seite Lizenzen. Gesendet wird nur die Prüfsumme, aber sie
  verrät Civitai, welche Dateien auf diesem Mac liegen. Ist es aus, gibst du die Seite einer solchen Datei auf der
  Seite Lizenzen selbst an.
- **Fotoangaben entwickelter Fotos** (ohne Einstellung): Alle Fotoangaben der Kamera, auch der GPS-Ort, bleiben in den exportierten Fotos von Entwickeln erhalten. Sollen sie nicht mitreisen, entferne sie vor dem Weitergeben. Die Originale werden nie verändert.
- **Vorschaubilder von Modellen und LoRAs** (keine Einstellung): Bei jedem Start holt VulKara fehlende Vorschaubilder von dort, woher das Modell oder die LoRA kam (Civitai, oder Hugging Face: ein Bild des Repos oder seiner Modellkarte); kein anderer Server wird gefragt, und eine Quelle ohne Bild wird nicht erneut gefragt. Bilder aus Modellkarten laufen vorher durch den Inhaltsfilter.
- **Alle 15 Minuten nach App-Updates und einmal täglich nach Runtime-Updates suchen**: standardmäßig an; siehe [Update-Prüfung](#update-prüfung) und [App-Updates](#app-updates). Ist es aus,
  fragt **Jetzt prüfen** trotzdem, wann du willst.
- **Einmal täglich nach neueren Fassungen installierter Modelle suchen**: standardmäßig an; siehe [Updates](Modelle-de#updates).
  Es fragt Hugging Face nach dem Repository und Civitai nach der Modell-ID jedes dort installierten Modells: Sie sehen,
  welche Modelle du hast, sonst wird nichts gesendet (keine Prüfsummen, keine Dateinamen). Das Hugging-Face-Token geht
  nur mit, wenn ein Repository die Anfrage ohne es ablehnt.
- **Einmal pro Woche nach neu veröffentlichten Modellen suchen**: standardmäßig aus; siehe [Radar](Modelle-de#radar). Es liest die
  öffentlichen Listen von Hugging Face, Civitai und GitHub (mflux); nichts über dich oder deine Modelle wird gesendet.
  **Prüfen** auf einer Karte fragt Hugging Face nach genau diesem Modell.
- **Prompt-Cache**: Schon kodierte Prompts bleiben auf diesem Mac (höchstens 2 GB, die am längsten unbenutzten gehen
  zuerst), damit ein wieder verwendeter Prompt keinen Text-Encoder braucht, auch nach einem Neustart (Diffusers und
  MLX-Modelle, die ihren Text-Encoder auf kleinen Macs nur für neue Prompts laden). Die Zeile zeigt seine Größe;
  **Leeren** entfernt ihn.

### Zugriffstoken

Token für **Hugging Face** (Modelle mit einer zu akzeptierenden Lizenz, etwa FLUX.1 dev und SD 3.5) und **Civitai**
(Downloads, die ein Konto erfordern). Sie werden mit dem macOS-Schlüsselbund verschlüsselt gespeichert. Ein
gespeichertes Token wird nie wieder angezeigt; es lässt sich nur ersetzen oder entfernen. Einen kopierten
Civitai-Downloadlink mit `?token=…` darin kannst du ruhig einfügen: VulKara nimmt das Token heraus, bevor der Link
verwendet, angezeigt oder gespeichert wird.

Alle Einstellungen bleiben über Neustarts hinweg erhalten.
