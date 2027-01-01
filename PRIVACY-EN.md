# Privacy in the private Android test

Technical overview of internal test build v0.38. A complete privacy policy is in preparation.

| Feature | Processing |
| --- | --- |
| Voice calibration | After you listen to and confirm recordings, up to five original recordings per profile are saved in private app storage. You can listen to, replace or delete them individually. They are excluded from app backups. |
| Validation and routine detection | Short audio buffers and acoustic features are processed locally in memory. Validation recordings, discarded samples and routine microphone buffers are not archived as audio. |
| Developer test series | A recording is kept as a test sample only when you explicitly save it. The two test series are stored separately in private on-device storage, excluded from app backups. You can listen to or delete saved samples individually. Offline evaluation of saved samples does not turn on the microphone. |
| Media | Optional Android notification access is used for media sessions. Android grants broad access with this permission. The current implementation does not read message contents. |
| Voice conversation | Once the app hands over to ChatGPT, ChatGPT processes the conversation audio. Stopping the microphone in uplAIvel does not end an existing conversation in ChatGPT. End it in ChatGPT. |

This private Android test build does not request its own internet permission.

[Datenschutz](PRIVACY-DE.md) · [Project overview](README.md)
