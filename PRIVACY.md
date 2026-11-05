# LeLuca Privacy Policy

Effective date: November 5, 2026

LeLuca is a local-first meeting recording, transcription, and notes app. LeLuca
does not operate a developer-controlled server and does not include advertising,
analytics, or tracking.

## Data stored on your device

Recordings, transcripts, summaries, speaker labels, and meeting conversations
are stored in LeLuca's local app container. API keys and OAuth credentials are
stored in the system Keychain. You can delete meetings in LeLuca and remove
cloud credentials in Settings.

## Recording and transcription

LeLuca accesses the microphone only after you start a recording. If you choose
to record system audio, macOS asks for System Audio Recording permission;
LeLuca uses it only to record the sound of the meeting while a recording runs.
Speech transcription (Whisper), live captions (Apple speech recognition), live
translation (Apple Translation), and live notes (Apple Intelligence) run on
your device. The AI notes layer does not upload your original audio.

## Meeting call detection

To offer recording when a call starts and to stop it when the call ends,
LeLuca checks which meeting apps (for example Zoom, Tencent Meeting, Feishu,
or Teams) are currently using the microphone. It reads only the app's
identifier from macOS, never that app's audio, and keeps nothing. You can turn
this off in Settings.

## Optional cloud AI services

By default, minutes and answers are written by Apple Intelligence on your
device. You may also choose ChatGPT, the OpenAI API, the Anthropic API, or
OpenRouter, or use ChatGPT as a backup when Apple Intelligence cannot finish.
These services are not offered in the China mainland App Store. Each cloud provider requires your
permission before LeLuca sends transcript text.

When you request a cloud summary or ask a question, LeLuca sends only the
transcript text, instructions, and conversation context needed to complete that
request directly to the provider you selected. The provider processes that data
under its own terms and privacy policy:

- OpenAI: https://openai.com/policies/privacy-policy/
- Anthropic: https://www.anthropic.com/legal/privacy
- OpenRouter: https://openrouter.ai/privacy

LeLuca's developer does not receive your recordings, transcripts, prompts,
credentials, or provider responses.

## Update checks

The direct-download edition may make an anonymous request to GitHub Releases to
check for a newer LeLuca version. The Mac App Store edition relies on the App
Store for updates and does not perform this check.

## Contact

For privacy questions, open an issue at:
https://github.com/grep24/LeLuca-releases/issues

---

# LeLuca 隐私政策

生效日期：2026 年 11 月 5 日

LeLuca 是一款以本地处理为优先的会议录音、语音转写与会议笔记 App。LeLuca
不使用开发者自建服务器，也不包含广告、分析 SDK 或用户追踪。

## 保存在设备上的数据

录音、逐字稿、摘要、说话人标注和会议问答保存在 LeLuca 的本地 App
容器中。API Key 与 OAuth 凭据保存在系统 Keychain。您可以在 LeLuca
中删除会议，也可以在“设置”中移除云端服务凭据。

## 录音与转写

仅当您主动开始录音时，LeLuca 才会访问麦克风。如果您选择录制系统声音，
macOS 会请求“系统音频录制”权限；LeLuca 仅在录音进行时用它录下会议的声音。
语音转写（Whisper）、实时字幕（Apple 语音识别）、实时翻译（Apple 翻译）和
实时纪要（Apple Intelligence）都在您的设备上完成。AI 会议纪要层不会上传
原始音频。

## 会议通话检测

为了在通话开始时提醒录音、在通话结束时停止录制，LeLuca 会检查哪些会议
App（例如 Zoom、腾讯会议、飞书或 Teams）正在使用麦克风。它只从 macOS
读取 App 的标识，从不读取该 App 的音频，也不保存任何记录。您可以在“设置”
中关闭此功能。

## 可选的云端 AI 服务

纪要与问答默认由 Apple Intelligence 在您的设备上完成。您也可以选择
ChatGPT、OpenAI API、Anthropic API 或 OpenRouter，或在 Apple Intelligence
无法完成时使用 ChatGPT 作为备用。中国大陆 App Store 不提供这些服务。每个云端服务都需要先取得您的
明确许可，LeLuca 才会发送逐字稿文本。

当您请求云端摘要或针对会议提问时，LeLuca 只会把完成该请求所需的逐字稿
文本、指令和对话上下文，直接发送给您选择的服务方。相关数据将依据该服务方
自己的条款与隐私政策处理：

- OpenAI：https://openai.com/policies/privacy-policy/
- Anthropic：https://www.anthropic.com/legal/privacy
- OpenRouter：https://openrouter.ai/privacy

LeLuca 的开发者不会收到您的录音、逐字稿、提示词、凭据或服务方返回内容。

## 更新检查

官网直接下载版可能会向 GitHub Releases 发起匿名请求，以检查 LeLuca
新版本。Mac App Store 版由 App Store 管理更新，不会执行此项检查。

## 联系方式

如有隐私问题，请在以下地址提交 Issue：
https://github.com/grep24/LeLuca-releases/issues
