<div align="center">

# Codex Proxy

### 🚀 Let Codex CLI use ANY LLM — cost down 30-50x

**让 Codex CLI 用任意大模型，成本直降 30-50 倍**

[![Node.js](https://img.shields.io/badge/Node.js-18+-green)](https://nodejs.org)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)
[![No Dependencies](https://img.shields.io/badge/Dependencies-0-brightgreen)]()

---

**DeepSeek · 智谱 GLM · Qwen · NVIDIA NIM · Ollama · vLLM · 任何 OpenAI 兼容 API**

</div>

---

## 💡 一句话

Codex CLI 只认 Responses API，其他模型只认 Chat Completions API —— 这个 proxy 帮你实时翻译，零配置即用。

## 💰 省多少

| 模型 | 每百万 token | 相比官方 |
|------|-------------|---------|
| GPT-5.5（OpenAI 官方） | $15-30 | 基准 |
| **DeepSeek V4 Pro** | ¥2-4（~$0.3-0.6） | **便宜 30-50x** |
| **GLM-5.1（NVIDIA NIM 免费）** | $0 | **免费** |
| **Qwen3-Coder（NIM 免费）** | $0 | **免费** |
| **本地 Ollama** | $0 | **免费** |

> 🔑 核心功能不受影响：Codex 的工具调用、沙盒、上下文管理都在客户端，proxy 只做协议翻译。

## ✨ 为什么选这个

| 特性 | 本项目 | 其他 proxy |
|------|--------|-----------|
| 协议翻译 Responses ↔ Chat | ✅ | ✅ |
| 流式 SSE 双向翻译 | ✅ | ✅ |
| Tool calls 完整支持 | ✅ | ✅ |
| Reasoning/thinking 链保留 | ✅ | 部分 |
| **消息压缩（长上下文自动裁剪）** | ✅ | ❌ |
| **工具过滤（弱模型去掉重工具）** | ✅ | ❌ |
| **模型自动降级（fallback）** | ✅ | ❌ |
| **模型能力探测（thinking/tools）** | ✅ | ❌ |
| **HTTP 代理隧道（中国大陆可用）** | ✅ | ❌ |
| **请求体大小保护** | ✅ | ❌ |
| 零依赖（纯 Node.js） | ✅ | 需 Flask/requests |
| Docker 支持 | ✅ | ❌ |

## 🚀 快速开始

### 1. 克隆

```bash
git clone https://github.com/chenyuan19920509-alt/codex-proxy.git
cd codex-proxy
```

### 2. 配置

```bash
cp .env.example .env
# 编辑 .env，填入你的 API Key 和上游地址
```

或者一键安装：

```bash
./scripts/install.sh
```

### 3. 启动代理

```bash
# 方式 A：脚本启动（推荐）
./scripts/proxy-ctl start

# 方式 B：直接启动
node proxy.js

# 方式 C：Docker
docker build -t codex-proxy . && docker run -p 4446:4446 --env-file .env codex-proxy
```

### 4. 配置 Codex

编辑 `~/.codex/config.toml`（或 `$CODEX_HOME/config.toml`）：

```toml
model_provider = "custom"
model = "deepseek-v4-pro"

[model_providers.custom]
name = "DeepSeek via codex-proxy"
base_url = "http://127.0.0.1:4446/v1"
env_key = "DEEPSEEK_API_KEY"
wire_api = "responses"
requires_openai_auth = true
```

### 5. 开用

```bash
codex
```

## 🔧 常用上游配置

### DeepSeek

```bash
# .env
PROXY_UPSTREAM=https://api.deepseek.com
PROXY_API_KEY=sk-your-deepseek-key
PROXY_MODEL=deepseek-v4-pro
```

### 智谱 GLM（BigModel）

```bash
PROXY_UPSTREAM=https://open.bigmodel.cn/api/paas/v4
PROXY_API_KEY=your-glm-key
PROXY_MODEL=glm-4-plus
```

### NVIDIA NIM（免费！）

```bash
PROXY_UPSTREAM=https://integrate.api.nvidia.com/v1
PROXY_API_KEY=nvapi-your-key
PROXY_MODEL=z-ai/glm-5.1
```

### 本地 Ollama

```bash
PROXY_UPSTREAM=http://localhost:11434/v1
PROXY_API_KEY=ollama
PROXY_MODEL=qwen3:32b
```

### 中国大陆需要代理？

```bash
PROXY_OUTBOUND=http://127.0.0.1:7897
```

Proxy 会通过 HTTP CONNECT 隧道连接上游，无需系统级代理。

## 📖 配置参考

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `PROXY_PORT` | 监听端口 | `4446` |
| `PROXY_UPSTREAM` | 上游 API 地址 | 必填 |
| `PROXY_API_KEY` | 上游 API Key | 必填 |
| `PROXY_MODEL` | 模型标识 | 必填 |
| `PROXY_MAX_BODY_TOKENS` | 最大 token 预算 | `262144` |
| `PROXY_OUTBOUND` | 出站 HTTP 代理 | 空（直连） |
| `PROXY_CONCURRENT` | 最大并发请求数 | `6` |
| `REMOVE_TOOLS` | 强制移除的工具 | `apply_patch,spawn_agent,...` |
| `PROXY_FALLBACK` | 降级模型（逗号分隔） | 空 |

**优先级**：环境变量 > `~/.config/codex-proxy/config` > `.env` > 代码默认值

## 🛠️ 核心功能详解

### 消息压缩

Codex 会把 AGENTS.md、项目文件等塞进 system prompt，导致请求体动辄 200KB+。
Proxy 根据 `PROXY_MAX_BODY_TOKENS` 自动：
- 裁剪过长的 instructions
- 保留最近 6 条对话，丢弃更早的
- 始终保留 system 消息和 tool 消息

### 工具过滤

弱模型（如免费模型、小参数模型）经常无法正确使用 Codex 的全部工具。
Proxy 自动：
- 始终移除 `apply_patch`（弱模型格式差，用 read/write 更可靠）
- 当 `MAX_BODY_TOKENS < 16000` 时，自动移除 agent 管理工具（spawn_agent 等）
- 可通过 `REMOVE_TOOLS` 自定义黑名单

### 模型降级

```bash
PROXY_FALLBACK=deepseek-v4-flash,qwen3:14b
```

主模型 5xx/429 时，自动切换到备选模型，无需重启。

### 模型探测

启动时自动探测上游模型的 `reasoning_content` 和 `tool_calls` 能力，
据此调整协议翻译策略。`/health` 端点可查看探测结果。

### HTTP 代理隧道

设置 `PROXY_OUTBOUND=http://host:port` 后，proxy 会通过 HTTP CONNECT
建立 TLS 隧道，不需要系统级代理设置。中国大陆用户必备。

## 🐛 踩坑指南

<details>
<summary><b>⚠️ Codex 报 <code>wire_api = "chat" is no longer supported</code></b></summary>

Codex v0.130+ 强制要求 `wire_api = "responses"`。必须通过本 proxy 做协议翻译，不能直连 Chat Completions API。

</details>

<details>
<summary><b>⚠️ Codex 报 <code>Model metadata not found</code></b></summary>

在 `config.toml` 加模型元数据：

```toml
[model_metadata."deepseek-v4-pro"]
context_length = 131072
can_stream = true
supports_tools = true
supports_vision = false
```

</details>

<details>
<summary><b>⚠️ 大请求超时 / ETIMEDOUT</b></summary>

Codex 初始化时可能发 200KB+ 的请求。降低 `PROXY_MAX_BODY_TOKENS` 可触发自动裁剪：

```bash
PROXY_MAX_BODY_TOKENS=32000
```

</details>

<details>
<summary><b>⚠️ 中国大陆连不上上游</b></summary>

设 `PROXY_OUTBOUND` 指向你的本地代理（Clash/V2Ray 等）：

```bash
PROXY_OUTBOUND=http://127.0.0.1:7897
```

</details>

<details>
<summary><b>⚠️ Codex 收到 "Ready." 而非真实回复</b></summary>

确保 proxy.js 版本 >= 2026-05-15，此版本修复了 Responses API 字符串 input 被误判为空请求的 bug。

</details>

## 📁 项目结构

```
codex-proxy/
├── proxy.js              # 代理主程序（零依赖，纯 Node.js）
├── scripts/
│   ├── install.sh        # 一键安装脚本
│   └── proxy-ctl         # 启动/停止/重启/状态/日志
├── models/
│   └── template.conf     # 配置模板
├── Dockerfile            # Docker 容器
├── .env.example          # 环境变量模板
└── README.md
```

## 🤝 贡献

欢迎 PR、Issue、讨论！

## 📄 许可证

MIT
