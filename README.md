# FluentLab

A single-file English study app with a Chinese interface. The ten built-in lessons cover four interviews, three workplace situations, and three research discussions. Dialogues and companion readings include English, Chinese, and Japanese.

## 版本更新 · Changelog

| 版本 | 发布时间（东京） | 主要变化 |
| --- | --- | --- |
| [V2.1](./CHANGELOG.md#v21) | 2026-12-28 01:38 | 修正误选特效声，新增角色音色选择、问答试听和换人停顿 |
| [V2.0](./CHANGELOG.md#v20) | 2026-12-27 23:43 | 新增 Practice Lab、录音与反馈、逐句点读、长文查词和 FL2 日课归档 |
| [V1.0](./CHANGELOG.md#v10) | 2026-12-27 19:13 | 首版上线，提供三语课程、口语挑战、间隔复习和打卡笔记 |

[查看完整更新记录与历史版本](./CHANGELOG.md)

## Start a session

1. Download [FluentLab.html](./FluentLab.html) with GitHub’s **Download raw file** button. Open the saved file in a current desktop browser. GitHub’s source viewer cannot run the app.
2. Choose a 10, 40, or 75 minute plan. Open **课程库 → 自由练习** for the built-in lessons. These topics never become overdue.
3. Use the main play button for continuous dialogue. Open **三语文稿** and click an English sentence to play it once. Use the speaker icon for the whole turn. Choose **对话声音** to preview the first exchange or change the voices for A and B. Browser voices vary by device.
4. Select **完成打卡** to start a journal entry. Revisit saved expressions in **学习库**.

No build step or API key is required for the core app.

## Daily lessons and reading

**导入今日课** accepts a copied FL2 block or a text file from a separate ChatGPT conversation. Legacy FL1 blocks are supported. The schedule lives in the user's ChatGPT account. This repository does not send notifications or automatically sync lessons. Dates follow Tokyo time.

Each built-in lesson has an original case reading of over 500 English words and a link to an external article. Use **导入正文** for material you have permission to use, up to 3,000 words. Select English text to look it up. Save it explicitly to add it to review. Translation options depend on the built-in vocabulary, browser support, and manually copied requests.

The podcast section offers direct audio where available, embedded players for supported links, links to original sources, and local audio playback. Availability depends on the publisher, network, browser, and region. The guides summarize the episodes. The original dialogues are separate exercises.

## Practice Lab

Review the prompt, answer in Chinese, import feedback, answer in English, then import the second review and sample answers. Use text or a microphone. Copy each review request to ChatGPT and paste its FLR reply back into the corresponding step. For voice feedback, attach the original recording to a chat that supports audio analysis. Text alone cannot establish pronunciation, pauses, or intonation.

## Local data and upgrades

Before switching files or browsers, export a JSON backup from **学习设置**. Import it on the new installation if needed. Restore replaces the current text records. Download audio takes separately. Browser storage is local to your browser profile and origin, and file handling can vary by browser. The app does not upload your recordings to GitHub or send them automatically to ChatGPT.

## Optional Google Cloud speech

The default uses your device's speech interface. To try Chirp 3 HD on macOS, open **学习设置 → 可选 · Google Cloud Chirp 3 HD** and save the helper beside FluentLab.html. Use Python 3.9 or later, the Google Cloud CLI and your own project with billing and the Cloud Text-to-Speech API enabled. In that folder run

```sh
gcloud auth application-default login
python3 fluentlab_voice.py
```

Enter your project ID locally and enable cloud synthesis in the page served on 127.0.0.1. This page has separate browser storage. Use Ctrl+C to stop the helper. Keep credentials and study backups private.

Cloud mode sends the text selected for synthesis to Google. The helper caches audio in ~/.fluentlab-voice and stops new requests above 900,000 locally counted characters per month. This counter cannot enforce an account-wide spending limit. Check [Google Cloud pricing](https://cloud.google.com/text-to-speech/pricing) before enabling it.
