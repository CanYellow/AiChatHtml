# MyChat Pro V3 插件与扩展模块开发规范与准绳

本文档是为 MyChat Pro V3 编写扩展模块、数据适配器、上下文策略插件以及其他非主页面核心 UI 逻辑的开发者提供的权威指南。主页面的 DOM 结构与基础 Vue 逻辑已在其他文档中规范，本文档严格聚焦于**底层数据、扩展机制、插件化策略及边界原则**。

---

## 1. 宗旨与核心哲学 (Purpose & Philosophy)

MyChat Pro V3 的核心哲学是**“极简、掌控、自繁殖”**。
任何插件或扩展的开发必须绝对服从以下宗旨：
1. **零构建 (Zero-Build)**：不需要 Webpack、Vite 或 Node.js 环境。所有扩展必须能在纯浏览器环境中以原生 ES6/Vanilla JS 运行。
2. **数据驱动 (Data-Driven)**：一切状态皆数据。插件不应直接操作 DOM，而应通过修改 `PetiteVue` 挂载的响应式数据来驱动视图。
3. **自繁殖兼容 (Self-Reproduction Compatible)**：系统支持将自身连同数据导出为单一 HTML 文件。插件的代码和状态必须能够被序列化，绝不能破坏 `exportSelfHTML` 的正则匹配逻辑。

---

## 2. 边界范围 (Boundaries)

### 2.1 明确要做什么 (What to do)
- **上下文策略插件 (Context Strategy Plugins)**：开发新的历史记录抽取算法（如：基于 Token 长度的动态截断、基于向量检索的本地伪 RAG）。
- **API 适配器 (API Provider Adapters)**：接入除 OpenAI 兼容格式之外的其他大模型接口（如 Claude、Gemini、本地 Ollama 特殊格式）。
- **数据流转插件 (Data I/O Plugins)**：开发新的配置导入/导出格式转换器（如兼容其他开源 Chat 软件的历史记录导入）。
- **纯逻辑工具函数 (Utility Functions)**：如 Markdown 渲染增强、代码高亮解析器、Token 计算器。

### 2.2 明确绝对不做什么 (What NOT to do)
- **禁止引入重型第三方库**：绝对禁止引入 React、Vue(完整版)、Lodash 等重型依赖。仅允许通过 CDN 引入极轻量级的工具（如 `marked.js`）。
- **禁止破坏单文件结构**：插件代码最终必须能够被内联到 `chat.html` 中，禁止设计需要多文件异步加载（动态 `import()` 外部跨域脚本）的核心逻辑，这会导致离线自繁殖失效。
- **禁止直接操作核心 DOM**：禁止使用 `document.getElementById` 或 `innerHTML` 强行修改聊天气泡，必须通过扩展 `currentMessages` 数据结构来实现。
- **禁止污染全局命名空间**：除了必要的挂载点，插件内部变量必须封装在闭包或模块作用域内。

---

## 3. 架构与数据规范 (Architecture & Data Standards)

### 3.1 核心数据结构 (The Source of Truth)
所有插件必须基于以下核心数据结构进行扩展。任何新增字段必须提供默认值，并保证向下兼容。

`````javascript
// 核心数据结构基准
const DEFAULT_DATA = {
  settings: {
    // 插件专属配置应统一挂载在 settings.pluginConfig 下
    pluginConfig: {} 
  },
  providers: [], // API 服务商
  roles: [],     // 角色预设
  history: []    // 历史会话树 (Role -> Session -> Branch -> Message)
};
`````

### 3.2 数据迁移与兼容性原则
当插件需要修改数据结构时，必须在 `init()` 阶段的 `mergeData` 或本地存储读取后进行**平滑迁移**。
- **原则**：永远不要假设用户的 `localStorage` 中有你需要的最新字段。
- **规范**：使用可选链 `?.` 和逻辑或 `||` 进行防御性编程。

---

## 4. 插件开发细节与规范 (Plugin Development Details)

### 4.1 上下文策略插件 (Context Strategy Plugin) 开发规范

当前系统内置了 `recent_all`, `recent_role`, `manual` 三种策略。开发新策略（例如 `token_limit`）需遵循以下步骤：

1. **注册策略标识**：在 `defaultContextConfig.mode` 的可选值中增加新标识。
2. **扩展配置字段**：在 `contextConfig` 中增加该策略所需的参数（如 `maxTokens`）。
3. **实现计算逻辑**：必须在 `calculatedContextList` 计算属性中实现纯函数逻辑，**严禁在此处产生副作用（如修改原消息数组）**。

**代码示例：**
`````javascript
// 在 calculatedContextList 中扩展新策略
get calculatedContextList() {
  const msgs = this.currentMessages;
  if (!msgs || msgs.length === 0) return [];
  const cfg = this.currentContextConfig;

  // ... 现有策略 ...

  // 新增：基于 Token 估算的截断策略插件
  if (cfg.mode === 'token_limit') {
    const maxLen = cfg.maxTokens || 2000;
    let currentLen = 0;
    const filtered = [];
    // 从最新消息往回推算
    for (let i = msgs.length - 1; i >= 0; i--) {
      // 粗略估算：中文字符算2个token，英文算1个
      const estTokens = msgs[i].content.length * 1.5; 
      if (currentLen + estTokens > maxLen) break;
      currentLen += estTokens;
      filtered.unshift(msgs[i]);
    }
    return filtered;
  }

  return msgs;
}
`````

### 4.2 API 适配器插件 (API Provider Adapter) 开发规范

系统默认使用 OpenAI 兼容的 `/chat/completions` 接口。若需接入非标准接口，需在 `triggerAiStream` 方法中实现适配器模式。

**开发原则：**
- 必须支持流式输出 (Streaming)。
- 必须统一将异构 API 的返回结果转换为标准的 `delta.content` 追加到当前 AI 消息中。
- 必须妥善处理网络异常，并将错误信息写入聊天气泡，而不是仅仅 `console.log`。

**代码示例：**
`````javascript
async triggerAiStream() {
  // ... 前置校验逻辑 ...

  const targetProvider = this.data.providers.find(p => p.name === this.data.settings.defaultProviderName);
  
  // 适配器分发逻辑
  if (targetProvider.type === 'anthropic') {
    await this.anthropicAdapterStream(targetProvider, finalContext, activeSystemPrompt);
  } else {
    await this.openAIAdapterStream(targetProvider, finalContext, activeSystemPrompt);
  }
}

// Anthropic 适配器实现示例
async anthropicAdapterStream(provider, context, systemPrompt) {
  // 1. 转换消息格式
  const anthropicMessages = context.map(m => ({
    role: m.role === 'assistant' ? 'assistant' : 'user',
    content: m.content
  }));

  // 2. 发起请求 (注意 headers 和 body 结构的差异)
  const response = await fetch(`${provider.url}/messages`, {
    method: 'POST',
    headers: { 
      'x-api-key': provider.key,
      'anthropic-version': '2023-06-01',
      'content-type': 'application/json'
    },
    body: JSON.stringify({
      model: provider.model,
      system: systemPrompt,
      messages: anthropicMessages,
      stream: true,
      max_tokens: 4096
    })
  });

  // 3. 解析特定的 SSE 格式并更新 this.currentMessages[last].content
  // ... (解析逻辑必须保证响应式更新) ...
}
`````

### 4.3 数据导入/导出插件 (Data I/O Plugin) 开发规范

导入导出插件负责与其他系统（如 ChatGPT 官方导出数据、第三方客户端数据）进行格式转换。

**开发原则：**
- **无损转换**：尽可能保留原数据的层级关系（项目 -> 分支 -> 消息）。
- **唯一标识生成**：外部导入的数据如果没有 `id`，必须使用 `Date.now() + Math.random()` 算法为其生成符合系统规范的唯一 ID。
- **沙箱验证**：在调用 `this.mergeData()` 之前，必须对导入的 JSON 进行严格的 Schema 校验，防止脏数据导致整个应用崩溃。

**代码示例：**
`````javascript
// 第三方数据清洗插件示例
function sanitizeExternalData(rawData) {
  if (!rawData || typeof rawData !== 'object') throw new Error("Invalid data format");
  
  const sanitized = { history: [] };
  
  // 假设导入的是扁平化的对话列表
  if (Array.isArray(rawData.conversations)) {
    const newSession = {
      id: Date.now(),
      name: "导入的项目",
      systemPrompt: "",
      activeBranchId: Date.now() + 1,
      branches: [{
        id: Date.now() + 1,
        name: "主时间线",
        contextConfig: { mode: "recent_all", recentCount: 6 },
        messages: rawData.conversations.map((msg, idx) => ({
          id: `msg_import_${Date.now()}_${idx}`,
          role: msg.sender === 'human' ? 'user' : 'assistant',
          content: msg.text || ""
        }))
      }]
    };
    
    sanitized.history.push({
      roleName: "默认助手",
      activeSessionId: newSession.id,
      sessions: [newSession]
    });
  }
  
  return sanitized;
}
`````

---

## 5. 总结与审查清单 (Review Checklist)

在提交任何插件或扩展代码前，开发者必须对照以下清单进行自查：
- [ ] 代码是否完全不依赖 Node.js/NPM 构建流程？
- [ ] 是否使用了 5 个反引号 ` ` ` ` ` ` 来包裹文档中的代码块以防解析错误？
- [ ] 新增的数据结构是否在 `init()` 中做好了旧版本数据的兼容与默认值填充？
- [ ] 是否避免了直接操作 DOM，而是通过修改 PetiteVue 的 `data` 来驱动视图？
- [ ] 插件逻辑是否会破坏 `exportSelfHTML` 的正则替换逻辑（即 `DATA_START` 和 `DATA_END` 注释是否完好无损）？

严格遵守以上规范，方能确保 MyChat Pro V3 在不断扩展的同时，依然保持其极简、稳定、可掌控的纯粹本质。








