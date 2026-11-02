# Fehlerbehebung

| Problem | Was hilft |
| --- | --- |
| *Noch keine Runtime installiert* | Einstellungen → Runtimes → Diffusers installieren. |
| Eine Runtime-Installation schlägt fehl | Sieh in Protokolle nach. Prüfe das Netzwerk und installiere dann mit **Aktualisieren** neu. Installationen laufen nacheinander; warte, bis eine laufende Installation fertig ist. |
| Etwas anderes geht schief | Protokolle → **Problem melden**: Sitzung auswählen, das Protokoll lesen (persönliche Daten durch `****` ersetzt) und damit ein GitHub-Issue öffnen. |
| *Für diese Seite ist noch kein Modell installiert.* | Jede Seite braucht ein passendes Modell: Bild zu Bild eines mit img2img, Video ein Wan-Modell, Illusion SDXL oder SD 1.5. |
| Ein Download braucht ein Token / eine Lizenz | Einstellungen → Zugriffstoken; akzeptiere die Lizenz auf der Hugging-Face-Seite des Modells. |
| Sehr langsam, oder der Mac lagert aus | Nimm ein kleineres oder komprimiertes Modell (4 Bit), schließe andere Apps, stelle *Für andere Apps freigehaltener Arbeitsspeicher* ein oder schalte SSD-Streaming ein. |
| Ein Ergebnis wird nicht gezeigt | Die Inhaltsprüfung hat es blockiert; der Auftrag sagt, warum. Ohne *Nacktheit erlauben* wird jede Nacktheit blockiert. |
| Der erste Auftrag einer Art dauert lange | Das Modell wird in den Arbeitsspeicher geladen, und Hilfsmodelle (ControlNet, Filter, Pose) werden beim ersten Mal heruntergeladen. |
| Video oder Vergrößern fehlt | Sie brauchen die Runtime ComfyUI. |
| Die Beschreibung der LoRA fehlt | Die LoRA hat keine bekannte Quellseite, oder Civitai braucht dafür ein Token. |
| *The LoRA … does not fit this … model* | Sie wurde für ein anderes Modell oder eine andere Unterbasis gemacht (z. B. FLUX.2 [klein] 9B statt 4B). Wähle ein Modell ihrer Familie; die Seite Modelle zeigt, wofür sie ist. |
| *Could not tell which model this LoRA was trained for* | Ihre Datei nennt keinen bekannten Modelltyp. Importiere sie von ihrer Seite auf Civitai oder Hugging Face, wo die Quelle das Basismodell angibt. |
| *… needs diffusers 0.41 or newer* (Qwen-Image 2.1) | Einstellungen → Runtimes → **Aktualisieren** für die Runtime Diffusers. |
| *… does not fit into this Mac's memory; streaming it from the SSD needs … GB free disk space* | Schaffe Platz auf diesem Laufwerk oder wähle in den Einstellungen einen anderen Ordner für *Cache für SSD-Streaming*. |
| *Only … GB of memory free for the planned … GB …: macOS moves other programs to the swap, the picture is usually as fast* | Andere Apps oder eine andere Engine belegen ein paar GB. Nichts zu tun: das Bild bleibt gleich schnell, ruhende Apps wandern in den Swap (gemessen bis 10 GB Fehlmenge auf einem 24-GB-Mac; auf 16 GB kommt der deutliche Hinweis ab 4 GB). |
| *Only … GB of memory free for the planned … GB …: this picture may take many times longer* | Andere Apps oder eine andere Engine belegen den Arbeitsspeicher. Schließe sie oder warte, bis ihr Auftrag fertig ist, und starte das Bild dann neu. |
| Der KI-Schritt beim Restaurieren wird abgelehnt | Eine Leitplanke hat ihn gestoppt (der Auftrag sagt, welche): Male den Schaden genauer, erhöhe *Erlaubte Veränderung* ein wenig oder schalte die Gesichtsprüfung bei einem Foto ohne Gesichter aus. |
| macOS öffnet die App beim ersten Mal nicht | Systemeinstellungen → Datenschutz & Sicherheit → **Dennoch öffnen** (nur bei Builds, die nicht notarisiert wurden). |
