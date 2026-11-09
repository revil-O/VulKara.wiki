# Hardware, Protokolle, Änderungen, Lizenzen, Über

![Hardware](images/screenshots/de/hardware.jpg)

- **Hardware**: dieser Mac, wie die Engines ihn sehen. Der Chip mit seinen Performance- und Effizienz-Kernen, der
  gemeinsame Arbeitsspeicher und der Anteil davon, den Metal einem Prozess erlaubt (das GPU-Budget, etwa drei Viertel),
  die GPU-Kerne, ein **Ressourcenmonitor** (der Arbeitsspeicher, den VulKara und seine Engines belegen, was das System belegt, die CPU und die GPU, wie ihr Treiber sie meldet, den Swap auf der SSD, alle zwei Sekunden),
  die Caches für SSD-Streaming mit dem freien Platz auf ihrem Laufwerk und die **Leitplanken** aus Einstellungen →
  Engine: freigehaltener Arbeitsspeicher, SSD-Streaming, Schritt-Cache, bevorzugte Runtime. **Infos kopieren** legt
  alles in die Zwischenablage, für einen Fehlerbericht.
  **Benchmark** misst ein Modell auf diesem Mac: Modell, Größe (seine eigene, 512, 768 oder 1024 px) und ein bis drei
  Bilder wählen, dann **Messen**. Die Bilder laufen mit den Schritten, der Guidance und dem Sampler des Modells durch
  die Warteschlange, für jedes Modell mit demselben Prompt und Seed; das erste lädt auch das Modell. **Neuer Prompt je Bild** hängt an den Prompt jedes Bildes eine Zahl an, damit
  jedes seinen Prompt neu kodiert, wie ein geänderter Prompt; ohne das nehmen die Bilder nach dem ersten den kodierten
  Prompt aus dem Cache. Die Tabelle zeigt
  die Sekunden pro Schritt, das ganze Bild (das erste mit Laden), den höchsten Speicher von VulKara mit seinen Engines
  (wie macOS ihn zählt, mit dem, was die GPU hält) und vom System und den Swap, den das Bild dazu brauchte (ab 0,5 GB hervorgehoben: der Speicher wurde knapp und jeder Schritt
  ist langsamer), und in einer eigenen Spalte die Abschnitte, die die Engine
  durchlaufen hat (Wechsel zu Diffusers, SSD-Streaming vorbereiten, Quantisieren, Laden, Generieren), jeweils mit ihrer
  Dauer; ein hochzählender Prozentwert bleibt eine Zeile. *Bitgröße* zeigt, in welcher Größe jeder Teil des Modells lief
  (Transformer 8 Bit, Text-Encoder 4 Bit, ein GGUF-Typ wie Q8_0, von der SSD gestreamt). Die (i)-Badges nennen die
  Grenzen: MLX zählt den größten Teil seines Ladens unter *Generieren*, Diffusers nennt nur die Teile seines
  Speicherplans. Was während des Bildes nachgeladen werden musste, steht ebenfalls da: unter *Speicher*, wie viel der
  Mac von seinen Laufwerken und aus dem Swap zurückgelesen hat, und bei den Abschnitten die Zeit, in der die Schritte
  auf Blöcke eines von der SSD gestreamten Modells gewartet haben. *Engine höchstens* ist die eigene Spitze der Engine für das Bild (wie macOS sie für die Prozesse der Engine zählt) neben dem, was ihr Speicherplan erwartet hat (*geplant*); mehr als 0,5 GB über dem Plan ist markiert. Vor jedem Bild halten die Engines ihren Plan gegen den Speicher, der in dem Moment frei ist: MLX dekodiert das Bild in Kacheln, wenn es am Stück nicht passen würde (ohne sichtbaren Unterschied), und ein Bild, für das der Speicher trotzdem knapp ist, sagt in seinem Auftrag, wie viel frei war.
  Jeder Lauf ist ein eigener Block mit Größe und
  Bitgröße, Zeit, Speicher und Abschnitten nebeneinander. **Stoppen** (oder Abbrechen in der Auftragsleiste) stoppt alle
  Bilder des Benchmarks; gestoppte Läufe verschwinden aus der Liste, weil sie nichts vollständig gemessen haben. **Als Tabelle kopieren** legt die
  Läufe als Markdown-Tabelle mit Chip und Arbeitsspeicher in die Zwischenablage. Jeder Lauf nennt die App-Version und
  den Code-Stand, aus dem sie gebaut ist (Commit, + bei nicht eingecheckten Änderungen, Bauzeit), so bleiben Läufe
  verschiedener Versionen auseinander. Die Bilder bleiben im Verlauf.
  **Monitor** (App-Menü VulKara → Monitor oder das VulKara-Symbol in der Menüleiste) öffnet ein kleines Fenster mit
  dem laufenden Auftrag: Modell, Größe, Schritte, Fortschritt, Sekunden pro Schritt, Restzeit und der Speicher von
  VulKara mit seinen Engines (mit dem Anteil der GPU) gegen den Speicherplan des Auftrags, mit Spitze und Swap dazu. Auf
  dem Mac, auf dem gemessen wurde (Mac mini M4, 16 GB), vergleicht er außerdem Zeit pro Bild und Spitze mit den
  Messwerten des Modells (docs/MEASUREMENTS.md), nur bei dessen Standardeinstellungen. Grün liegt darunter, Orange mehr
  als 10 % darüber, Rot mehr als 25 %; zwischen den Aufträgen wird nichts verglichen. Darunter CPU und GPU dieses Macs
  mit den letzten Minuten, Speicher, Swap und SSD-Streaming-Cache.

  ![Monitor](images/screenshots/de/monitor.jpg)

- **Protokolle**: was die Engines und Installationsprogramme melden, jede Zeile mit Datum und Uhrzeit. Fertige
  Downloads zeigen ihre Größe und Geschwindigkeit. **Alles kopieren** kopiert die Zeilen dieser Sitzung, wie sie sind.
  Jeder Start von VulKara schreibt eine eigene Protokolldatei
  (`~/Library/Application Support/VulKara/logs/session-2026-10-11_14-02-37.log`, Datum und Uhrzeit des Starts); die
  letzten 10 werden behalten, ältere beim nächsten Start gelöscht. Die Datei einer Sitzung endet bei 5 MB mit einem
  Hinweis; die Seite zeigt trotzdem alle Zeilen. Die einzelne `vulkara.log` früherer Versionen wird einmalig in
  Sitzungsdateien aufgeteilt.
- **Änderungen**: was sich von Version zu Version geändert hat, das Neueste zuerst; die installierte Version ist
  markiert. Die kleinen Symbole unten in der Navigation sind, in zwei Reihen, Einstellungen, Protokolle, Änderungen,
  Lizenzen und Über.

  ![Änderungen](images/screenshots/de/changelog.jpg)

<table>
<tr>
<td><img src="images/screenshots/de/licenses.jpg" alt="Lizenzen"></td>
<td><img src="images/screenshots/de/about.jpg" alt="Über"></td>
</tr>
</table>

- **Lizenzen**: für jedes bekannte Modell seine Lizenz und ob das Modell und seine Bilder kommerziell genutzt werden
  dürfen (*Ja*, *Mit Auflagen*, *Nein*), die Software in der App und in den Runtimes sowie die Lizenz von VulKara.
  **Installiert** listet die Modelle und LoRAs auf diesem Mac. Modelle aus der Liste bekommen deren Eintrag. Für alle
  anderen liest die App die Lizenz dort, wo sie herkommen: die Berechtigungen der Ersteller auf Civitai oder die Lizenz
  in der Model Card auf Hugging Face. Eine Datei ohne bekannte Herkunft wird anhand ihrer Prüfsumme auf Civitai
  nachgeschlagen oder anhand eines Ordners, der wie ihr Hugging-Face-Repository heißt (`owner_repo_SD1`). Findet das
  nichts, nimmt **Seite angeben** einen Link zu Civitai oder Hugging Face entgegen. Die Lizenz des Basismodells (zum
  Beispiel CreativeML Open RAIL-M für SD 1.5) kommt hinzu, und *Modell* und *Bilder* zeigen die strengere der beiden.
  Was gelesen wurde, wird als `licence.json` im Ordner des Modells gespeichert: Es wandert mit dem Modell in den
  Papierkorb und kommt mit ihm zurück. **Erneut prüfen** liest alle neu.
- **Über**: Version, dieser Mac mit seinem Namen (zum Beispiel *Mac mini (2024) · Apple M4 · 16 GB*) und macOS, was wo läuft, die Lizenzanforderungen der Modelle und die unten beschriebenen
  Maßnahmen zu Inhalten.

### Ein Problem melden

**Problem melden** auf der Seite Protokolle (auch verlinkt unter *Lizenz und Unterstützung* auf der Seite Über)
bereitet ein Protokoll für ein GitHub-Issue vor. Nichts verlässt den Mac, außer du postest es selbst.

<table>
<tr>
<td width="50%"><img src="images/screenshots/de/report_sessions.jpg" alt="Die Sitzung auswählen"></td>
<td width="50%"><img src="images/screenshots/de/report_log.jpg" alt="Das Protokoll mit ausgeblendeten persönlichen Daten"></td>
</tr>
</table>

1. **Wähle die Sitzung**, in der das Problem aufgetreten ist. Die Liste zeigt die letzten 10 mit dem Tag, der Zeit vom
   Start bis zur letzten Zeile, der Zahl der Zeilen, wie viele Zeilen von einem Fehler berichten (*error*, *failed*,
   *Traceback*) und welche *Diese Sitzung* ist. Anfangs ist die neueste frühere Sitzung mit Fehlern gewählt.
2. **Lies das Protokoll.** **Protokoll zeigen** zeigt es mit persönlichen Daten, die durch `****` ersetzt sind, und
   einer Zusammenfassung dessen, was ausgeblendet wurde (zum Beispiel *Hidden: 41 paths, 2 tokens, 3 prompts and
   texts*). Ausgeblendet werden: dein Benutzername und dein Benutzerordner (als `~` gezeigt), der Name des Macs, die
   Namen deiner Laufwerke und deiner eigenen Ordner, Dateinamen von Bildern und Videos, Prompts, Negativ-Prompts,
   Bildbeschreibungen, Notizen, Titel und Beschreibungen, Zugriffstoken und Schlüssel, die Abfragen von Links, E-Mail-,
   IP- und MAC-Adressen sowie IDs. Namen von Modellen und LoRAs, die eigenen Ordner der App (`models`, `loras`,
   `runtimes`, …), Prüfsummen und Fehlermeldungen bleiben, weil sie zeigen, was schiefgelaufen ist. Lies es trotzdem,
   bevor du es postest: Ein Issue ist öffentlich.
3. **Kopieren** legt das Protokoll mit einem kurzen Kopf (VulKara-Version, macOS-Version, das Mac-Modell mit Chip und
   Arbeitsspeicher) in die Zwischenablage. **GitHub-Issue öffnen** kopiert dasselbe und öffnet im Browser ein neues
   Issue von VulKara mit einem Titel und einem kurzen Text zum Ausfüllen; füge das Protokoll darunter ein (⌘V). Ein
   GitHub-Issue fasst etwa 65.000 Zeichen: Bei einem längeren Protokoll werden die neuesten Zeilen für das Issue kopiert,
   und der Dialog sagt, wie viele frühere Zeilen weggelassen wurden. **Andere Sitzung** geht zurück zur Liste,
   **Schließen** beendet.
