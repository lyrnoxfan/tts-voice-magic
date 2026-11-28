<div align="center">

# 声音魔法师 · tts-voice-magic

**把文字变成自然语音的免费在线 TTS 服务，一个 Cloudflare Worker 全部搞定。**

[![Language](https://img.shields.io/badge/language-JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Platform](https://img.shields.io/badge/platform-Cloudflare%20Workers-F38020?logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

</div>

---

## 简介

声音魔法师（tts-voice-magic）是一个部署在 **Cloudflare Workers** 上的轻量文本转语音服务。它把「网页界面」和「HTTP 接口」打包在同一个 Worker 里：访问根路径即可使用可视化的文字转语音页面，同时对外提供兼容 OpenAI TTS 格式的 `/v1/audio/speech` 接口。语音合成基于 **Microsoft Edge TTS** 引擎，支持 20 种中文音色与多种语音风格，无需自建服务器、无需注册即可使用。

## ✨ 功能特性

- 🎙️ **20 种中文音色**：13 种女声（晓晓、晓伊、晓辰……）+ 7 种男声（云希、云扬、云健……），覆盖温柔、甜美、沉稳、磁性等多种风格。
- 🎭 **11 种语音风格**：通用、智能助手、聊天、客服、新闻播报、亲切、平静、愉快、温和、抒情、严肃。
- 🎛️ **细粒度参数**：支持语速（0.5–2.0）、音调（-50–50）、音量调节。
- ⏱️ **多段与停顿**：按换行分段合成并自动拼接；行尾可用 `[毫秒数]` 标记插入停顿。
- 📥 **在线试听与下载**：生成后可直接在页面播放，或下载为 MP3（`audio-24khz-48kbitrate-mono-mp3`）。
- 🔗 **OpenAI TTS 兼容接口**：`POST /v1/audio/speech`，返回 `audio/mpeg` 音频流，可接入现有 OpenAI TTS 客户端。
- 📱 **响应式界面**：单文件 HTML/CSS/JS 前端，桌面端与移动端自适应。
- 🔐 **内置访问控制与限额**：服务端 Bearer 密钥或来源白名单校验，按 IP 限流。

## 🧱 技术栈 / 架构

| 层 | 说明 |
|----|------|
| 运行时 | Cloudflare Workers（`nodejs_compat`，兼容日期 `2024-01-15`） |
| 语言 | JavaScript（入口 `index.js`） |
| 语音引擎 | Microsoft Edge TTS（SSML 请求 + 返回 MP3） |
| 前端 | 内嵌 HTML5 + CSS3 + 原生 JavaScript，无构建步骤 |
| 限流存储 | Cloudflare KV（绑定 `TTS_RATE_LIMIT`，失败时回退进程内计数） |
| 配置 | `wrangler.toml` |

> 请求链路：页面/客户端 → Worker `fetch` → 校验来源或 Bearer 密钥 → 按 IP 检查配额 → 调用 Edge TTS 生成 MP3 → 返回音频。

## 🚀 快速开始 / 构建

项目为单一 Worker，**无 npm 依赖、无需打包构建**，使用 Cloudflare 官方 CLI `wrangler` 开发与部署。

**环境要求**：Node.js 与 npm；部署到线上需要 Cloudflare 账号。

```bash
# 1. 安装 wrangler CLI
npm install -g wrangler

# 2. 登录 Cloudflare
wrangler login

# 3. 本地开发（默认 http://localhost:8787）
wrangler dev

# 4. 部署到 Cloudflare Workers
wrangler deploy
```

**配置密钥与 KV（可选，用于启用访问控制与跨实例限流）**：

```bash
# 设置服务端调用密钥（对应 index.js 中的 env.TTS_API_KEY）
wrangler secret put TTS_API_KEY

# 若尚未绑定 KV，可创建命名空间并把返回的 id 填入 wrangler.toml 的 TTS_RATE_LIMIT
wrangler kv namespace create TTS_RATE_LIMIT
```

## 📡 API 使用

`POST /v1/audio/speech`

**访问控制**：浏览器调用需来自白名单 Origin/Referer（默认 `tts.lyrnox.com`、`ts.lyrnox.com`）；服务端调用需携带 `Authorization: Bearer <TTS_API_KEY>`。不满足返回 `401`，超出限额返回 `429`。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `input` | string | — | 要合成的文本（必填，单次上限 5000 字符） |
| `voice` | string | `zh-CN-XiaoxiaoNeural` | 音色 |
| `speed` | number | `1.0` | 语速（0.5–2.0） |
| `pitch` | string | `"0"` | 音调（-50–50，单位 Hz） |
| `volume` | string | `"0"` | 音量 |
| `style` | string | `"general"` | 语音风格 |

**限额**：默认每 IP 每分钟最多 10 次请求、累计 20000 字符（KV 计数，跨实例生效）。

```bash
curl -X POST "https://your-worker.workers.dev/v1/audio/speech" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TTS_API_KEY" \
  -d '{
    "input": "你好，这是一个测试",
    "voice": "zh-CN-XiaoxiaoNeural",
    "speed": 1.0,
    "pitch": "0",
    "style": "general"
  }' \
  --output speech.mp3
```

## 📂 目录结构

```
.
├── index.js        # Worker 入口：内嵌页面模板 + Edge TTS 合成与 API 逻辑
├── wrangler.toml   # Cloudflare Workers 配置（入口、兼容性、KV 限额绑定）
├── LICENSE         # MIT 许可证
└── README.md       # 项目说明
```

## 📄 许可 / 致谢

本项目采用 **MIT License** 发布，版权归 © 2025 一只会飞的旺旺 所有，详见 [LICENSE](LICENSE)。

致谢：

- **Microsoft Edge TTS** —— 提供语音合成能力
- **Cloudflare Workers** —— 提供无服务器运行平台
- 参考项目：[pyvideotrans/tts-pyvideotrans2](https://github.com/pyvideotrans/tts-pyvideotrans2)

---

**让文字开口说话，让创意更有声音！** 🎵
