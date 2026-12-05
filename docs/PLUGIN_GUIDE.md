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
- **上下文策略插件 (Context Strategy Plugins)**：开发新的历史记录抽取算法。
- **API 适配器 (API Provider Adapters)**：接入除 OpenAI 兼容格式之外的其他大模型接口。
- **MCP 插件集成 (Model Context Protocol)**：通过 SSE 标准接入外部工具和服务。
- **数据流转插件 (Data I/O Plugins)**：开发新的配置导入/导出格式转换器。

### 2.2 明确绝对不做什么 (What NOT to do)
- **禁止引入重型第三方库**：绝对禁止引入 React、Vue(完整版)、Lodash 等重型依赖。
- **禁止破坏单文件结构**：插件代码最终必须能够被内联到 `chat.html` 中。
- **禁止直接操作核心 DOM**：禁止使用 `document.getElementById` 或 `innerHTML` 强行修改聊天气泡。

---

## 3. 架构与数据规范 (Architecture & Data Standards)

### 3.1 核心数据结构 (The Source of Truth)
所有插件必须基于以下核心数据结构进行扩展。任何新增字段必须提供默认值，并保证向下兼容。

`````javascript
// 核心数据结构基准
const DEFAULT_DATA = {
  settings: {
    activeSessionId: null,
    defaultContextConfig: {}
  },
  providers: [], // API 服务商
  roles: [],     // 角色预设
  mcpServers: [], // MCP 插件服务列表
  history: []    // 扁平化的项目列表 (Session -> Branch -> Message)
};
`````

### 3.2 数据迁移与兼容性原则
当插件需要修改数据结构时，必须在 `init()` 阶段的 `mergeData` 或本地存储读取后进行**平滑迁移**。

---

## 4. 插件开发细节与规范 (Plugin Development Details)

### 4.1 MCP 插件 (Model Context Protocol) 开发规范

系统已内置对 MCP 插件的基础支持，采用 SSE (Server-Sent Events) 标准。

**开发原则：**
1. **配置驱动**：MCP 服务在“掌控中心”进行全局注册，包含 `id`, `name`, `sseUrl`。
2. **项目级挂载**：用户在具体的项目 (Session) 中通过 `activeMcpIds` 数组选择挂载哪些 MCP 服务。
3. **工具获取**：系统通过访问 `sseUrl` 对应的 `/tools` 接口获取工具描述 JSON，并缓存在 `mcp.tools` 中。
4. **请求组装**：在发起 `/chat/completions` 请求时，系统会自动将当前项目挂载的 MCP 工具合并到 `tools` 字段中发送给大模型。

**代码示例 (工具组装逻辑)：**
`````javascript
let tools = [];
if (this.currentSession.activeMcpIds && this.currentSession.activeMcpIds.length > 0) {
  this.currentSession.activeMcpIds.forEach(mcpId => {
    const mcp = this.data.mcpServers.find(m => m.id === mcpId);
    if (mcp && mcp.tools) tools = tools.concat(mcp.tools);
  });
}
// 发送给大模型
const payload = { model: "...", messages: [...], tools: tools };
`````

### 4.2 上下文策略插件 (Context Strategy Plugin) 开发规范
(同原文档，略)

### 4.3 API 适配器插件 (API Provider Adapter) 开发规范
(同原文档，略)

---

## 5. 总结与审查清单 (Review Checklist)

在提交任何插件或扩展代码前，开发者必须对照以下清单进行自查：
- [ ] 代码是否完全不依赖 Node.js/NPM 构建流程？
- [ ] 是否使用了 5 个反引号 ` ` ` ` ` ` 来包裹文档中的代码块以防解析错误？
- [ ] 新增的数据结构是否在 `init()` 中做好了旧版本数据的兼容与默认值填充？
- [ ] 是否避免了直接操作 DOM，而是通过修改 PetiteVue 的 `data` 来驱动视图？
- [ ] 插件逻辑是否会破坏 `exportSelfHTML` 的正则替换逻辑？
