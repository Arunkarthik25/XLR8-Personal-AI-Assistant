XLR8 — Personal AI Assistant 🚀

V1.0.0 Beta | Windows 11 | Python | Gemini Live

XLR8 is a customised personal desktop AI assistant based on JARVIS-1121, which builds upon Mark-LVII by FatihMakes, with WhatsApp Desktop automation and Away Mode enhancements by AK.

XLR8 includes personalised assistant branding and startup messaging while retaining the original project's functionality and attribution.

📸 Project Screenshots

XLR8 Dashboard

"XLR8 Dashboard" (screenshots/xlr8-dashboard.png)

AI Communication

"XLR8 Communication" (screenshots/xlr8-communication.png)

Application Control

"XLR8 Application Control" (screenshots/xlr8-app-control.png)

✨ Features

- Real-time AI voice interaction and futuristic desktop HUD.
- Voice-controlled WhatsApp text messaging to saved contacts, explicit phone numbers or a configured self-chat.
- English and Tamil message input, contact verification and draft previews.
- Incoming Windows WhatsApp notification monitoring and optional voice alerts.
- Opt-in global Away Mode with a fixed automatic reply, three-hour per-contact cooldown and duplicate-reply protection.
- Return report with reply outcomes and an explicit Away Mode OFF control.
- Guarded message sending, bounded input retries and long-message typing improvements.

🛠️ Technologies Used

- Python 3.12
- Gemini Live
- Windows 11
- WhatsApp Desktop
- Windows UI Accessibility
- Python automation libraries

⚙️ Requirements

- Windows 11 with WhatsApp Desktop installed and signed in.
- Python 3.12 recommended (development tested with Python 3.12).
- Microphone, speakers, internet access and a Gemini API key for the Gemini Live engine.
- Windows notification access permission for incoming notification monitoring.

📥 Installation (PowerShell)

1. Clone the repository

git clone https://github.com/Arunkarthik25/XLR8-Personal-AI-Assistant-.git

2. Open the project folder

cd XLR8-Personal-AI-Assistant-

3. Create a virtual environment

py -3.12 -m venv .venv

4. Run setup

& .\.venv\Scripts\python.exe setup.py

5. Start XLR8

& .\.venv\Scripts\python.exe main.py

Use your own API key in the application's setup/settings screen. Keep private configuration local.

Enable Windows and WhatsApp notifications before enabling monitoring. Use the local self-chat configuration before trying self-message commands.

Note: Use Python 3.12, not an untested newer interpreter. The Windows WhatsApp dependencies are included in requirements.txt. These installation steps are based on the development environment; a clean-clone installation of this beta still needs verification.

🎙️ Example Voice Commands

Command| Purpose
Send a WhatsApp message to [contact name] saying hello| Explicit text message
Draft a WhatsApp message to [contact name] saying hello| Preview without sending
Enable WhatsApp notification monitoring| Start monitoring new notifications
Enable WhatsApp notification voice alerts| Announce incoming notifications
Turn on Away Mode| Request opt-in automatic replies; confirm on screen
I'm back. Turn off Away Mode and give me a report| Stop automatic replies and request a report

Use an unambiguous, saved private chat for initial tests. Do not use this beta for unattended critical messaging.

🛡️ Safety and Known Limitations

- Monitoring and Away Mode are opt-in. Away Mode uses a fixed template in this release, not generated AI replies.
- The current template contains the developer's name (AK); customise it locally before personal use.
- Recipient matching uses visible chat and notification information, not independently authenticated account identity. Duplicate names, groups and WhatsApp UI changes may cause ambiguity or skipped sends.
- Send invocation is not proof of delivery. Check WhatsApp directly. Uncertain sends are not automatically retried.
- WhatsApp Desktop automation depends on Windows UI Accessibility and may temporarily focus the WhatsApp window. Test with consenting contacts first.
- Gemini Live can disconnect and reconnect. Continuous operation and clean installation need further release testing.
- Keep API keys, personal memory, session data, logs and backups out of Git. Review remote dashboard security before exposing it to a network; never expose the default local HTTP dashboard to the public internet.
- Cloud AI requests are subject to the configured provider's data handling and usage terms.

💻 Development

The WhatsApp additions are primarily in "core/whatsapp_*.py" and "plugins/whatsapp_*.py", with related accessibility helpers and regression tests in "tests/".

Planned Future Improvements

- Dedicated WhatsApp settings UI.
- Further stability testing.
- Contextual replies.
- Additional integrations.

These are planned improvements, not completed features.

👨‍💻 Credits and Licensing

- Original project: FatihMakes / Mark-LVII, copyright (c) 2026 FatihMakes.
- WhatsApp enhancements and integration: AK, copyright (c) 2026 for portions owned by AK.
- XLR8 branding and personal customisations: Arun Karthik.
- LICENSE: Original CC BY-NC 4.0 terms. The combined upstream-derived application is not licensed for commercial use under those terms.
- LICENSE-AK-MIT: MIT License for independently authored portions AK owns and has the right to license.
- NOTICE.md: Attribution and scope of the licences. Third-party components remain subject to their own terms. See "THIRD_PARTY_NOTICES.md".

This is an independent modified distribution, not an official WhatsApp, Meta or Google product. A full third-party code and asset licence audit and security review are required before public release.

---

XLR8 — Your Personal AI Assistant. 🚀