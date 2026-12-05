# OrdCat 🐈‍⬛ — built from scratch with an AI agent

**OrdCat** is a little black cat that lives on the right edge of your Mac screen. It peeks out, its amber eyes follow your mouse, its ears perk up when you select or copy text, and it answers you in a chat bubble. It can see the page you're looking at, remember things on your Mac, circle the spot on screen it's talking about, and it can look at images, take dictation and read aloud. Native Swift / AppKit, low power, no polling when idle.

Website: **[ordcat.de](https://ordcat.de)** · 中文说明: [README.zh-CN.md](README.zh-CN.md)

▶️ **Demo:** [Watch the OrdCat Lite demo](video/OrdCat_Lite_demo_en.mp4)

This repo records how it was made. Lang (the author) built OrdCat by talking to an AI agent, Hark: Lang said what the cat should do and sent screenshots of what was wrong, and Hark wrote the code, built and released it, and explained every step. The parts of that conversation that can be made public are here, day by day, in the original Chinese and in English.

## What's inside

| Folder | Contents |
|---|---|
| [`app/`](app) | **OrdCat Lite** source code: the macOS app, using only your own model API. Build notes: [app/README.md](app/README.md) |
| [`record/zh/`](record/zh/README.md) | The public conversation record (original Chinese), one file per day |
| [`record/en/`](record/en/README.md) | The same record in English |
| [`video/`](video) | Early demo videos made during the conversation, plus the OrdCat Lite demo |
| [`brand/`](brand) | The OrdCat logo (the cat's amber eyes) |

## How it was built

- **Day 1 (2026-11-13):** Lang pitched the idea: a low-power AI companion cat that curls up in the Dynamic Island and the corner of the desktop. Hark made a demo video first, then wrote up the PRD, and the same day built **OrdCat v0.1** as a universal Mac installer. Lang installed it, entered a Groq key and started sending screenshots with changes.
- **The loop:** Lang tests on a real Mac → sends a screenshot and one line (like "the highlight ring is sometimes in the wrong place") → Hark finds the cause, fixes it and pushes; GitHub Actions builds and publishes a release → the cat updates itself inside the app. Dozens of versions shipped this way, often several in one evening.
- **What got built:** the peeking cat whose eyes follow the mouse, the chat bubble and a full chat window (history, categories, projects), page sharing and desktop perception via the macOS Accessibility API and OCR, on-device memory, on-screen circling for "Where is it", in-app auto-update, a rewritten Settings window, dark/light mode and Chinese/English, the logo and the website.
- **Lite (2026-12-01):** the public app became **OrdCat Lite**: it uses only your own model API (any OpenAI-compatible endpoint, or local Ollama / LM Studio), with no account and no server connection. That's the code in [`app/`](app).

## Numbers (public record)

| | |
|---|---|
| Time span | 2026-11-13 → 2026-12-01 (19 days) |
| Days with entries in the record | 9 |
| Messages | 251 (Lang 84, Hark 167) |
| Public repo commits | 33 |
| Screenshots and videos in the record | 15 screenshots + 2 demo videos |

The code was written by the AI agent; the decisions, testing and taste came from Lang.

## How to read the record

1. Start at [record/en/README.md](record/en/README.md) (or [中文](record/zh/README.md)): one row per day.
2. Open a day: messages are in time order, 🧑 Lang and 🐈‍⬛ Hark, with the screenshots Lang sent shown inside the messages, followed by that day's commits.
3. Want it all at once? [record/en/VibeCoding.md](record/en/VibeCoding.md) puts every day in one file.

English translation of the original Chinese conversation. Emails, real names, local paths and keys were replaced with placeholders such as `[email]` and `[redacted]`. A `[…]` inside a message marks sentences about the full version that were cut.

## The full version

OrdCat also has a full commercial version with more features. It is developed separately and its **source is not public**; neither its code nor its development conversation is in this repo. This repo only contains the general build process and the Lite version.

## License

**Source-available, non-commercial — not open source.**

- Code (`app/` and scripts): [PolyForm Noncommercial License 1.0.0](LICENSE)
- Record, text, screenshots, videos and images: [CC BY-NC 4.0](LICENSE-CONTENT)

You may read, study and modify it, and use it for personal and other non-commercial purposes; commercial use is not allowed. The OrdCat name and logo may not be used as branding for your own product.
