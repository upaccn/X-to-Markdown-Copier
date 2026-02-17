# X-to-Markdown Copier

[English](#english) | [中文](#中文)

---

## 中文

### 简介

X-to-Markdown Copier 是一款 Tampermonkey (油猴) 脚本，专门为 X (Twitter) 用户设计。它可以一键将推文内容转换为 Markdown 格式并复制到剪贴板，方便你将喜欢的推文保存到笔记软件中。

### 功能特性

- **一键转换**: 点击按钮即可将推文转换为 Markdown 格式
- **多种格式**: 支持 Markdown、纯 Markdown、纯文本三种输出格式
- **快捷键**: 使用 `Ctrl+M` (Mac: `Cmd+M`) 快速复制
- **自动重试**: API 失败时自动重试，并配备用方案
- **智能降级**: 当转换服务不可用时，自动提取推文内容作为兜底
- **SPA 兼容**: 支持 X.com 的单页应用导航，无需刷新页面

### 安装方式

#### 方式一：GreasyFork (推荐)

1. 安装 [Tampermonkey 扩展](https://www.tampermonkey.net/)
2. 访问 [GreasyFork 脚本页面](https://greasyfork.org/en/scripts/566521-x-to-markdown-copier)
3. 点击安装

#### 方式二：GitHub

1. 安装 [Tampermonkey 扩展](https://www.tampermonkey.net/)
2. 克隆本仓库或下载 `x-to-markdown.user.js`
3. 在 Tampermonkey 中选择「添加新脚本」，粘贴代码
4. 保存

### 使用方法

#### 基本操作

| 操作 | 说明 |
|------|------|
| 左键点击按钮 | 直接复制为 Markdown 格式 |
| 右键点击按钮 | 弹出格式选择菜单 |
| `Ctrl+M` / `Cmd+M` | 使用快捷键复制 |

#### 格式选择

- **Markdown (含链接)**: 完整的 Markdown 格式，包含链接引用
- **纯 Markdown**: 去除底部来源信息
- **纯文本**: 仅保留文字，去除所有链接

### 配置说明

脚本顶部提供了配置区域，可以自定义以下参数：

```javascript
const CONFIG = {
    primaryApi: 'https://r.jina.ai/',        // 主 API
    fallbackApis: ['https://r.jina.ai.v1-ext.tech/'],  // 备用 API
    timeout: 15000,           // 请求超时 (毫秒)
    maxRetries: 2,           // 最大重试次数
    defaultFormat: 'markdown', // 默认格式
    shortcutKey: 'M',        // 快捷键
    debug: false             // 调试模式
};
```

### 常见问题

**Q: 为什么复制失败？**
A: 检查网络连接，或尝试刷新页面。如果持续失败，可能是转换服务暂时不可用，脚本会自动使用降级方案。

**Q: 快捷键不生效？**
A: 确保在 X.com 推文详情页使用，且焦点在页面而非输入框。

**Q: 按钮没有出现？**
A: 确保在推文详情页（URL 格式为 `x.com/user/status/123`）。

### 技术栈

- JavaScript (ES6+)
- Tampermonkey API
- Jina AI Reader API

### 许可证

MIT License

---

## English

### Introduction

X-to-Markdown Copier is a Tampermonkey script designed for X (Twitter) users. It converts tweets to Markdown format and copies them to clipboard with one click, making it easy to save favorite tweets to your note-taking apps.

### Features

- **One-click conversion**: Click to convert tweets to Markdown
- **Multiple formats**: Support Markdown, Pure Markdown, and Plain Text
- **Keyboard shortcut**: Use `Ctrl+M` (Mac: `Cmd+M`) for quick copy
- **Auto retry**: Automatic retry on API failure with fallback options
- **Smart fallback**: Extracts tweet content when conversion service is unavailable
- **SPA compatible**: Works with X.com's single-page navigation

### Installation

#### Method 1: GreasyFork (Recommended)

1. Install [Tampermonkey extension](https://www.tampermonkey.net/)
2. Visit the [GreasyFork script page](https://greasyfork.org/en/scripts/566521-x-to-markdown-copier)
3. Click Install

#### Method 2: GitHub

1. Install [Tampermonkey extension](https://www.tampermonkey.net/)
2. Clone this repo or download `x-to-markdown.user.js`
3. In Tampermonkey, select "Add new script" and paste the code
4. Save

### Usage

| Action | Description |
|--------|-------------|
| Left click button | Copy as Markdown |
| Right click button | Show format selection menu |
| `Ctrl+M` / `Cmd+M` | Use keyboard shortcut |

#### Format Options

- **Markdown (with links)**: Complete Markdown with link references
- **Pure Markdown**: Removes footer sources
- **Plain text**: Text only, removes all links

### Configuration

Configure at the top of the script:

```javascript
const CONFIG = {
    primaryApi: 'https://r.jina.ai/',
    fallbackApis: ['https://r.jina.ai.v1-ext.tech/'],
    timeout: 15000,
    maxRetries: 2,
    defaultFormat: 'markdown',
    shortcutKey: 'M',
    debug: false
};
```

### FAQ

**Q: Why does copy fail?**
A: Check your network connection or try refreshing. If it continues to fail, the conversion service may be temporarily unavailable - the script will use fallback mode.

**Q: Shortcut not working?**
A: Make sure you're on a tweet detail page and the focus is on the page, not an input box.

**Q: Button not appearing?**
A: Ensure you're on a tweet detail page (URL format: `x.com/user/status/123`).

### Tech Stack

- JavaScript (ES6+)
- Tampermonkey API
- Jina AI Reader API

### License

MIT License
