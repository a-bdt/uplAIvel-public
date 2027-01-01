# uplAIvel · Versionshistorie / Development changelog

Hier stehen Änderungen und Prüfergebnisse aus ausgewählten privaten Android-Testständen. Die App befindet sich im privaten Test. Die Produktbeschreibung hat eine eigene Versionsnummer.

Selected changes and findings from private Android test builds. The app is in private testing. The product overview is versioned independently.

## v0.38 · Build 38

**DE** · Zwei getrennte Reihen bieten je 40 Plätze für Weckwort- und Kontrollproben in Ruhe und mit TV. Die bisherige Reihe samt Auswertung und Kalibrierung bleibt nach dem signaturgleichen Update erhalten. So kann eine zweite Stimme auf derselben Phrase unabhängig geprüft werden.

**EN** · Two separate series each hold 40 wake-phrase and control samples in quiet conditions and with TV audio. The existing series, report and calibration were preserved by the same-signature update. A second speaker can be evaluated independently on the same phrase.

## v0.37 · Build 37

**DE** · Testaufnahmen werden nach ausdrücklichem Speichern im privaten Gerätespeicher abgelegt. Dieselben Clips können anschließend ohne Mikrofon über mehrere Schwellen hinweg geprüft werden. Der Bericht trennt frühe Erkennung und Bestätigung am Abschnittsende sowie positive und negative Proben.

Ein weiterführender Offline-Versuch kombinierte überlappende Sprachfenster mit einer lokalen zweiten Prüfung für unsichere Treffer. Im zusammengesetzten Teststrom wurden 10 von 10 Ansprachen in Ruhe, 9 von 10 bei TV und 0 von 25 Kontrollaufnahmen als Weckwort gewertet. Das ist ein Befund aus gespeicherten Testaufnahmen. Die Zweistufen-Variante ist separat vom regulären Aktivierungspfad, und die Abnahme im Dauerbetrieb steht aus.

**EN** · Saved test recordings stay in private on-device storage. Offline replay compares several thresholds on the same clips without opening the microphone and reports early and end-confirmed detections separately.

A separate offline experiment combined overlapping windows with a second local check for uncertain matches. On a stream assembled from the saved test clips, it detected 10 of 10 quiet utterances and 9 of 10 with TV audio, with no hits on 25 control recordings. This detector remains an experimental path. Continuous live operation has yet to be verified.

## v0.36 · Build 36

**DE** · Der lokale Kurztest und die 60-Sekunden-Kontrolle vergleichen bei sechs Merkmalen zusätzlich 0,45 mit 0,42 auf demselben Signal. Der Build wurde signiert und zugunsten der Offline-Testreihe übersprungen.

**EN** · The local short trial and 60-second control compare 0.45 with 0.42 using six features on the same signal. The build was signed and skipped in favor of the offline test series.

## v0.35 · Build 35

**DE** · Auch im 60-Sekunden-Fenster ohne Weckwort protokolliert die App Sprachschwelle, Segmente und den besten Vorlagenabstand. Damit sind Störsprache und ähnlich klingende Phrasen mit dem kurzen Weckwortversuch vergleichbar.

**EN** · The 60-second control now reports speech thresholds, segments and the closest reference distance, making background speech and similar-sounding phrases easier to compare with wake-phrase trials.

## v0.34 · Build 34

**DE** · Die kurze Probe zeigt Startpegel, Sprachschwelle und Segmentgrenzen sowie Gründe für übersprungene Ausschnitte. Der beste bewertete Abstand und seine Zeit im Fenster werden numerisch ausgewiesen.

**EN** · The short trial reports starting level, speech threshold, segment boundaries, reasons for skipped windows, and the timing and distance of the best scored window.

## v0.33 · Build 33

**DE** · Beide Merkmalsdarstellungen werden am selben Mikrofonstrom geprüft. Der Entwicklermodus zeigt pro Variante frühe Kandidaten und erneute Bestätigungen am Abschnittsende.

**EN** · Two feature sets run on the same microphone stream. The developer view shows early candidates and checks at the end of the segment for each variant.

## v0.32 · Build 32

**DE** · Dieselbe Aufnahme eines Versuchs kann mit 13 oder sechs Cepstralkoeffizienten ausgewertet werden. Der Vergleich unterstützt das aktive Weckwort und einen ähnlich klingenden Kontrollsatz.

**EN** · A single trial recording can be compared using 13 or six cepstral coefficients. The test accepts either the active wake phrase or a similar-sounding control sentence.

## v0.31 · Build 31

**DE** · Zwei getrennte Ansprachen aus normaler Entfernung werden am selben Mikrofonweg verglichen. Das Protokoll erfasst die Abstände zur neuen Probe und zu den fünf aktiven Vorlagen.

**EN** · Two utterances at normal distance are recorded using the same input route. The report compares them with each other and with the five active references.

## v0.30 · Build 30

**DE** · Wenige aktive Frequenzbänder erzeugen bei der Validierung einen Hinweis. Technisch geeignete Aufnahmen gelangen trotzdem zum Vorlagenvergleich. Für neue Trainingsvorlagen bleibt das bisherige Kriterium bestehen.

**EN** · Few active frequency bands now raise a warning during validation. Technically usable recordings can still reach matching. The existing rule for new training references remains in effect.

## v0.29 · Build 29

**DE** · Der Entwicklermodus zeigt Aufnahme, Bestätigung, Abbruch und Speicherung an. Im Fünf-Minuten-Test ist die Restzeit sichtbar. Ein Abbruch durch einen Bildschirmneuaufbau bleibt erkennbar.

**EN** · The developer view shows recording, confirmation, cancellation and save states. The five-minute control shows time remaining and preserves an interruption notice after a screen rebuild.

## v0.28 · Build 28

**DE** · Ein bestätigbares Fünf-Minuten-Fenster ergänzt die kürzere Kontrolle mit TV oder Gespräch. Früh erkannte Kandidaten und Bestätigungen am Abschnittsende werden getrennt gezählt.

**EN** · A five-minute, confirmable control supplements the shorter TV and conversation tests. Early candidates and end-of-segment confirmations are counted separately.

## v0.27 · Build 27

**DE** · Ein Frühtreffer wird nach einer erkannten Pause anhand des vollständigen Sprachabschnitts erneut geprüft. Die Oberfläche kennzeichnet aktives Weckwort und separates Vergleichsprofil.

**EN** · An early candidate is checked again after a pause marks the end of the speech segment. The developer view marks the active phrase and the comparison profile separately.

## v0.26 · Build 26

**DE** · Ein gemeinsamer Mikrofonstrom zeigt, ob die Suche nach einem zu langen Ausschnitt innerhalb desselben Segments einen späteren passenden Kandidaten findet.

**EN** · A shared microphone stream compares two segment strategies. The experiment checks whether continuing after an oversized window can recover a later match.

## v0.25 · Build 25

**DE** · Testpersonen bestätigen, ob sie die Phrase einmal oder gar nicht gesagt haben. Anzahl und Zeitpunkt der Detektorkandidaten werden davon getrennt protokolliert.

**EN** · Users mark whether they said the phrase once or did not say it. Candidate counts and timing are recorded separately from that confirmation.

## v0.24 · Build 24

**DE** · Der Diagnosemodus vergleicht Mikrofonabschnitte mit den vorhandenen Vorlagen bei einer Testgrenze von 0,36. Er zählt Frühtreffer, ohne aus der Testprobe einen Chat zu öffnen.

**EN** · The local diagnostic mode compares incoming segments with existing references at a test threshold of 0.36 after edge trimming. The diagnostic trial does not open a chat.

## v0.23 · Build 23

**DE** · Standardverarbeitung und Randschnitt erhalten dieselben Abschnitte. Der Vergleich zählt Kandidaten über fünf Schwellen und ergänzt eine bestätigte Kontrolle ohne Weckwort.

**EN** · Standard and edge-trimmed processing receive the same segments. Five thresholds are compared, and the app adds a confirmed control without the wake phrase.

## v0.22 · Build 22

**DE** · Die App vergleicht jede Trainingsvorlage mit den vier anderen. Ein zusätzlicher Vergleich an separat bestätigten Validierungsaufnahmen zeigt die Auswirkungen von Randschnitt und Schwelle getrennt.

**EN** · Each training reference is compared against the other four. Separately confirmed recordings help distinguish the effects of edge trimming and threshold changes.

## v0.21 · Build 21

**DE** · Der private Testbuild untersucht Validierung und Erkennung des aktiven „Hey Chatty“-Profils. Installation und Paketidentität wurden auf dem Fold geprüft.

**EN** · This private build examines validation and detection for the active “Hey Chatty” profile. Installation and package identity were checked on the Fold.

## v0.20 · Build 20

**DE** · Ein Diagnosemenü vergleicht den regulären App-Start mit einem Sprachlink und protokolliert Rückfälle. Der reguläre Weckwortpfad verwendet weiterhin den bisherigen Sprachlink. Der OsmAnd-Prototyp läuft separat am Rechner.

**EN** · The developer menu compares the regular app launch with a voice link and logs fallbacks. Regular wake-phrase activation still uses the existing link. The OsmAnd prototype runs separately on a computer.

## v0.19 · Build 19

**DE** · Überarbeitete Kopfzeile, Berechtigungsanzeige und Anordnung der Sprachfunktionen. Der manuelle Chatty-Vergleich rückt in den Entwicklermodus. Fahrzeugdiagnose und situative Medienfortsetzung bleiben erreichbar.

**EN** · The home header, permission indicators and arrangement of voice functions were revised for device testing. The manual Chatty comparison moved to developer mode. In-car diagnostics and conditional media resumption remain available.

## v0.18 · Build 18 · 29.12.2026

**DE** · Die Startseite und die Hilfe sind neu gegliedert. Für eine Aktivierungsphrase lassen sich fünf lokale Trainingsaufnahmen einzeln anhören, ersetzen oder löschen. Drei separate Aufnahmen dienen der Prüfung. Mehrere Phrasen lassen sich in getrennten Profilen vergleichen. Das Update auf dem Testgerät ist bestätigt. Die Funktionsabnahme und die Prüfung bei Umgebungsgeräuschen laufen weiter.

**EN** · The home screen and help have been reorganized. You can listen to, replace or delete each of five local wake-phrase training recordings. Three separate recordings are used for validation. Separate profiles let you compare phrases. The update was confirmed on the test device. Functional acceptance and testing in background noise are still in progress.

## v0.17 · Build 17

**DE** · Startseite, Einstellungen, Diagnose und Testcenter sind getrennt. Der Medienstatus ist sichtbar. Wo die Fortsetzung angeboten wird, löst sie ein Tastendruck aus.

**EN** · Home, settings, diagnostics and the test center are separate. Media status is visible. When resuming playback is offered, the user starts it with a button press.

## v0.16

**DE** · Der Prototyp vergleicht das Verhalten bei laufender Medienwiedergabe und erprobt das gezielte Fortsetzen per Tastendruck.

**EN** · The prototype compares behavior while media is playing and tests resuming playback with a button press.

## v0.14–v0.15

**DE** · Die Tests wurden auf den Bluetooth-Audioweg und die Audioübergabe ausgeweitet. Eine Checkliste unterstützt Tests im Fahrzeug.

**EN** · Testing expanded to Bluetooth audio routing and audio handoff. An in-app checklist guides in-car testing.

## v0.8–v0.13

**DE** · Die frühen Prototypen erprobten den Sprachstart auf einem bereits entsperrten Gerät, die lokale Aktivierung mit Tonsignal und die Prüfung des Mikrofoneingangs im Dauerbetrieb.

**EN** · Early prototypes tested voice start on an already unlocked device, local wake-phrase activation with an audible cue, and microphone input during continuous operation.
