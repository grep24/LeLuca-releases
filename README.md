# LeLuca — Releases

LeLuca is a native macOS meeting recorder with live captions and AI minutes. It records your microphone and the meeting app's sound, shows live captions and translation while you meet, transcribes locally with Whisper, and has Apple Intelligence write the minutes on your Mac.

**Get LeLuca 2.0 on the [Mac App Store](https://apps.apple.com/app/id6790092100).** Older direct-download DMGs are on [Releases](https://github.com/grep24/LeLuca-releases/releases).

![LeLuca live captions and live notes](images/live-en.png)

## What's in 2.0

- **Live captions** from Apple's on-device speech recognition; the caption language follows the meeting when it switches between Chinese and English.
- **Live translation** of each line by Apple Translation, on the Mac.
- **Live notes** during the call, updated about every 45 seconds by Apple Intelligence, each point linked to its moment.
- A **floating subtitle bar** and notes window, hidden from screen sharing.
- **System audio capture** of the meeting app plus your microphone, mixed into one recording.
- **Call detection** for Zoom, Tencent Meeting, Feishu/Lark, DingTalk, WeCom, Teams, Webex, and FaceTime: offers to record when a call starts, stops when it ends, and trims the silent tail.
- **Minutes and Q&A by Apple Intelligence** on the Mac, with templates and timestamp citations.
- **Speaker name suggestions** from self-introductions, with the line that shows each one.
- **Export** to Word (.docx), Markdown, plain text, PDF, SRT, and WebVTT.
- Optional **ChatGPT sign-in** (newest models) as an online backup, or your own OpenAI, Claude, or OpenRouter key.
- Import existing recording files.

## Direct-download notes

- Universal (Apple Silicon + Intel), Developer ID-signed, notarized and stapled.
- Requires macOS 26 or later. Apple Intelligence features need Apple silicon with Apple Intelligence turned on.
- Verify integrity with the attached `.sha256` file: `shasum -a 256 -c LeLuca-<version>-macOS-universal.dmg.sha256`

Source code lives in a private repository; this repo only hosts release artifacts.

## Privacy

Read the full [Privacy Policy](PRIVACY.md).

LeLuca is local-first and does not include advertising, analytics, or tracking.

- Recording begins only after a user action and the required macOS permission (microphone, System Audio Recording).
- Transcription, live captions, translation, and on-device minutes run on the Mac. Original audio is never uploaded.
- Call detection reads only which meeting app is using the microphone, never its audio.
- Recordings, transcripts, summaries, and conversations are stored in the app's local container.
- If you choose a cloud AI service and allow it, only the transcript text needed for a summary or question is sent directly to that service (OpenAI, Anthropic, or OpenRouter), under its own terms and privacy policy.
- API keys and OAuth tokens are stored in the macOS Keychain.
- The direct-download edition's update checker makes an anonymous request to this GitHub releases repository.
- You can delete recordings in LeLuca and remove cloud credentials in Settings.

For privacy or support questions, open an issue in this repository.
