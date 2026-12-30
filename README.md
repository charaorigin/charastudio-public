# CharaStudio

[简体中文](#charastudio-查拉工作室) · [Download](https://github.com/charaorigin/charastudio-public/releases/latest) · [Website](https://charastudio.net/en) · [Changelog](CHANGELOG.md)

CharaStudio is a desktop app for creating characters and writing stories with AI. Start with a character or bring an existing manuscript, then adapt your chapters into comics, videos, or a playable visual novel.

## Four Core Features

| Character Creation | Story Creation |
| --- | --- |
| [![Character library with portraits, roles, and the New Character button](imgs/character-library.webp)](imgs/character-library.webp) | [![Chapter editor with a draft and the Story Agent side by side](imgs/chapter-editor.webp)](imgs/chapter-editor.webp) |
| Describe a character’s appearance, personality, and past. Generate portraits, map relationships, and chat with the character to try out dialogue. | Choose a setting and genre, outline the plot, and draft chapters with AI. Use the story canvas to see how characters and chapters connect. |

| Media Creation (Comics & Video) | Visual Novels |
| --- | --- |
| [![Comic storyboard with page thumbnails, a page preview, and image prompts](imgs/comic-storyboard.webp)](imgs/comic-storyboard.webp) | [![Visual novel editor showing the scene list, dialogue, and live preview](imgs/visual-novel.webp)](imgs/visual-novel.webp) |
| Import chapters from the story workspace and turn them into scripts and storyboards. Generate artwork for comic pages or create video clips shot by shot. | Generate scripts and storyboards for each chapter of a novel. Pair dialogue with character sprites, expressions, and backgrounds, then playtest the scene. |

Select a screenshot to open it at full size. **Visual novels require CharaStudio v1.4.4 or later.**

## Quick Start

1. [Download CharaStudio](https://github.com/charaorigin/charastudio-public/releases/latest) for Windows, macOS, or Linux.
2. In **Model Management**, enable a language model for writing and dialogue. Enable an image or video model if you plan to generate artwork or clips.
3. Open **Character** to create a profile and start a chat, or open **Story** to outline a chapter.
4. To adapt a chapter, open **Media** and choose comics or video. For a playable scene, open **Visual Novel** and import a TXT or Markdown file.

<details>
<summary>Character profiles, artwork, and chat settings</summary>

- **Profiles** — Record names, aliases, roles, traits, appearance, and backstory. Use tags to filter the library, track life events on a timeline, and link related characters.
- **AI assistance** — Ask the assistant to suggest motivations or fill in missing details. You can also write a profile in Markdown and parse it into structured fields.
- **Gallery** — Upload artwork or generate portraits, reference views, expressions, poses, and story moments. Choose an art style and aspect ratio, preview images, and set a cover.
- **Chat** — Switch between roleplay and narrative modes, keep separate conversations, and export chats or character cards. Adjust the model, generation parameters, and prompt template for each character.

</details>

<details>
<summary>Settings and technical architecture</summary>

- **Models** — Connect local or cloud language models through an OpenAI-compatible API, configure image and video models, or use ComfyUI workflows.
- **Preferences** — Switch between English, Simplified Chinese, Japanese, and Korean. Change the theme, export account data, and check for updates.
- **Desktop app** — CharaStudio uses Wails, Go, React, TypeScript, and SQLite. It uses Playwright for browser automation.
- **AI tools** — Agents can use tools, MCP, and skills. Track background tasks and review their progress in the app.

</details>

---

# CharaStudio 查拉工作室

[English](#charastudio) · [下载](https://github.com/charaorigin/charastudio-public/releases/latest) · [官网](https://charastudio.net/zh) · [更新日志](CHANGELOG_CN.md)

CharaStudio 是一款用 AI 辅助角色和故事创作的桌面应用。你可以从一个角色开始写故事，也可以导入已有的小说，把章节改编成漫画、视频或可试玩的视觉小说。

## 四大核心功能

| 角色创作 | 故事创作 |
| --- | --- |
| [![角色库中的角色卡、肖像和新建角色入口](imgs/character-library-zh.webp)](imgs/character-library-zh.webp) | [![故事大纲编辑器与右侧的 AI 写作助手](imgs/story-outline-zh.webp)](imgs/story-outline-zh.webp) |
| 描述角色的外貌、性格和经历，生成档案与肖像。与角色对话，看看回应是否符合人物设定。 | 选定题材和世界观，用 AI 辅助拟定大纲、撰写章节，在故事画布上梳理人物和情节。 |

| 媒体创作（漫画/视频） | 视觉小说 |
| --- | --- |
| [![漫画工作台中的分镜页列表、画面预览和生图提示词](imgs/comic-storyboard.webp)](imgs/comic-storyboard.webp) | [![视觉小说编辑器中的章节与场景列表、对白和场景预览](imgs/visual-novel.webp)](imgs/visual-novel.webp) |
| 从故事工作台导入章节，改编成剧本和分镜。逐页生成漫画画面，或按镜头生成视频片段。 | 导入小说，按章节生成剧本和分镜。为对白搭配角色立绘、表情和场景背景，随时试玩。 |

点击截图可查看大图。**视觉小说功能需要 CharaStudio v1.4.4 或更高版本。**

## 快速开始

1. [下载 CharaStudio](https://github.com/charaorigin/charastudio-public/releases/latest)，选择适用于 Windows、macOS 或 Linux 的版本。
2. 在**模型管理**中启用语言模型，用于写作和对话。如需生成画面或视频片段，再启用对应的生图或视频模型。
3. 进入**角色**创建角色档案并开始对话，或进入**故事**为第一章拟定大纲。
4. 改编章节时，进入**媒体**选择漫画或视频。想制作可试玩的场景，可以进入**视觉小说**导入 TXT 或 Markdown 格式的小说。

<details>
<summary>角色档案、图库与对话设置</summary>

- **角色档案** — 记录姓名、别名、定位、性格、外貌和背景故事。用标签筛选角色，在时间线上记录重要经历，并关联其他角色。
- **AI 辅助创作** — 请助手补充人物动机和设定细节，也可以用 Markdown 编写角色描述，再解析为结构化字段。
- **角色图库** — 上传图片，或生成肖像、多视图、表情、动作和故事插图。可选择画风与宽高比，预览图片并设置封面。
- **角色对话** — 切换角色扮演和故事叙事模式，管理多组会话，导出对话或角色卡。可调整模型、生成参数和提示词模板。

</details>

<details>
<summary>系统设置与技术架构</summary>

- **模型管理** — 通过 OpenAI 兼容接口连接本地或云端语言模型，配置生图和视频模型，或使用 ComfyUI 工作流。
- **偏好设置** — 支持简体中文、英语、日语和韩语，可切换主题、导出账号数据和检查更新。
- **桌面应用** — 使用 Wails、Go、React、TypeScript 和 SQLite，浏览器自动化使用 Playwright。
- **AI 工具** — 智能体可调用工具、MCP 和技能。你可以在应用中查看后台任务及其进度。

</details>
