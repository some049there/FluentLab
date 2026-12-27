# FluentLab

A single-file English practice app for job interviews, workplace conversations, and research discussions. The interface is in Chinese, with English, Chinese, and Japanese study materials.

## Get started

1. Download [FluentLab.html](./FluentLab.html) using GitHub’s **Download raw file** button.
2. Open the downloaded file in a browser with an English speech synthesis voice.
3. Choose **今日学习** for the daily lesson or **课程库** to pick a topic.

No installation, build step, or API key is required.

## Daily practice

The ten built-in lessons rotate on Tokyo time. Seven focus on interviews and workplace communication, and three cover research English.

- Listen to an original practice dialogue, switch transcript languages, or loop a line for shadowing. The browser synthesizes the dialogue using the Web Speech API.
- Read a short companion article and save expressions for spaced review.
- Try the 60-second speaking prompt and write down your answer.
- Select **完成打卡** to create a journal entry with examples and space for your own notes.

**延伸播客** links to external episodes from BBC Learning English and Data Skeptic. Original recordings play on the linked platforms. The app includes listening guides, not copies of the recordings.

## Import lessons and back up progress

To add a lesson from a separate ChatGPT daily message, copy the entire block beginning with `FL1|` and paste it into **导入今日课**. The repository does not run the scheduled task.

The app stores notes, bookmarks, imported lessons, and progress in browser local storage. GitHub does not sync this data. Export a JSON backup in **学习设置** before moving the file, switching browsers, or clearing browser data. Individual journal entries can also be exported as Markdown.
