# 极简掌控者 Chat Pro V3 - 开发者规范与架构文档

## 1. 项目宗旨与核心原则 (Purpose & Principles)

### 1.1 宗旨
本项目旨在打造一个**极简、纯粹、完全由用户掌控**的 AI 对话客户端。它摒弃了传统客户端臃肿的后端依赖和复杂的账号系统，将所有数据和配置保留在用户本地，赋予用户对对话上下文、时间线分支以及数据流转的绝对控制权。

### 1.2 核心原则
- **极简主义 (Minimalism)**：零构建工具，零后端依赖。仅使用原生 HTML/JS/CSS 配合极轻量级的 CDN 库。
- **数据主权 (Data Sovereignty)**：所有数据（API Key、聊天记录、角色配置）均存储在浏览器的 `localStorage` 中，支持随时导出为 JSON 或单文件 HTML。
- **上下文掌控 (Context Control)**：打破传统的“全量历史带入”模式，允许用户精确控制每次对话携带的上下文（按轮次、按角色、或手动挑选）。
- **多维时间线 (Multidimensional Timelines)**：支持基于项目的无限分支（Branch）派生，允许用户在任意对话节点“分叉”探索不同可能性。

---

## 2. 边界范围 (Boundaries)

### 2.1 我们做什么 (What we DO)
- 提供纯前端的 OpenAI 兼容 API 调用能力（支持流式输出）。
- 提供多服务商、多模型的灵活切换。
- 提供基于项目的专属模型、角色和 MCP 插件配置。
- 提供精细化的上下文策略管理（最近 N 条、特定角色 N 条、手动多选）。
- 提供对话历史的树状分支管理（修改历史消息自动分叉、手动派生分支）。
- 提供数据的细粒度导入、导出（JSON）以及“自繁殖”（单文件 HTML）。

### 2.2 我们明确不做什么 (What we explicitly DO NOT do)
- **不引入构建工具**：不使用 Webpack、Vite、Node.js 等。
- **不提供后端服务**：不搭建任何形式的数据库、用户登录、云端同步服务。
- **不引入重型前端框架**：不使用完整的 Vue、React 或 Angular，坚持使用 `petite-vue`。

---

## 3. 架构设计 (Architecture)

### 3.1 技术栈
- **UI 框架**: PicoCSS
- **响应式框架**: Petite-Vue
- **Markdown 渲染**: Marked.js
- **存储**: 原生 `localStorage`

### 3.2 核心模块划分
1. **配置管理 (Settings & Providers)**：管理全局字体、默认策略、API 密钥及服务端点。
2. **MCP 插件管理 (MCP Servers)**：管理基于 SSE 标准的外部工具服务。
3. **会话与分支引擎 (Session & Branch Engine)**：处理项目切换、分支派生、消息 CRUD。项目级别绑定模型、角色和 MCP 插件。
4. **上下文计算器 (Context Calculator)**：根据当前分支的策略，实时计算出下一次请求应携带的消息列表。
5. **网络通信 (Network)**：基于 `fetch` API 和 `ReadableStream` 处理流式对话。
6. **数据流转 (Data I/O)**：处理 JSON 的细粒度导入导出，以及 HTML 的自繁殖替换。

---

## 4. 数据结构规范 (Data Structures)

所有数据统一存储在 `localStorage` 的 `mychat_pro_data` 键下，结构必须严格遵循以下 JSON Schema 概念：

`````
{
"settings": {
"importQueue": "string",
"globalFontSize": "number",
"chatFontSize": "number",
"activeSessionId": "number", // 当前激活的项目 ID
"defaultContextConfig": {
  "mode": "recent_all | recent_role | manual",
  "recentCount": "number",
  "targetRole": "user | assistant",
  "roleCount": "number",
  "manualSelectedIds": ["string"]
}
},
"providers": [
{
  "name": "string",
  "url": "string",
  "model": "string",
  "key": "string"
}
],
"roles": [
{
  "name": "string",
  "prompt": "string"
}
],
"mcpServers": [ // MCP 插件服务列表
{
  "id": "string",
  "name": "string",
  "sseUrl": "string",
  "tools": ["object"] // 缓存的工具列表
}
],
"history": [ // 扁平化的项目列表
{
  "id": "number",
  "name": "string",
  "providerName": "string", // 项目专属模型
  "roleName": "string", // 项目专属角色
  "activeMcpIds": ["string"], // 项目挂载的 MCP 插件 ID 列表
  "systemPrompt": "string", // 项目专属提示词
  "activeBranchId": "number",
  "branches": [ // 项目下的分支列表
    {
      "id": "number",
      "name": "string",
      "contextConfig": { ... }, // 分支专属上下文策略
      "messages": [
        {
          "id": "string",
          "role": "user | assistant",
          "content": "string"
        }
      ]
    }
  ]
}
]
}
`````

---

## 5. 核心机制细节 (Core Mechanisms)

### 5.1 上下文计算 (Context Calculation)
- **触发时机**：每次渲染消息列表或发起 API 请求时。
- **计算逻辑**：依赖 `calculatedContextList` 计算属性。

### 5.2 分支与时间线 (Branches & Timelines)
- **自动分叉**：当用户编辑历史消息并选择“分叉并重新提问”时，系统会截断该消息之前的历史，追加修改后的消息，并生成一个新分支。
- **手动派生**：用户可以在任意消息节点点击“从此处派生”，系统会复制该节点及之前的消息，创建一个新分支。

### 5.3 自繁殖机制 (Self-Replication)
- **原理**：在页面加载时，将原始的 HTML 结构保存在 `window.PRISTINE_HTML` 中。
- **执行**：导出时，将当前内存中的 `this.data` 序列化为 JSON，使用正则表达式替换掉 `PRISTINE_HTML` 中 `// --- DATA_START ---` 和 `// --- DATA_END ---` 之间的默认数据，生成一个包含最新数据的全新 HTML 文件。

---

## 6. 开发规范与准绳 (Development Guidelines)

### 6.1 代码风格
- **单文件约束**：所有 HTML、CSS、JS 必须写在 `chat.html` 一个文件中。
- **CSS 规范**：尽量复用 PicoCSS 的原生类名。

### 6.2 状态管理
- **单一数据源**：所有持久化状态必须挂载在 `this.data` 下。
- **响应式更新**：修改深层嵌套数据时，确保 Petite-Vue 能够捕获更新。

### 6.3 兼容性与数据迁移
- **向下兼容**：在 `init()` 方法中，必须处理旧版本数据的兼容性。例如，将旧的按角色分组的 history 结构扁平化为项目列表。

### 6.4 严禁行为
- **严禁**引入任何需要 `npm install` 的依赖。
- **严禁**在代码中硬编码任何个人的 API Key 或敏感信息。
- **严禁**破坏 `window.PRISTINE_HTML` 的捕获逻辑，否则自繁殖功能将失效。
