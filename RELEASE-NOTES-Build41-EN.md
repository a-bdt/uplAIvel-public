# uplAIvel v0.41 · Build 41

[Deutsche Versionshinweise](RELEASE-NOTES-Build41.md) · [Development changelog](CHANGELOG.md)

The local comparison places the microphone stop button directly below the countdown. On the Galaxy Fold, both the in-app button and the Android notification action stopped the foreground microphone service.

Eleven automated device checks passed on the Fold running Android 17. The checks covered the home screen, menu and selected documents, with keyboard checks, 200 percent system text size, a simulated 320 dp window and landscape orientation included in the test scope. The ten examined recording and profile files were byte-identical after the update and checks. End-to-end tests with TalkBack and alternative input methods are pending.

The ZIPA detection core is unchanged from Build 39. An offline run after that installation reproduced 39 detections in 40 wake-phrase samples and zero triggers in 45 controls. Live wake-word and ChatGPT Voice handoff acceptance are pending. [Build 39 test method](RELEASE-NOTES-Build39-EN.md)

[WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [WCAG2ICT](https://www.w3.org/TR/wcag2ict/)
