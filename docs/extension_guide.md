# 极简掌控者 Chat Pro V3 - 插件与二次开发文档

由于本项目是单文件 HTML，没有传统的插件系统，所有的“插件”或扩展都需要通过直接修改 HTML 文件或通过 JSON 配置注入来实现。

## 1. 扩展 UI 与样式
项目使用了 PicoCSS。你可以直接在 `<style>` 标签中添加自定义 CSS。
如果需要添加新的 UI 组件（如侧边栏），请在 `<body>` 内添加 HTML 结构，并使用 PetiteVue 的指令（如 `v-if`, `v-model`, `@click`）绑定到现有的或新增的数据状态上。

## 2. 扩展数据模型
如果你需要增加新的配置项（例如：增加一个“语音播报”开关），请遵循以下步骤：
1. 在 `DEFAULT_DATA.settings` 中添加默认值：`enableTTS: false`。
2. 在 HTML 的设置面板（`<dialog :open="showSettings">`）中添加对应的 UI 绑定：
   `<label><input type="checkbox" v-model="data.settings.enableTTS" @change="saveData"> 开启语音播报</label>`
3. 在 `PetiteVue.createApp` 的方法中添加对应的逻辑处理函数。

## 3. 接入非 OpenAI 标准的 API
当前 `triggerAiStream` 方法硬编码了兼容 OpenAI 的 `/chat/completions` 接口格式。
如果需要接入其他格式的 API（如 Claude 原生 API、Gemini 原生 API），你需要修改 `triggerAiStream`：

