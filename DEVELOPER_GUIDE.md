# 极简掌控者 Chat Pro V3 - 开发者规范与架构文档

## 1. 项目宗旨与核心原则 (Purpose & Principles)

### 1.1 宗旨
本项目旨在打造一个**极简、纯粹、完全由用户掌控**的 AI 对话客户端。它摒弃了传统客户端臃肿的后端依赖和复杂的账号系统，将所有数据和配置保留在用户本地，赋予用户对对话上下文、时间线分支以及数据流转的绝对控制权。

### 1.2 核心原则
- **极简主义 (Minimalism)**：零构建工具，零后端依赖。仅使用原生 HTML/JS/CSS 配合极轻量级的 CDN 库。
- **数据主权 (Data Sovereignty)**：所有数据（API Key、聊天记录、角色配置）均存储在浏览器的 `localStorage` 中，支持随时导出为 JSON 或单文件 HTML。
- **上下文掌控 (Context Control)**：打破传统的“全量历史带入”模式，允许用户精确控制每次对话携带的上下文（按轮次、按角色、或手动挑选）。
- **多维时间线 (Multidimensional Timelines)**：支持基于角色的项目（Session）划分，以及基于项目的无限分支（Branch）派生，允许用户在任意对话节点“分叉”探索不同可能性。

---

## 2. 边界范围 (Boundaries)

### 2.1 我们做什么 (What we DO)
- 提供纯前端的 OpenAI 兼容 API 调用能力（支持流式输出）。
- 提供多服务商、多模型的灵活切换。
- 提供基于角色的全局提示词管理，以及基于项目的专属提示词覆盖。
- 提供精细化的上下文策略管理（最近 N 条、特定角色 N 条、手动多选）。
- 提供对话历史的树状分支管理（修改历史消息自动分叉、手动派生分支）。
- 提供数据的导入、导出（JSON）以及“自繁殖”（导出包含当前所有数据的单文件 HTML）。

### 2.2 我们明确不做什么 (What we explicitly DO NOT do)
- **不引入构建工具**：不使用 Webpack、Vite、Node.js 等，保持单文件双击即用的特性。
- **不提供后端服务**：不搭建任何形式的数据库、用户登录、云端同步服务。
- **不处理复杂的文件上传/解析**：不内置 PDF/Word 解析、图片识别等重型功能（除非通过纯前端轻量级方案实现且不破坏单文件结构）。
- **不引入重型前端框架**：不使用完整的 Vue、React 或 Angular，坚持使用 `petite-vue` 以保持极小的体积和极快的解析速度。

---

## 3. 架构设计 (Architecture)

### 3.1 技术栈
- **UI 框架**: PicoCSS (极简的无类 CSS 框架，提供优雅的默认样式)
- **响应式框架**: Petite-Vue (Vue 的极轻量级子集，直接在 HTML 中使用 `v-scope` 挂载)
- **Markdown 渲染**: Marked.js (轻量级且快速的 Markdown 解析器)
- **存储**: 原生 `localStorage`

### 3.2 核心模块划分
1. **配置管理 (Settings & Providers)**：管理全局字体、默认策略、API 密钥及服务端点。
2. **角色与提示词 (Roles & Prompts)**：管理预设角色及其 System Prompt。
3. **会话与分支引擎 (Session & Branch Engine)**：处理项目切换、分支派生、消息 CRUD。
4. **上下文计算器 (Context Calculator)**：根据当前分支的策略，实时计算出下一次请求应携带的消息列表。
5. **网络通信 (Network)**：基于 `fetch` API 和 `ReadableStream` 处理流式对话。
6. **数据流转 (Data I/O)**：处理 JSON 的导入导出，以及 HTML 的自繁殖替换。

---

## 4. 数据结构规范 (Data Structures)

所有数据统一存储在 `localStorage` 的 `mychat_pro_data` 键下，结构必须严格遵循以下 JSON Schema 概念：

