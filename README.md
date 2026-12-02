# OrdCat 🐈‍⬛ — built from zero with an AI agent

**OrdCat** is a small black cat that lives on the right edge of your Mac screen. It peeks out, follows your mouse with its amber eyes, pricks up its ears when you select or copy text, and answers in a chat bubble. It can look at the page you are on, remember things on your Mac, point at the exact spot on screen it is talking about, look at images, take dictation and read answers aloud. Native Swift / AppKit, low power, no polling while idle.

Website: **[ordcat.de](https://ordcat.de)** · 中文说明: [README.zh-CN.md](README.zh-CN.md)

This repo is the story of how it was made. Lang (the owner) built OrdCat by talking to an AI agent, Hark: Lang described what the cat should do, sent screenshots of what was wrong, and Hark wrote the code, built and released it, and explained every step. The public part of that conversation is here, day by day, in Chinese (original) and English.

## What is inside

| Folder | What it is |
|---|---|
| [`app/`](app) | **OrdCat Lite** source code: the macOS app, bring your own model API (BYOK / BYOM). Build notes: [app/README.md](app/README.md) |
| [`record/zh/`](record/zh/README.md) | The full public interaction record in Chinese (original), one file per day |
| [`record/en/`](record/en/README.md) | The same record in English |
| [`video/`](video) | Early demo videos made during the conversation |
| [`brand/`](brand) | The OrdCat logo (the cat's amber eyes) |

## How it was built

- **Day 1 (2026-11-13):** Lang described the idea: a low-power AI companion cat that sits in the Dynamic Island area and the desktop corner. Hark made a short demo video, then a PRD, then — on the same day — compiled **OrdCat v0.1** as a universal Mac app. Lang installed it, plugged in a Groq key and started sending screenshots of what to change.
- **The loop:** Lang tests on a real Mac → sends a screenshot and one line ("the highlight ring is sometimes in the wrong place") → Hark finds the cause, fixes it, pushes, GitHub Actions builds and publishes a release → the cat updates itself in the app. Dozens of versions went out this way, often several in one evening.
- **What got built:** the peeking cat with eye tracking, the chat bubble and full chat window (history, categories, projects), page sharing and desktop perception through the macOS Accessibility API and OCR, on-device memory, on-screen highlights for "where is it", in-app auto update, a rewritten settings window, dark / light mode and Chinese / English, the logo and the website.
- **Lite (2026-12-01):** the public app became **OrdCat Lite** — only your own model API (any OpenAI-compatible endpoint, or local Ollama / LM Studio), no account, no servers. That is the source in [`app/`](app).
- The commits from September and October are earlier groundwork in the same repo before the conversation record starts.

## Numbers (public record)

| | |
|---|---|
| Time span | 2026-09-12 → 2026-12-01 (81 days), conversation from 2026-11-13 |
| Days with activity in this record | 16 |
| Messages | 142 (Lang 54, Hark 88) |
| Public repo commits listed | 84 |
| Screenshots and videos in the record | 9 screenshots + 2 demo videos |

Code by the agent, decisions, testing and taste by Lang.

## How to read the record

1. Start at [record/en/README.md](record/en/README.md) (or [中文](record/zh/README.md)): a table with one row per day.
2. Open a day: messages are in time order (UTC+8), 🧑 Lang and 🐈‍⬛ Hark, with the screenshots Lang sent shown inline, followed by that day's commits.
3. Want it all at once? [record/en/VibeCoding.md](record/en/VibeCoding.md) has every day in one file.

The English record is a machine translation of the Chinese original (labels and product names fixed by hand; code and commands unchanged). Emails, real names, local paths and keys were replaced with placeholders such as `[email]` and `[redacted]`.

## The full version

OrdCat also has a full commercial version with more features. It is developed separately and is **closed source**; its code and development conversation are not part of this repo. This repo only contains the general build story and the Lite version.

## License

**Source-available, non-commercial — not open source.**

- Code (`app/` and scripts): [PolyForm Noncommercial License 1.0.0](LICENSE)
- Record, text, screenshots, videos and images: [CC BY-NC 4.0](LICENSE-CONTENT)

You may read, learn from, modify and use it for personal and other noncommercial purposes. Commercial use is not allowed. The OrdCat name and logo are not for use as your own product's brand.
