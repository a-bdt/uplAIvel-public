# uplAIvel v0.42 · Build 42

[Deutsche Versionshinweise](RELEASE-NOTES-Build42.md) · [Development changelog](CHANGELOG.md)

The home screen shows a charcoal wake-phrase tile with the three blue chevrons. The tile opens setup or arms an already validated profile. Privacy, About uplAIvel, Legal notice and Help & contact open directly from Home. Help & contact provides FAQs, an abdt contact and a way to report an accessibility barrier. In the internal test build, About opens Developer options.

## Fold verification

Twelve automated checks passed on the Fold running Android 17. They covered the new entry points, calibration status, microphone stop controls in the app and notification, and selected paths with keyboard navigation, 200 percent system text, a simulated 320 dp window and landscape orientation. The ten examined recording and profile files were byte-identical after the update and checks.

White labels on charcoal have a contrast ratio of 13.24 : 1. The light blue “AI” on charcoal reaches 6.44 : 1. End-to-end TalkBack testing and live acceptance of the ChatGPT voice handoff are pending. [WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [WCAG2ICT](https://www.w3.org/TR/wcag2ict/)

The offline replay on the Fold reproduced 39 of 40 wake-phrase detections and zero triggers in 45 controls. The decisions matched the prior Build 39 run. [Test method](RELEASE-NOTES-Build39-EN.md) · [FAQ for a lost phone](FAQ.md#what-happens-if-i-lose-my-phone)
