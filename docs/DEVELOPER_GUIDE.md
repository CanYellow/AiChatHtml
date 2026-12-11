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
3. **会话与分支引擎 (Session & Branch Engine)**：处理项目切换、分支派生、消息 CRUD、项目复制。项目级别绑定模型、角色和 MCP 插件。
4. **上下文计算器 (Context Calculator)**：根据当前分支的策略，实时计算出下一次请求应携带的消息列表。
5. **网络通信 (Network)**：基于 `fetch` API 和 `ReadableStream` 处理流式对话，支持 reasoning_content 和 tool_calls。
6. **可复用文本系统 (Snippet System)**：管理右侧工作区的卡片增删改查，以及与聊天输入框的交互。
7. **划词工具条 (Selection Toolbar)**：处理聊天区文本选中的检测、浮窗定位、复制与复用。
8. **数据流转 (Data I/O)**：处理 JSON 的细粒度导入导出，以及 HTML 的自繁殖替换。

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
"snippets": [ // 可复用文本卡片列表
{
  "id": "string",
  "title": "string",
  "content": "string",
  "tags": ["string"] // 标签数组，编辑时以空格分隔输入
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
  "requestParams": { // 项目专属 OpenAI 兼容请求参数
    "temperature": "number",
    "top_p": "number",
    "max_tokens": "number | null",
    "presence_penalty": "number",
    "frequency_penalty": "number",
    "stop": ["string"],
    "reasoning_effort": "string (low/medium/high | 空)",
    "thinking_budget": "number | null", // 思考预算 token 数，兼容 SiliconFlow 等推理模型
    "response_format_type": "string (text | json_object)"
  },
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
          "content": "string",
          "attachments": [ // 用户消息的附件列表（可选）
            {
              "name": "string",
              "content": "string"
            }
          ],
          "startTime": "number (timestamp)", // AI 消息开始生成时间
          "reasoningStartTime": "number (timestamp | null)", // 首个思考内容到达时间
          "reasoningEndTime": "number (timestamp | null)", // 思考内容结束时间（首个正式内容到达或流结束）
          "firstContentTime": "number (timestamp | null)", // 首个正式内容到达时间
          "endTime": "number (timestamp | null)", // 生成结束时间
          "elapsed": "number", // 当前已运行毫秒数（仅生成中有效）
          "reasoningElapsed": "number (null)", // 思考历时毫秒
          "firstContentElapsed": "number (null)", // 首字耗时毫秒
          "totalElapsed": "number (null)", // 总耗时毫秒
          "inputTokens": "number (null)", // 输入 token 数
          "reasoningTokens": "number (null)", // 思考 token 数
          "answerTokens": "number (null)" // 答案 token 数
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
- **项目复制**：`executeCopySession` 根据 `copyOpts` 的勾选状态，决定是否保留专属系统提示词、上下文策略、分支及消息历史。

### 5.3 可复用文本系统 (Snippet System)
- **数据结构**：`data.snippets` 数组，元素为 `{ id, title, content, tags }`。`tags` 为字符串数组，在编辑弹窗中以空格分隔输入。
- **标题派生**：`deriveSnippetTitle(content)` 取内容第一行前 30 字符，超长则追加 `...`。
- **编辑浮窗**：`openSnippetModal(snippet)` / `closeSnippetModal()` / `saveSnippet()` 管理弹窗状态，新增标签输入框。
- **插入输入框**：`insertSnippetToInput(id)` 将卡片内容追加到 `userInput`，若输入框已有内容则自动添加 `\n\n` 分隔。
- **标签筛选与全文检索**：右侧工作区提供 `snippetSearchQuery` 全文检索与 `snippetFilterTags` 多标签筛选，通过 `filteredSnippets` 计算属性驱动卡片列表。
- **数据流转**：导出/导入时通过 `exportOpts.snippets` 和 `mergeData` 中的 `snippets` 字段处理。

### 5.4 划词工具条 (Selection Toolbar)
- **触发**：全局 `mouseup` 监听器 `handleMouseUp(e)` 检测选区。
- **范围限制**：仅当 selection 的 anchorNode 和 focusNode 都在 `#chatBox` 内时才显示工具条。
- **定位**：基于 `Range.getBoundingClientRect()` 计算工具条位置，并做边界保护，避免超出视口。
- **防干扰**：当事件目标在 `<dialog>`、`<input>`、`<textarea>` 内时，不执行选区清除，保证弹窗输入框焦点。
- **消失逻辑**：`handleMouseMove` 检测鼠标移动距离超过 250px 时隐藏；`handleMouseDown` 在点击非工具条区域时隐藏；`hideSelectionToolbar()` 清除选区。

### 5.5 消息操作与生成状态 (Message Actions)
- **生成期间可见**：消息操作栏的显示条件不再依赖 `!isGenerating`，复制和复用按钮在生成期间可用。
- **变更保护**：`forkFromMessage`、`startEdit`、`deleteMsg` 在 `isGenerating` 为 true 时弹出提示并阻止，避免时间线被并发修改。
- **编辑模式**：`editingMsgIndex` 标记当前正在编辑的消息索引，`editContent` 保存编辑中的文本。

### 5.6 字体与布局控制
- **全局字体**：`data.settings.globalFontSize` 绑定到 `<body>` 的 `font-size`，影响整个 UI。
- **聊天字体**：`data.settings.chatFontSize` 绑定到 `#chatBox` 和 `.chat-input-area`，仅影响聊天内容。
- **三栏布局**：`.app-layout` 使用 flex row，左侧和右侧固定 320px，中间自适应。

### 5.7 附件处理
- **文件读取**：`handleFileSelect(event)` 使用 `FileReader.readAsText()` 读取文本文件。
- **大小限制**：按 `currentContextConfig.fileSizeLimit`（MB）过滤。
- **二进制保护**：若内容包含 `\x00`，则替换为 `[二进制文件，无法提取文本内容]`。
- **独立存储**：`sendMessage()` 不再将附件拼接到 `content` 字符串中，而是作为 `attachments` 数组独立存储在用户消息对象里。
- **UI 折叠展示**：用户消息中的附件默认以折叠面板形式展示，不挤占正文空间；点击可展开查看每个附件的名称和内容。
- **编辑兼容**：编辑用户消息时，正文和附件均可独立修改；保存时同时更新 `content` 与 `attachments`，分叉/派生逻辑 unchanged。
- **API 重组**：`triggerAiStream()` 通过 `formatMessageForApi()` 在发起请求前将 `attachments` 重新拼接到 `content` 中，确保大模型接收到的输入与旧版本一致。
- **旧数据迁移**：`init()` 与 `mergeData()` 中通过 `migrateAttachmentsFromContent()` 将旧版 `content` 中的 `【附件: 名称】` 标记解析为新的 `attachments` 结构。

### 5.11 项目级请求参数 (Project-level Request Parameters)
- **设计目的**：不同厂商/模型对 OpenAI 兼容 API 的支持差异较大，部分模型在默认载荷下会陷入长时间思考而不输出答案。通过项目级参数配置，用户可针对每个项目独立调整生成行为。
- **可配置参数**：
  - `temperature`：采样温度，默认 0.7。
  - `top_p`：核采样，默认 1。
  - `max_tokens`：最大生成 token 数，默认 4096，留空则不发送。
  - `presence_penalty`：存在惩罚，默认 0。
  - `frequency_penalty`：频率惩罚，默认 0。
  - `stop`：停止序列数组，每行一个。
  - `reasoning_effort`：推理努力程度（OpenAI o1 系列等），默认空字符串表示不发送，避免非推理模型报错。
  - `thinking_budget`：思考预算 token 数（SiliconFlow 等推理模型常用），默认 `null` 表示不发送，避免非推理模型报错。
  - `response_format_type`：响应格式，默认 `text`，可选 `json_object`。
- **兼容性处理**：`triggerAiStream()` 合并参数时，仅将非空/有效值写入 payload。`max_tokens` 与 `thinking_budget` 留空/为 `null` 时不发送，避免与非推理模型或仅支持 `max_completion_tokens` 的厂商冲突。
- **默认值恢复**：提供“恢复默认值”按钮，一键重置为 `DEFAULT_REQUEST_PARAMS`。

### 5.8 自繁殖机制 (Self-Replication)
- **原理**：在页面加载时，将原始的 HTML 结构保存在 `window.PRISTINE_HTML` 中。
- **执行**：导出时，将当前内存中的 `this.data` 序列化为 JSON，使用正则表达式替换掉 `PRISTINE_HTML` 中 `// --- DATA_START ---` 和 `// --- DATA_END ---` 之间的默认数据，生成一个包含最新数据的全新 HTML 文件。
- **安全警告**：`checkApiKeyExposure()` 在导出前检测 providers 中是否包含 API Key，并要求用户确认。

### 5.10 答复计时与 Token 统计 (Response Timing & Token Stats)
- **启动时机**：`triggerAiStream()` 创建 AI 占位消息时记录 `startTime`，并启动 100ms 间隔的计时器更新 `elapsed`。
- **思考历时**：当流式响应首次收到 `delta.reasoning_content` 时记录 `reasoningStartTime`；当首个正式内容到达或流结束时记录 `reasoningEndTime` 与 `reasoningElapsed`。
- **首字耗时**：当流式响应首次收到非思考内容（`delta.content`）时，记录 `firstContentTime` 与 `firstContentElapsed`。
- **结束耗时**：每个 AI 消息流结束时记录 `endTime` 与 `totalElapsed`；生成正常结束、用户停止或异常时，在 `finally` 块中做兜底清理并清除计时器。
- **Token 统计**：解析流式帧中的 `data.usage`，分别记录 `inputTokens`、`reasoningTokens`、`answerTokens`；若接口未返回 usage，则在流结束时通过 `estimateTokens()` 按字符数做粗略估算兜底。
- **多项目支持**：每个项目/分支的生成使用独立的 `genKey`，`activeGenerations[genKey]` 中保存各自的 `aiMsg` 与 `timer`，互不干扰。
- **UI 展示**：在 AI 答复气泡顶部同一行显示计时与 token 标签：
  - 等待首字期间显示“等待首字 X.Xs”。
  - 思考期间显示“思考中 X.Xs | 已运行 X.Xs”。
  - 正式内容生成期间显示“首字 X.Xs | 思考 X.Xs | 已运行 X.Xs”。
  - 结束后同时显示“总 X.Xs | 思考 X.Xs | 首字 X.Xs | 📝 输入/思考/答案 tokens”。
- **数据清理**：`init()` 中对上次未正常结束的消息补录 `endTime` 与 `totalElapsed`，避免 reload 后显示 stale 时间。

### 5.9 并行项目提问 (Parallel Project Query)

为了支持跨项目对比与批量探索，系统支持**并行项目提问**模式。

#### 设计目标
- 允许用户一次性向多个项目（可绑定不同模型、角色、系统提示词）发送同一问题。
- 各项目独立运行 AI 流式请求，互不阻塞。
- 结果以并列面板展示，方便横向对比不同模型或角色的回答差异。

#### 关键机制
- **任务队列**：将用户输入复制为多个独立请求任务，每个任务携带对应项目的 `providerName`、`roleName`、`systemPrompt` 与 `activeMcpIds`。
- **并发控制**：使用独立的 `fetch` 与 `AbortController` 并发执行，总控面板可一键停止全部请求。
- **结果聚合**：每个项目的回答写入临时对比视图，保留项目名、模型名、角色名与完整回复。
- **上下文隔离**：并行提问不修改任何项目的真实分支历史，仅作为一次性探测；用户可将满意的回答一键「收藏」到当前项目或保存为可复用文本卡片。

#### 边界约束
- 并行模式为只读探测，禁止写入被测项目的 `messages`。
- 若某项目未配置 API Key，则跳过并给出提示。
- 最大并发数建议限制为 5，避免浏览器同时打开过多连接。

---

## 6. 开发规范与准绳 (Development Guidelines)

### 6.1 代码风格
- **单文件约束**：所有 HTML、CSS、JS 必须写在 `chat.html` 一个文件中。
- **CSS 规范**：尽量复用 PicoCSS 的原生类名。

### 6.2 状态管理
- **单一数据源**：所有持久化状态必须挂载在 `this.data` 下。
- **响应式更新**：修改深层嵌套数据时，确保 Petite-Vue 能够捕获更新。

### 6.3 兼容性与数据迁移
- **向下兼容**：在 `init()` 方法中，必须处理旧版本数据的兼容性。
- **字段默认值**：读取本地数据后，必须对新增字段填充默认值，例如：
  - `mcpServers` 不存在时初始化为空数组。
  - `snippets` 不存在时初始化为空数组。
  - `settings.defaultContextConfig.fileSizeLimit` 不存在时设置为 5。
  - 用户消息的 `attachments` 不存在时视为空数组，旧数据需迁移解析。
  - 项目的 `requestParams` 不存在时初始化为 `DEFAULT_REQUEST_PARAMS` 的深拷贝。
- **历史结构迁移**：将旧的按角色分组的 history 结构扁平化为项目列表，并为每个 session 填充 `providerName`、`roleName`、`activeMcpIds`。

### 6.4 严禁行为
- **严禁**引入任何需要 `npm install` 的依赖。
- **严禁**在代码中硬编码任何个人的 API Key 或敏感信息。
- **严禁**破坏 `window.PRISTINE_HTML` 的捕获逻辑，否则自繁殖功能将失效。
- **严禁**在生成期间直接修改当前分支的消息列表（必须通过 `isGenerating` 保护）。

---

## 7. 部署指南 (Deployment)

### 7.1 部署方式
`chat.html` 是一个纯静态单文件应用，可直接通过任意 Web 服务器托管。推荐使用 **Caddy**，因为它能自动处理 HTTPS 证书，并原生支持 HTTP Basic Auth。

### 7.2 安全访问：HTTP Basic Auth
由于 `chat.html` 包含本地数据管理界面，直接暴露到公网存在风险。建议在 Caddy 层增加 HTTP Basic Auth，实现“零代码改动”的访问控制。

基本配置思路：
- 使用 `caddy hash-password` 生成密码哈希。
- 在 Caddyfile 的站点块中添加 `basicauth` 指令。
- 将 `chat.html` 放置到服务器目录（如 `/var/www/chat`），通过 `file_server` 提供；或反向代理到本地已启动的静态服务器。

完整示例请参考 `docs/Caddyfile.example`。该示例中所有敏感信息均使用占位符，请根据实际情况替换。

### 7.3 操作步骤
1. 将 `chat.html` 上传到服务器的目标目录，例如 `/var/www/chat/chat.html`。
2. 生成 Basic Auth 密码哈希（交互式输入密码，避免在命令行中暴露明文）：

   ```bash
   caddy hash-password
   ```

3. 编辑 Caddyfile，新增一个站点块并配置 `basicauth` 与静态文件服务。
4. 验证配置并重新加载 Caddy：

   ```bash
   sudo caddy validate --config /etc/caddy/Caddyfile
   sudo caddy reload --config /etc/caddy/Caddyfile
   ```

5. 通过浏览器访问对应域名，输入用户名和密码验证访问控制是否生效。

### 7.4 注意事项
- **不要在仓库或文档中提交真实的密码哈希、API Key、域名等敏感信息。**
- 若使用 `file_server`，请确保 Caddy 对 `/var/www/chat` 目录有读取权限。
- 若使用反向代理到本地端口，请确保该端口仅监听 `127.0.0.1`，避免绕过 Caddy 直接访问。

### 7.5 GitHub Pages 公开主页
除了私有服务器部署，也可以利用 GitHub Pages 快速发布项目主页与在线体验入口。

#### 文件结构
- `docs/index.html`：项目宣传页与入口。
- `docs/chat.html`：实际的应用文件（或根目录 `chat.html`，需相应调整首页链接）。

#### 启用步骤
1. 进入仓库 **Settings → Pages**。
2. Source 选择 **Deploy from a branch**。
3. Branch 选择 `main`，文件夹选择 `/docs`，点击 **Save**。
4. 等待约 1 分钟后，访问 `https://<你的用户名>.github.io/<仓库名>/`。

#### 安全提示
- GitHub Pages 是公开访问的，**切勿在导出的 HTML 或仓库中提交真实 API Key**。
- 若需限制访问，建议仅在私有网络或受控服务器上部署，并配合 Caddy 的 Basic Auth。



如何使用ssh上传文件

124.220.100.222
scp chat.html CYsWork:/var/www/chat


nc -zv 124.220.100.222 8080


curl -v http://124.220.100.222 8080



Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
443/tcp                    ALLOW       Anywhere
3003                       ALLOW       Anywhere
3006/tcp                   ALLOW       Anywhere
22/tcp (v6)                ALLOW       Anywhere (v6)
80/tcp (v6)                ALLOW       Anywhere (v6)
443/tcp (v6)               ALLOW       Anywhere (v6)
3003 (v6)                  ALLOW       Anywhere (v6)
3006/tcp (v6)              ALLOW       Anywhere (v6)

ubuntu@VM-0-3-ubuntu:/var/www$ sudo vi /etc/caddy/Caddyfile
ubuntu@VM-0-3-ubuntu:/var/www$ sudo caddy reload --config /etc/caddy/Caddyfile
2026/12/10 09:37:38.238 INFO    using config from file  {"file": "/etc/caddy/Caddyfile"}
2026/12/10 09:37:38.240 INFO    adapted config to JSON  {"adapter": "caddyfile"}
ubuntu@VM-0-3-ubuntu:/var/www$ sudo ss -tlnp | grep caddy
LISTEN 0      4096       127.0.0.1:2019      0.0.0.0:*    users:(("caddy",pid=132408,fd=7))
LISTEN 0      4096               *:3003            *:*    users:(("caddy",pid=132408,fd=8))
LISTEN 0      4096               *:8080            *:*    users:(("caddy",pid=132408,fd=13))
LISTEN 0      4096               *:80              *:*    users:(("caddy",pid=132408,fd=9))
ubuntu@VM-0-3-ubuntu:/var/www$


(base) ➜  AIchathtml git:(main) ✗ curl -v http://124.220.100.222 8080
*   Trying 124.220.100.222:80...
* Connected to 124.220.100.222 (124.220.100.222) port 80 (#0)
> GET / HTTP/1.1
> Host: 124.220.100.222
> User-Agent: curl/7.81.0
> Accept: */*
>
* Mark bundle as not supporting multiuse
< HTTP/1.1 308 Permanent Redirect
< Connection: close
< Location: https://124.220.100.222/
< Server: Caddy
< Date: Thu, 10 Dec 2026 09:44:57 GMT
< Content-Length: 0
<
* Closing connection 0
*   Trying 0.0.31.144:80...
