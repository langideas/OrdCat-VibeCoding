# OrdCat 🐈‍⬛ —— 和 AI 助手一起从零做出来

**OrdCat** 是一只住在 Mac 屏幕右侧边的小黑猫。它会探头、琥珀色的眼睛跟着鼠标转，你选中或复制文字时会竖起耳朵，在聊天气泡里回答你。它能看你正在看的页面、在你的 Mac 上记住事情、把它说的位置在屏幕上圈出来，还能看图、听写和朗读。原生 Swift / AppKit，低能耗，空闲时不轮询。

官网：**[ordcat.de](https://ordcat.de)** · English: [README.md](README.md)

▶️ **演示：**[看 OrdCat Lite 演示视频](video/OrdCat_Lite_demo_zh.mp4)

这个仓库记录了它是怎么做出来的。Lang（作者）和 AI 助手 Hark 对话来做 OrdCat：Lang 说小猫该做什么、截图告诉它哪里不对，Hark 写代码、编译发布、解释每一步。这段对话里可以公开的部分都按天放在这里，有中文原文和英文版。

## 里面有什么

| 文件夹 | 内容 |
|---|---|
| [`app/`](app) | **OrdCat Lite** 源代码：macOS App，只用你自己的模型 API。编译说明：[app/README.md](app/README.md) |
| [`record/zh/`](record/zh/README.md) | 公开的沟通记录（中文原文），每天一个文件 |
| [`record/en/`](record/en/README.md) | 同一份记录的英文版 |
| [`video/`](video) | 对话里做的早期演示视频，以及 OrdCat Lite 演示 |
| [`brand/`](brand) | OrdCat 的 logo（小猫的琥珀色眼睛） |

## 怎么做出来的

- **第一天（2026-11-13）：** Lang 讲了想法：一只窝在灵动岛和桌面角落、低能耗的 AI 陪伴小猫。Hark 先做了演示视频，再排了 PRD，同一天就把 **OrdCat v0.1** 编译成了 Mac 通用版安装包。Lang 装上、填了 Groq 的 Key，开始截图提修改。
- **循环：** Lang 在真机上测 → 发一张截图和一句话（比如「重点光圈有时位置不对」）→ Hark 找原因、修好、推送，GitHub Actions 编译并发布 → 小猫在 App 里自己更新。几十个版本就是这样发出来的，常常一个晚上好几个。
- **做出来的东西：** 会探头、眼睛跟鼠标的小猫，聊天气泡和完整聊天窗口（对话记录、分类、项目），通过 macOS 辅助功能和 OCR 实现的分享页面和桌面感知，本机记忆，「在哪」的屏幕圈注，应用内自动更新，重写的设置窗口，深浅色和中英文，logo 和官网。
- **Lite 版（2026-12-01）：** 公开的 App 变成了 **OrdCat Lite**：只用你自己的模型 API（任何 OpenAI 兼容接口，或本地 Ollama / LM Studio），不需要账号，不连服务器。就是 [`app/`](app) 里的代码。

## 数字（公开记录）

| | |
|---|---|
| 时间 | 2026-11-13 → 2026-12-01（19 天） |
| 记录里有内容的天数 | 9 |
| 消息 | 251 条（Lang 84，Hark 167） |
| 公开仓库提交 | 33 次 |
| 记录里的截图和视频 | 15 张截图 + 2 个演示视频 |

代码由 AI 助手写，决定、测试和审美来自 Lang。

## 怎么看记录

1. 从 [record/zh/README.md](record/zh/README.md)（或 [English](record/en/README.md)）开始：每天一行。
2. 点开某一天：消息按时间排列，🧑 Lang 和 🐈‍⬛ Hark，Lang 发的截图显示在消息里，后面是当天的代码提交。
3. 想一次看完：[record/zh/VibeCoding.md](record/zh/VibeCoding.md) 把所有天合在一个文件里。

英文版是中文原文对话的英文翻译（代码和命令不变）。邮箱、真实姓名、本机路径和密钥都换成了 `[email]`、`[redacted]` 这样的占位符。消息里的 `[…]` 表示删去了和完整版有关的句子。

## 完整版

OrdCat 还有功能更多的完整商业版，单独开发，**不公开源码**，它的代码和开发对话都不在这个仓库里。这里只有通用的开发过程和 Lite 版。

## 许可

**源码公开、不可商用（source-available, non-commercial），不是开源。**

- 代码（`app/` 和脚本）：[PolyForm Noncommercial License 1.0.0](LICENSE)
- 记录、文字、截图、视频和图片：[CC BY-NC 4.0](LICENSE-CONTENT)

可以阅读、学习、修改，用于个人和其他非商业用途；不允许商业使用。OrdCat 的名字和 logo 不能当作你自己产品的品牌。
