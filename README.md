# 极简掌控者 Chat Pro V3

> 一个单文件、零后端、完全本地掌控的 AI 聊天客户端。

[![GitHub Pages](https://img.shields.io/badge/Try%20it-GitHub%20Pages-blue)](https://github.com/CanYellow/AiChatHtml/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)]()

**极简掌控者 Chat Pro V3** 是一款基于单文件 HTML 的极简 AI 对话客户端。所有数据（API Key、聊天记录、角色配置）均保存在浏览器本地，无需账号、无需后端、无需构建工具。

---

## ✨ 为什么选它

| 优势 | 说明 |
|---|---|
| **绝对掌控** | 精确控制每次对话携带的上下文，告别无效历史。 |
| **本地优先** | 数据仅存浏览器，不上传云端，保护隐私。 |
| **单文件** | 只有一个 `chat.html`，复制即用，导出即走。 |
| **分支时间线** | 像 Git 一样管理对话，任意节点分叉探索不同可能。 |
| **零依赖** | 无 npm、无构建、无后端，打开浏览器就能用。 |

**适合谁**：重视隐私的开发者、需要精细上下文控制的进阶用户、喜欢极简工具的 AI 爱好者。

---

## ⚠️ 当前局限

- 数据仅存本地浏览器，换设备需手动导出/导入。
- 无云端同步，不适合多设备实时协作。
- 大文件附件与超长历史受浏览器性能限制。

这些正是「本地优先」设计带来的取舍。

---

## 🚀 快速开始

1. 克隆仓库：
   ```bash
   git clone https://github.com/CanYellow/AiChatHtml.git
   ```
2. 用浏览器打开 仓库根目录的 `chat.html`。
3. 点击右上角 **⚙️ 掌控中心**，填入 API Key 与模型。
4. 回到聊天区，发送第一条消息。

在线体验：[GitHub Pages](https://canyellow.github.io/AiChatHtml/chat.html)

---

## 🌐 部署到 GitHub Pages

1. 将 `chat.html` 与 `docs/index.html` 放在同一可被 GitHub Pages 服务的目录下：
   - 若选择 **/docs** 作为 Pages 源，请将 `chat.html` 也放入 `docs/` 目录；
   - 若选择 **/(root)** 作为 Pages 源，请将 `index.html` 放在仓库根目录。
2. 进入仓库 **Settings → Pages**。
3. Source 选择 **Deploy from a branch**，Branch 选 `main`，文件夹选 `/docs`（或 `/root`），点击 **Save**。
4. 约 1 分钟后访问 `https://<你的用户名>.github.io/<仓库名>/`。

---

## 📖 文档导航

- [用户使用指南](docs/USER_MANUAL.md) — 完整功能与操作说明
- [开发者规范](docs/DEVELOPER_GUIDE.md) — 架构、数据结构与开发约定

---

## 🤖 AI 辅助开发声明

本项目代码主要由大语言模型辅助生成，并在人工审核、测试与迭代下不断完善。文档、界面与功能设计均有人机协作痕迹。我们欢迎 Issue、PR 与社区反馈。

---

## 📄 License

MIT
