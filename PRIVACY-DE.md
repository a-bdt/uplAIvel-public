# Datenschutz im privaten Android-Test

Technische Übersicht zum internen Teststand v0.38. Eine vollständige Datenschutzerklärung ist in Vorbereitung.

| Funktion | Verarbeitung |
| --- | --- |
| Sprachkalibrierung | Nach Anhören und Bestätigen liegen bis zu fünf Originalaufnahmen je Profil im privaten App-Speicher. Du kannst sie einzeln anhören, ersetzen oder löschen. Sie sind von App-Backups ausgeschlossen. |
| Validierung und laufende Erkennung | Kurze Audiopuffer und akustische Merkmale werden lokal im Arbeitsspeicher verarbeitet. Validierungsaufnahmen, verworfene Proben und normale Mikrofondaten werden nicht als Audio archiviert. |
| Testreihen im Entwicklermodus | Eine Aufnahme bleibt nur dann als Testprobe erhalten, wenn du sie ausdrücklich speicherst. Die beiden Testreihen liegen getrennt im privaten Gerätespeicher und sind von App-Backups ausgeschlossen. Du kannst gespeicherte Proben einzeln anhören oder löschen. Die Offline-Auswertung der gespeicherten Testproben startet das Mikrofon nicht. |
| Medien | Der optionale Android-Benachrichtigungszugriff dient der Auswertung von Mediensitzungen. Die Berechtigung ist weitreichend. Die aktuelle Implementierung wertet keine Nachrichteninhalte aus. |
| Sprachgespräch | Nach Übergabe an ChatGPT verarbeitet ChatGPT die Sprache. Wenn du das Mikrofon in uplAIvel stoppst, läuft ein begonnenes Gespräch in ChatGPT weiter, bis du es dort beendest. |

Dieser private Android-Teststand hat keine eigene Internetberechtigung.

[Privacy in English](PRIVACY-EN.md) · [Startseite](README.md)
