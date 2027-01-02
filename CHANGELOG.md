# uplAIvel development changelog

uplAIvel tests starting a voice conversation with the AI app you already use. The entries below describe internal Android test builds and selected device checks through **v0.46 (Build 46)**. Public Android downloads are not available at this stage.

[Project overview](README.md) · [Deutsch zum aktuellen Build](RELEASE-NOTES-Build46.md)

## v0.46 · Build 46 · Internal candidate

[English release notes](RELEASE-NOTES-Build46-EN.md) · [Deutsche Versionshinweise](RELEASE-NOTES-Build46.md)

Added a temporary wake window and an opt-in Android assistant route for background launch. Local checks passed. The Fold lock-screen and repeat-launch tests are pending.

## v0.45 · Build 45 · Internal testing

[English release notes](RELEASE-NOTES-Build45-EN.md) · [Deutsche Versionshinweise](RELEASE-NOTES-Build45.md)

Discarding a recording returns to the same recording prompt. Individual control recordings can be replaced, and ZIPA identifies a control that matches the enrolled wake phrase.

## v0.44 · Build 44 · Internal testing

[English release notes](RELEASE-NOTES-Build44-EN.md) · [Deutsche Versionshinweise](RELEASE-NOTES-Build44.md)

Added guided enrolment for “Hey Chatty” on fresh installations, continuous listening and automatic Bluetooth microphone selection. The Fold confirmed the Soundcore recording route and separate profile. Live headset validation remains open.

## v0.43 · Build 43 · Internal testing

[English release notes](RELEASE-NOTES-Build43-EN.md) · [Deutsche Versionshinweise](RELEASE-NOTES-Build43.md)

ZIPA was used for both validation and wake-phrase detection on the Fold with existing recordings. In a live check, saying “Hey Chatty” with the screen off opened ChatGPT Voice. Opening ChatGPT from its app icon kept a new chat in text mode.

## v0.42 · Build 42 · Internal testing

[English release notes](RELEASE-NOTES-Build42-EN.md) · [Deutsche Versionshinweise](RELEASE-NOTES-Build42.md)

A large wake-phrase tile sits above direct home-screen buttons for Privacy, About, Legal notice and Help & contact. Internal developer tools open from About. The update on the Fold passed twelve automated device checks, including keyboard navigation, 200 percent system text, a simulated 320 dp window and landscape navigation.

The [FAQ](FAQ.md) describes device locking and how to end an active AI session if you lose your phone.

## v0.41 · Build 41 · Internal testing

[English release notes](RELEASE-NOTES-Build41-EN.md) · [Deutsche Versionshinweise](RELEASE-NOTES-Build41.md)

The local comparison places the microphone stop button directly below its countdown. The test on the Fold verified both stop controls, in the app and in the Android notification. All 11 automated device checks passed, including selected keyboard, text scaling, narrow layout and landscape checks.

## v0.40 · Build 40 · Internal testing

[English release notes](RELEASE-NOTES-Build40-EN.md) · [Deutsche Versionshinweise](RELEASE-NOTES-Build40.md)

About uplAIvel adds an offline accessibility statement with the current test scope and a contact for reporting barriers. This build improves system status icons and dialog action contrast, marks the language of selected text, and exposes calibration updates to assistive technology.

## v0.39 · Build 39 · Internal testing

[English release notes](RELEASE-NOTES-Build39-EN.md) · [Deutsche Versionshinweise](RELEASE-NOTES-Build39.md)

The home screen focuses on voice activation. Developer options reveal settings, diagnostics and test tools. Privacy, legal notice and licenses follow the shared abdt structure used in HealthBridge.

The shared ZIPA detection core recognized 39 of 40 wake phrases, including 19 of 20 with TV audio, in offline replay on the Fold. None of 45 controls triggered. A second offline run after installation of Build 39 reproduced these counts. Live acceptance is pending.

## v0.38 · Build 38 · Internal testing

[Release notes in German](RELEASE-NOTES-Build38.md)

Two separate series each hold 40 wake-phrase and control samples in quiet conditions and with TV audio. The existing series, report and calibration were preserved by the same-signature update. A second speaker can be evaluated independently on the same phrase.

## v0.37 · Build 37 · Internal testing

[Release notes in German](RELEASE-NOTES-Build37.md)

Saved test recordings stay in private on-device storage. Offline replay compares several thresholds on the same clips without opening the microphone and reports early and end-confirmed detections separately.

A separate offline experiment combined overlapping windows with a second local check for uncertain matches. On a stream assembled from the saved test clips, it detected 10 of 10 quiet utterances and 9 of 10 with TV audio, with no hits on 25 control recordings. This detector remains an experimental path. Continuous live operation has yet to be verified.

## v0.36 · Build 36 · Internal testing

[Release notes in German](RELEASE-NOTES-Build36.md)

The local short trial and 60-second control compare 0.45 with 0.42 using six features on the same signal. The build was signed and skipped in favor of the offline test series.

## v0.35 · Build 35 · Internal testing

[Release notes in German](RELEASE-NOTES-Build35.md)

The 60-second control now reports speech thresholds, segments and the closest reference distance, making background speech and similar-sounding phrases easier to compare with wake-phrase trials.

## v0.34 · Build 34 · Internal testing

[Release notes in German](RELEASE-NOTES-Build34.md)

The short trial reports starting level, speech threshold, segment boundaries, reasons for skipped windows, and the timing and distance of the best scored window.

## v0.33 · Build 33 · Internal testing

[Release notes in German](RELEASE-NOTES-Build33.md)

Two feature sets run on the same microphone stream. The developer view shows early candidates and checks at the end of the segment for each variant.

## v0.32 · Build 32 · Internal testing

[Release notes in German](RELEASE-NOTES-Build32.md)

A single trial recording can be compared using 13 or six cepstral coefficients. The test accepts either the active wake phrase or a similar-sounding control sentence.

## v0.31 · Build 31 · Internal testing

[Release notes in German](RELEASE-NOTES-Build31.md)

Two utterances at normal distance are recorded using the same input route. The report compares them with each other and with the five active references.

## v0.30 · Build 30 · Internal testing

[Release notes in German](RELEASE-NOTES-Build30.md)

Few active frequency bands now raise a warning during validation. Technically usable recordings can still reach matching. The existing rule for new training references remains in effect.

## v0.29 · Build 29 · Internal testing

[Release notes in German](RELEASE-NOTES-Build29.md)

The developer view shows recording, confirmation, cancellation and save states. The five-minute control shows time remaining and preserves an interruption notice after a screen rebuild.

## v0.28 · Build 28 · Internal testing

[Release notes in German](RELEASE-NOTES-Build28.md)

A five-minute, confirmable control supplements the shorter TV and conversation tests. Early candidates and end-of-segment confirmations are counted separately.

## v0.27 · Build 27 · Internal testing

[Release notes in German](RELEASE-NOTES-Build27.md)

An early candidate is checked again after a pause marks the end of the speech segment. The developer view marks the active phrase and the comparison profile separately.

## v0.26 · Build 26 · Internal testing

[Release notes in German](RELEASE-NOTES-Build26.md)

A shared microphone stream compares two segment strategies. The experiment checks whether continuing after an oversized window can recover a later match.

## v0.25 · Build 25 · Internal testing

[Release notes in German](RELEASE-NOTES-Build25.md)

Users mark whether they said the phrase once or did not say it. Candidate counts and timing are recorded separately from that confirmation.

## v0.24 · Build 24 · Internal testing

[Release notes in German](RELEASE-NOTES-Build24.md)

The local diagnostic mode compares incoming segments with existing references at a test threshold of 0.36 after edge trimming. The diagnostic trial does not open a chat.

## v0.23 · Build 23 · Internal testing

[Release notes in German](RELEASE-NOTES-Build23.md)

Standard and edge-trimmed processing receive the same segments. Five thresholds are compared, and the app adds a confirmed control without the wake phrase.

## v0.22 · Build 22 · Internal testing

[Release notes in German](RELEASE-NOTES-Build22.md)

Each training reference is compared against the other four. Separately confirmed recordings help distinguish the effects of edge trimming and threshold changes.

## v0.21 · Build 21 · Internal testing

[Release notes in German](RELEASE-NOTES-Build21.md)

This private build examines validation and detection for the active “Hey Chatty” profile. Installation and package identity were checked on the Fold.

## v0.20 · Build 20 · Internal testing

[Release notes in German](RELEASE-NOTES-Build20.md)

The developer menu compares the regular app launch with a voice link and logs fallbacks. Regular wake-phrase activation still uses the existing link. The OsmAnd prototype runs separately on a computer.

## v0.19 · Build 19 · Internal testing

[Release notes in German](RELEASE-NOTES-Build19.md)

The home header, permission indicators and arrangement of voice functions were revised for device testing. The manual Chatty comparison moved to developer mode. In-car diagnostics and conditional media resumption remain available.

## v0.18 · Build 18 · 29.12.2026 · Internal testing

[Release notes in German](RELEASE-NOTES-Build18.md)

The home screen and help have been reorganized. You can listen to, replace or delete each of five local wake-phrase training recordings. Three separate recordings are used for validation. Separate profiles let you compare phrases. The update was confirmed on the test device. Functional acceptance and testing in background noise are still in progress.

## v0.17 · Build 17 · Internal testing

[Release notes in German](RELEASE-NOTES-Build18.md)

Home, settings, diagnostics and the test center are separate. Media status is visible. When resuming playback is offered, the user starts it with a button press.

## v0.16 · Internal testing

[Release notes in German](RELEASE-NOTES-Build18.md)

The prototype compares behavior while media is playing and tests resuming playback with a button press.

## v0.14–v0.15 · Internal testing

[Release notes in German](RELEASE-NOTES-Build18.md)

Testing expanded to Bluetooth audio routing and audio handoff. An in-app checklist guides in-car testing.

## v0.8–v0.13 · Internal testing

[Release notes in German](RELEASE-NOTES-Build18.md)

Early prototypes tested voice start on an already unlocked device, local wake-phrase activation with an audible cue, and microphone input during continuous operation.
