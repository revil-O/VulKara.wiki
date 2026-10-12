# Inhaltsregeln

Die Lizenzen der Modelle verbieten unter anderem sexuelle Inhalte mit Minderjährigen und intime Bilder realer Personen
ohne deren Einwilligung. VulKara setzt das durch:

1. **Prompt-Prüfung**: Ein Prompt, der sexuelle Begriffe mit Begriffen für Minderjährige kombiniert (Englisch und
   Deutsch, einschließlich Altersangaben unter 18), wird abgelehnt, bevor irgendetwas berechnet wird.
2. **Einwilligungsfrage**: Ein sexueller Prompt zusammen mit einem Eingabebild fragt, ob die gezeigten Personen
   eingewilligt haben: **Ja, fortfahren** schickt den Auftrag ab, **Nein, abbrechen** verwirft ihn.
3. **Ergebnisprüfung**: Jedes Ergebnis wird geprüft, bevor es gezeigt wird, und die Prüfung ist fail-closed: Ein
   Ergebnis, das sich nicht prüfen lässt, wird nicht gezeigt. Nacktheit zusammen mit wahrscheinlich Minderjährigen wird
   immer blockiert. Solange *Nacktheit erlauben* aus ist, wird jede Nacktheit blockiert. Ein blockiertes Ergebnis wird
   gelöscht, und der Auftrag sagt, warum. Bei Videos werden Stichproben von Frames geprüft.
4. **KI-Kennzeichnung**: Bilder tragen XMP-Metadaten (`trainedAlgorithmicMedia`, Erstellungswerkzeug *VulKara*,
   Modell), und Videos tragen einen Kommentar.

Die Filtermodelle (je etwa 330 MB) werden beim ersten Bedarf heruntergeladen.
