[English](./README.en.md) | 简体中文

# web2chat

> 一键抓取网页结构化信息 + 预设 prompt，投递到 IM / AI Agent 聊天会话。Chrome MV3 扩展。
>
> [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE) [![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-v1.2-4285F4?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/web2chat/kglpjocckfgpephljffgkamnfpnmkdnc)

## 简介

web2chat 是一个 Chrome 浏览器扩展，帮助用户快速将当前网页的结构化信息投递到 IM 或 AI Agent 聊天会话。

**核心功能：**

- 点击工具栏图标，自动抓取当前页面元数据（title / url / description / content）
- 内容经 DOMPurify 净化后转换为 Markdown 格式
- 搭配用户自定义 prompt，一键投递到目标聊天会话
- 平台适配器架构：新增一个 IM / AI Agent 平台只需一个 `defineAdapter()` 条目 + 一个 content script，popup 与后台投递流水线自动发现

**支持平台：** OpenClaw Web UI、Discord、Slack、Telegram

**Roadmap：** Grok Bot（xAI）适配器

**隐私：** 所有数据仅本地存储于 `chrome.storage.local`，不上传任何服务器。详见 [隐私](#隐私) 章节。

## 设计初衷

web2chat 最初为 [llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 模式设计 — 通过常用 IM 工具（Discord、Google Chat、LINE、Microsoft Teams、Nextcloud Talk、Signal、Slack、Telegram、WhatsApp、Zalo、QQ、WeCom）便捷地将网页信息发送给 openclaw、hermes-agent 等承载 llm-wiki 的 AI Agent 平台，沉淀为持久化知识库。在实现过程中，项目演变为通用的网页到聊天投递工具。

### 下一步：Grok Bot 适配器

[Grok Bot](https://grok.com/builders) 是在独立电脑上执行真实任务的 AI Agent。它需要的正是 web2chat 已经做得很成熟的能力：把当前网页整理成干净、带来源、带用户指令的结构化上下文，一键送进 Agent 会话。

web2chat 的适配器层（`shared/adapters/registry.ts` + `entrypoints/<platform>.content.ts`）是平台无关的：每个平台只需声明 URL 匹配规则、登录检测和消息组装策略，抓取、净化、Markdown 转换、投递超时、错误分类全部复用。接入 Grok Bot 的工作就是沿这条既有路径新增一个适配器，并把 web2chat 的 prompt 模板（v2.0）用于「让 Bot 对当前页面执行任务」的场景。

### 为什么不是简单的复制粘贴

- **保留来源**：title / url / description / 正文一并投递，Agent 能回溯引用
- **可编辑预览**：发送前可删减正文、改写 prompt，避免把噪音塞给 Agent
- **用户指令随行**：prompt 绑定目标会话，常用工作流一键复用

## 安装

### Chrome Web Store

[web2chat - Chrome Web Store](https://chromewebstore.google.com/detail/web2chat/kglpjocckfgpephljffgkamnfpnmkdnc)

项目网页：[https://liushiqi.github.io/web2chat/](https://liushiqi.github.io/web2chat/)

相关上架物料与说明见 [Chrome Web Store 物料入口](./doc/chrome-web-store/README.md)

### 从 Release 下载

1. 前往 [Releases 页面](../../releases)，下载最新版本的 `web2chat-*-chrome.zip`
2. 解压 zip 文件到任意目录
3. 在 Chrome 中加载扩展：
   - 打开 `chrome://extensions`
   - 右上角开启 **开发者模式**
   - 点击 **加载已解压的扩展程序**，选择解压后的目录
4. 工具栏出现 web2chat 图标

### 从源码加载（Load Unpacked）

1. 克隆仓库并安装依赖：

   ```bash
   git clone <repo-url>
   cd web2chat
   pnpm install
   ```

2. 构建生产版本：

   ```bash
   pnpm build
   ```

3. 在 Chrome 中加载扩展：
   - 打开 `chrome://extensions`
   - 右上角开启 **开发者模式**
   - 点击 **加载已解压的扩展程序**，选择仓库的 `.output/chrome-mv3/` 目录
4. 工具栏出现 web2chat 图标

## 使用

1. 点击工具栏 web2chat 图标（或快捷键 `Ctrl+Shift+S` / `Cmd+Shift+S`）
2. Popup 自动抓取当前页面信息并显示预览
3. 可编辑 title、description、content
4. 输入 `send_to` 目标 URL（支持历史下拉 + prompt 绑定）
5. 输入 prompt（可选）
6. 点击确认投递

## 平台说明

### OpenClaw

- URL 格式：`http(s)://<host>:<port>/chat?session=agent:<name>:<session>`
- 要求 OpenClaw 服务在本地或可访问网络中运行
- 首次使用时扩展会请求该 origin 的访问权限
- 在扩展选项页面管理已授权的 origin

### Discord

- URL 格式：`https://discord.com/channels/<server>/<channel>`
- 要求已在同一浏览器 profile 登录 Discord

### Slack

- URL 格式：`https://app.slack.com/client/<workspace>/<channel>`
- 要求已在同一浏览器 profile 登录 Slack
- 未登录时会跳转登录页，登录后自动回到投递流程

### Telegram

- URL 格式：`https://web.telegram.org/a/<account>#<chat>`
- 要求已在同一浏览器 profile 登录 Telegram Web
- 状态：自动化测试通过，真实登录态的人工验收待补录

### Discord / Slack / Telegram 共同说明

**ToS 风险声明：** web2chat 通过 DOM 注入向 Discord 发送消息。这属于自动化操作，可能违反 [Discord 服务条款](https://discord.com/terms)。使用此功能即表示您理解并接受由此可能产生的账号风险（包括但不限于临时限制或封禁）。开发者不对因使用本扩展导致的 Discord 账号问题承担责任。

## Limitations

- 仅支持 Chrome / Chromium 浏览器（Firefox / Safari 计划中）
- 已支持 OpenClaw / Discord / Slack / Telegram；Grok Bot 适配器在 Roadmap 中
- 飞书 / Lark 已评估并放弃：所有会话共享同一 URL，无法按 URL 定位具体会话
- 长内容单条消息截断为 2000 字符（多条切分计划中）
- 无失败重试队列（计划中）
- Discord 投递使用 DOM 注入，存在 ToS 风险（详见上方平台说明）

## 开发

**前置条件：** Node.js >= 20.19、pnpm 10.x、Chrome / Chromium

```bash
pnpm install          # 安装依赖
pnpm dev              # 开发模式（HMR）
pnpm build            # 生产构建
pnpm test             # 单元测试
pnpm test:e2e         # E2E 测试（需 headed Chromium）
pnpm typecheck        # 类型检查
pnpm lint             # ESLint
pnpm verify:manifest  # manifest 形态校验
pnpm verify:zip       # zip 结构校验
```

技术栈：WXT 0.20 + Preact + TypeScript + Tailwind v4 + Vitest + Playwright

## 隐私

web2chat 不收集、不上传任何用户数据。所有抓取内容仅存储于本地浏览器，投递时通过浏览器标签页直接传递到目标会话。

详见 [隐私政策](./PRIVACY.zh_CN.md)
