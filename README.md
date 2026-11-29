# LKAPI

> 本地运行的 LLM API 网关 · 协议转换 · 请求可观测 · 知识服务

![version](https://img.shields.io/badge/version-0.4.5-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey)
![stack](https://img.shields.io/badge/Tauri%202%20%2B%20Rust%20%2B%20React%2019-000000)

LKAPI 是一个跑在本机的 LLM API 网关桌面应用。它把 OpenAI、Anthropic、Gemini、Ollama 等不同上游的协议统一转换成一套 OpenAI 兼容接口，供 ChatBox、NextChat、Codex、Claude Code、Qwen Code、OpenAI SDK 等下游客户端直接使用。

它不只是一个转发器：每一次请求的完整请求体、模型参数、工具调用、Token 消耗、响应耗时和网关路由都会被记录下来；请求在转发前会经过安全审计引擎，敏感信息、可疑工具调用和外联行为可被识别、脱敏或阻断。你终于能看清 AI 对话到底在说什么、发了什么、花了多少。

> 数据兼容：升级时自动保留渠道、密钥、日志与知识库。迁移前生成 `lkapi.db.pre-upgrade-*` 备份（保留最近 3 份）；迁移失败时原库以 `lkapi.db.broken-*` 隔离保留，不会静默删库。

**相关链接**

- 代码仓库：[https://github.com/lkk0205/LKAI-API](https://github.com/lkk0205/LKAI-API)
- 网盘下载：[https://pan.quark.cn/s/b6a134a77efa](https://pan.quark.cn/s/b6a134a77efa)
- 配套技能包：[https://github.com/lkk0205/LKAPI-skills](https://github.com/lkk0205/LKAPI-skills)
- 可配合 [WaLiCode](https://walicode.xiaofuge.cn/) 使用

---

## 目录

1. 项目简介
2. 功能地图
3. 系统架构
4. 技术栈
5. 快速开始
6. 功能详解
7. HTTP 接口
8. 部署形态
9. 数据存储与迁移
10. 项目结构
11. 本地开发与构建
12. 版本与发布
13. 常见问题
14. 安全与隐私
15. License

---

## 1. 项目简介

### 1.1 它解决什么问题

日常使用 AI 工具时，通常会遇到这些问题：

- 每个供应商一套 API：OpenAI 一套、Claude 一套、Gemini 又一套，客户端要分别配置。
- 多个 API Key 散落在各个工具里，谁在用、用了多少、花在哪，完全不清楚。
- 只想在本地用 Ollama，但很多客户端只认 OpenAI 接口。
- 想接 Codex、Claude Code 这类 CLI 工具，却不想把真实密钥直接写进配置文件。
- 聊天记录和提示词里可能带着密钥、Token、私有路径，直接发出去没有第二道防线。
- 想让 AI 读取本地资料，但不想把文档上传到第三方知识库。

LKAPI 用一个本地 HTTP 服务把这些事情收拢到一处：下游只认 LKAPI 的地址和 `sk-lkapi-*` 密钥，上游的供应商、密钥、协议、配额和故障切换全部由网关管理。

### 1.2 设计取向

- **本地优先**：渠道、密钥、日志、知识库都保存在本机 SQLite，不依赖云端账号。
- **协议不是硬编码点对点**：内置编解码层，在 Chat Completions、Responses、Anthropic Messages、Gemini、Ollama 之间做双向转换，包含 SSE 流式事件桥接。
- **默认不打扰**：安全审计默认只记录，不改变请求；需要时再切到警告、脱敏或阻断。
- **每一笔都有账**：日志、用量、Token、延迟、客户端名称、Trace ID 全部落库，可按密钥、渠道、模型、日期检索。
- **可进可退**：桌面应用开箱即用；需要部署到服务器时，可编译无界面的 `lkapi-web`。

---

## 2. 功能地图

| 模块 | 能力 |
| :--- | :--- |
| 仪表盘 | 请求统计、Token 消耗、渠道状态、服务可用率、平均延迟、Token 热力图、快捷入口 |
| 渠道 | 多供应商预设、协议与 Base URL、模型列表与映射、优先级 + 权重负载均衡、多密钥、超时、连通性探测 |
| 账号渠道 | Codex、Antigravity（Gemini）、Grok、Kimi Code、Qoder、WorkBuddy 的 OAuth / 设备码登录，账号池、配额、模型同步、维护与重置额度 |
| 密钥 | 生成 `sk-lkapi-*` 本地密钥、配额限制、启用/禁用、删除确认、按密钥授权 RAG / Wiki 访问 |
| 用量 | API、Codex、Claude Code 等客户端的接入配置指引与用量视图 |
| 日志 | 完整请求体、响应、工具调用、Token（含缓存 Token）、推理强度、响应状态、耗时、客户端、Trace ID、流式分段；多条件搜索筛选 |
| 安全审计 | 25 条内置规则、6 级风险、0–100 评分、只审计/警告/脱敏/阻断四种策略、请求与响应双向扫描、自定义黑白名单 |
| 服务 · RAG | 多知识库、文件/目录/Git/URL 导入、PDF 与扫描件 OCR、代码感知切片、向量 + FTS5 混合检索、带引用的 RAG 问答、索引管理、按密钥授权 |
| 服务 · Wiki | 项目化知识空间、源资料摄入、页面与知识图谱、搜索与问答、会话与队列、标签、zip 备份导入导出、图片资产 |
| 服务 · Link | 把本地软件能力经 CLI / HTTP / MCP / 脚本桥 / UI 自动化连接器封装为 MCP 工具；OpenAPI 导入、高危操作确认、工具扫描 |
| 服务 · MCP | `/mcp`、`/mcp/sse` 端点，暴露 RAG、Wiki、软件工具；独立 Bearer Token |
| 服务 · Skills | 即装即用的 Agent 技能包，经 MCP 连接本地知识服务 |
| 服务 · Prompt 模板 | 内置模板种子与增删改管理，供下游复用 |
| 设置 | 安全审计 / 服务配置 / 通用设置 / 界面设置 / 重试策略五个 Tab；主题、托盘、开机自启、失败重试 |
| 自动更新 | 启动检查 `latest.json`、签名校验、静默安装、升级前数据库备份 |
| 语义缓存 | 可选开关（默认关闭），精确哈希命中 + 向量相似命中，TTL 过期清理 |

---

## 3. 系统架构

### 3.1 整体结构

```mermaid
flowchart LR
  subgraph D["下游客户端"]
    D1["ChatBox / NextChat"]
    D2["Codex / Claude Code"]
    D3["OpenAI SDK / LangChain"]
  end

  subgraph G["LKAPI 本地网关"]
    H["Axum HTTP 服务"]
    A["API Key 鉴权 + 配额"]
    S["安全审计引擎"]
    R["路由计划 / 负载均衡"]
    C["协议编解码 / SSE 桥接"]
    L[("SQLite")]
  end

  subgraph U["上游供应商"]
    U1["API Key 渠道"]
    U2["账号渠道 OAuth"]
    U3["本地 Ollama / 自定义"]
  end

  D1 --> H
  D2 --> H
  D3 --> H
  H --> A
  A --> S
  S --> R
  R --> C
  C --> U1
  C --> U2
  C --> U3
  H --> L
```

### 3.2 一次请求的链路

1. 下游带上 `Authorization: Bearer sk-lkapi-...` 调用 `/v1/chat/completions` 等端点。
2. 网关校验密钥、启用状态与配额，标准化 `X-Request-Id`（也接受 `Wali-Trace-Id`），并回显响应头。
3. 安全审计引擎扫描请求体：密钥、私钥、JWT、Cookie、`.env`、`~/.ssh`、零宽字符、可疑命令、外联域名等；按策略决定放行、警告、脱敏或阻断。
4. 路由计划根据模型、协议能力、渠道/账号状态、优先级、权重与健康探测结果选出候选，必要时做模型映射。
5. 编解码层把入站协议转换为上游原生协议；流式请求逐帧转换 SSE 事件，工具调用参数、推理内容与用量字段一并搬运。
6. 上游响应回传，同时落库：请求、响应、Token、耗时、路由、审计结论、客户端名称。
7. 若上游失败，按重试策略在候选之间切换；响应侧同样会做一次安全扫描。

### 3.3 协议转换矩阵

入站与上游不是固定点对点，编解码注册表会按“下游要什么、上游会什么”组合转换路径。

| 下游入口 | 可落到上游的协议 |
| :--- | :--- |
| `POST /v1/chat/completions` | OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini、Ollama |
| `POST /v1/messages` | Anthropic Messages、OpenAI Chat Completions、OpenAI Responses |
| `POST /v1/responses` | OpenAI Responses 原生，或转换到 Chat Completions / Anthropic Messages / Gemini |
| `POST /v1/completions` | OpenAI Completions（legacy）及兼容上游 |

转换覆盖：系统提示、多轮消息、图片/文件块、工具定义与工具调用、工具结果、推理/思考字段、流式增量、结束原因、用量统计。部分上游不返回用量时，网关会用本地分词器估算，并在日志中标注用量来源。

### 3.4 路由与负载均衡

- **候选来源**：启用中的 API Key 渠道与账号渠道；账号渠道可按设置优先于普通渠道。
- **选择策略**：优先级优先，同优先级按权重分配；支持同协议优先，减少不必要的转换。
- **模型映射**：渠道级与账号级都可配置模型映射；下游请求一个模型名，网关映射到上游实际模型。
- **多密钥**：单渠道可挂多把上游 Key，按权重轮转与失败切换。
- **健康与探测**：渠道可探测首个模型、记录可用率与最近失败；超时可单独配置。
- **失败重试**：在设置中配置重试次数、退避与可重试错误；流式请求在未产出内容前可切换候选。

---

## 4. 技术栈

| 层 | 技术 |
| :--- | :--- |
| 前端 | React 19、TypeScript 5.8、Vite 7、Tailwind CSS 4、React Router 7、Zustand 5、TanStack Query 5 |
| UI | shadcn/ui 风格组件、Lucide Icons、React Markdown + rehype-sanitize、语法高亮 |
| 后端 | Rust 2021、Tauri 2、Axum 0.8、Tokio、Tower / tower-http |
| 数据 | SQLite + SQLx 0.8（50+ 增量迁移）、tauri-plugin-store 配置 |
| HTTP | Reqwest 0.12、Futures、async-stream，完整 SSE 流式转发 |
| 协议 | 自研 codec：Chat Completions / Responses / Anthropic Messages / Gemini / Ollama / Qoder |
| 知识库 | pdf-extract、pdfium-render（PDF 渲染与 OCR）、tree-sitter（TS/JS/Python/Rust/Go/Java 代码切片）、tiktoken-rs、FTS5 |
| 鉴权与加密 | OAuth2 5、Argon2id（Web 管理面板）、RSA / AES-CBC / MD5（Qoder COSY 签名） |
| 可观测 | tracing / tracing-appender、请求日志、OTLP 导出模块 |
| 构建发布 | pnpm、Cargo、tauri-action、NSIS、deb / AppImage / rpm、minisign 更新签名 |

---

## 5. 快速开始

### 5.1 安装

从 [GitHub Releases](https://github.com/lkk0205/LKAI-API/releases) 或[网盘](https://pan.quark.cn/s/b6a134a77efa)下载对应平台安装包：

- Windows：NSIS 安装包
- Linux：deb / AppImage / rpm
- macOS：仓库未在官方流水线产出，需从源码构建

### 5.2 四步跑通

1. **配置渠道**：打开「渠道」→ 新建渠道 → 选择供应商预设（OpenAI、DeepSeek、Claude、Gemini、通义、智谱、Moonshot、豆包、Ollama 或自定义）→ 填入 Base URL 与上游 API Key → 保存 → 点「测试」验证连通性。
2. **创建密钥**：「密钥」→ 新建 → 设置名称与配额 → 生成 `sk-lkapi-*` → 复制。
3. **确认服务地址**：侧边栏「服务状态」显示实际监听地址，例如 `http://127.0.0.1:53128`。端口可在「设置 → 服务配置」修改，`0` 表示随机端口；改完需重启服务。
4. **下游接入**：Base URL 填 `http://127.0.0.1:{port}/v1`，API Key 填刚创建的 `sk-lkapi-...`。

### 5.3 下游接入示例

**健康检查**

```bash
curl http://127.0.0.1:{port}/health
```

**OpenAI 兼容聊天**

```bash
curl http://127.0.0.1:{port}/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-lkapi-xxxxxxxx" \
  -d '{
    "model": "gpt-4.1-mini",
    "messages": [{"role": "user", "content": "你好，介绍一下你自己"}],
    "stream": true
  }'
```

**OpenAI SDK（Python）**

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:{port}/v1",
    api_key="sk-lkapi-xxxxxxxx",
)

resp = client.chat.completions.create(
    model="gpt-4.1-mini",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.choices[0].message.content)
```

**Claude Code（Anthropic Messages 入口）**

```bash
export ANTHROPIC_BASE_URL="http://127.0.0.1:{port}"
export ANTHROPIC_AUTH_TOKEN="sk-lkapi-xxxxxxxx"
```

> 注意：OpenAI 兼容客户端通常要带 `/v1`；Anthropic 客户端使用根地址，网关会命中 `/v1/messages`。

---

## 6. 功能详解

### 6.1 渠道管理

渠道是网关向上游取数的基本单位。

- **供应商预设**：按“国际 / 国内 / 本地 / 自定义”分组，内置常见供应商的 Base URL、默认模型与鉴权方式；模型建议带校验日期与来源，避免推荐过时模型。
- **协议形态**：OpenAI 兼容、Anthropic、Gemini、Ollama、自定义；可分别配置原生端点（Chat Completions / Responses / Messages / Ollama Chat）。
- **模型管理**：静态模型列表 + 从上游 `/models` 同步；可手工增删。
- **模型映射**：渠道级别把下游模型名映射到上游模型名；数组目标可按请求抽样，用于灰度或分流。
- **负载均衡**：优先级 + 权重；同优先级按权重分配。
- **多密钥**：一个渠道可配置多把上游 Key，支持启用/禁用与权重轮转。
- **健康探测**：探测首个模型、记录最近探测结果、可用率与服务状态。
- **超时**：渠道级请求超时，避免单个慢上游拖住整个网关。
- **测试**：保存前可用草稿测试；保存后可随时复测。

### 6.2 账号渠道（OAuth）

除了填 API Key，LKAPI 还可以把“账号登录态”当成一种上游渠道。

| 供应商 | 登录方式 | 说明 |
| :--- | :--- | :--- |
| Codex | 浏览器回调 PKCE，也支持设备码 | 支持导入/导出、配额展示、重置额度 |
| Antigravity（Gemini） | 浏览器回调 PKCE | 支持配额展示 |
| Grok | 设备码 | 账号池 |
| Kimi Code | 设备码（RFC 8628） | 账号池 |
| Qoder | 设备码 | 支持导入 |
| WorkBuddy | 设备码 | 账号池 |

能力包括：多账号管理、账号排序、配额与额度显示、模型同步、模型映射、维护任务、重置额度操作记录。账号渠道与 API Key 渠道共用同一套路由与日志体系，下游不需要感知差异。

### 6.3 密钥管理

- 为下游生成 `sk-lkapi-*` 格式的本地密钥，上游真实 Key 不暴露给客户端。
- 支持配额限制、启用/禁用、删除二次确认。
- 可按密钥授权 RAG / Wiki 访问：没有授权的密钥无法调用知识库接口。
- 密钥在界面中只显示掩码（保留前 4 后 4 字符，短密钥整体打码）。

### 6.4 仪表盘与用量

- **仪表盘**：今日请求、今日 Token、活跃渠道、密钥数量、总请求、总 Token、平均延迟、渠道可用率、Token 热力图。
- **用量页**：按模型/渠道/密钥查看消耗趋势，并提供 API、Codex、Claude Code 等客户端的接入配置指引。

### 6.5 请求日志与可观测

每条日志记录：

- 请求体、响应体、模型参数、工具定义与工具调用
- 输入 / 输出 / 缓存 Token，推理强度（reasoning effort），用量来源（上游返回或本地估算）
- 状态码、耗时、首字延迟、流式分段
- 渠道 / 账号、路由候选、模型映射结果
- 客户端名称、Trace ID、请求 ID
- 安全审计结论与处理动作

支持按关键词、密钥、渠道、模型、日期范围筛选；详情页分为对话构成、工具标签、请求参数、网关路由、原始 JSON 等视图。

### 6.6 安全审计中心

**检测范围**

- 敏感信息泄露：API Key、私钥、JWT、Cookie、Bearer Token
- 敏感文件路径：`~/.ssh`、`.env`、云凭据目录
- Unicode 隐写：零宽字符、方向控制字符
- 可疑工具调用：`curl` 外联、管道上传
- 网络风险：公网 IP 探测、webhook / 隧道域名
- 追踪像素与风控指纹上下文

**风险等级与评分**

`clean` / `info` / `low` / `medium` / `high` / `critical`，综合评分 0–100。

**策略模式**

| 模式 | 行为 |
| :--- | :--- |
| 只审计 | 只记录，不影响请求（默认） |
| 警告 | 记录并在界面提示 |
| 脱敏 | 转发前替换敏感字段 |
| 阻断 | 直接拒绝高风险请求 |

**规则与配置**

- 内置 25 条风险规则
- 自定义黑白名单：域名、工具、路径、关键词
- 独立开关：Unicode 隐写检测、工具/命令风险、外联/追踪风险、严重风险强制阻断
- 请求侧与响应侧都扫描；响应侧发现会并入审计结论，等级取高
- 日志列表显示安全等级 Badge，详情页展示风险摘要、评分、处理动作与脱敏证据

### 6.7 服务能力

#### RAG 知识库

- 多知识库管理；每个库可独立配置嵌入模型、批次大小、检索参数与预算。
- 导入来源：本地文件、本地目录、Git 仓库、URL。
- 支持 40+ 种文本格式：Markdown、TXT、日志、Rust / Go / Python / TS / JS / Java / C / C++ / C# / PHP / Swift / Kotlin / Ruby 等源码，JSON / YAML / TOML / XML / HTML / CSV / PDF 等。
- PDF 支持文本抽取；扫描件可走 VLM OCR（pdfium 渲染页面后交给视觉模型）。
- 代码感知切片：tree-sitter 解析符号边界，切片带符号元数据。
- 检索：向量相似度 + SQLite FTS5 全文检索的混合召回，支持重排与预算控制。
- 问答：基于检索内容生成回答并返回来源引用；对话历史可查、可清空。
- 索引：构建、重建、删除、状态查看；导入有安全校验（URL scheme 白名单、重定向校验、凭证不拼进 URL）。
- 可通过 MCP 暴露给 Agent，也可通过 `/api/kb/*` 由管理员或已授权密钥调用。

#### Wiki 知识空间

- 以“项目”为单位组织知识：源资料（文件 / URL / 目录）、页面、标签、知识图谱。
- 摄入后可程序化归组（按类型分组，零 Token 消耗）或 LLM 智能归组（消耗 Token）。
- 支持页面阅读与编辑、搜索、基于知识空间的问答、会话记录、摄入队列状态。
- 备份：整项目导出/导入 zip，包含 raw 与 assets 图片目录。
- 图片资产使用随机 token 路径，`<img>` 可直接加载；token 即凭证，不记访问日志。
- PDF 支持 OCR；问答可配置推理强度与温度。

#### Link 软件对接

把本地软件的操作能力变成 AI Agent 可调用的 MCP 工具：

- 连接器：通用 CLI、通用 HTTP、通用 MCP、脚本桥、UI 自动化、CliHub、微信等。
- 实例管理：安装/扫描/启用/禁用，按实例暴露工具。
- OpenAPI 导入：把 HTTP 接口描述转成可调用工具。
- 高危操作确认：桌面端弹窗二次确认。
- 工具扫描与审批记录。

#### MCP 服务

- 端点：`/mcp`、`/mcp/`、`/mcp/sse`。
- 鉴权：`LKAPI_MCP_TOKEN` 或已授权 API Key；MCP 客户端不会获得管理面权限。
- 工具覆盖：RAG 语义搜索、RAG 问答、知识库列表/统计/创建/更新/删除、文档上传/删除/列表/读取、索引构建、来源导入；Wiki 搜索、问答、图谱；以及 Link 暴露的软件工具。

#### Skills

即装即用的 Agent 技能包，通过 MCP 协议连接 LKAPI 本地知识服务。安装后在 WaLiCode、Codex、Claude Code 等客户端重启即可加载，首次使用会引导填写 MCP 地址。

仓库：[https://github.com/lkk0205/LKAPI-skills](https://github.com/lkk0205/LKAPI-skills)

#### Prompt 模板

内置模板种子（空表时写入），支持新增、编辑、删除，供下游应用或 Agent 复用。

### 6.8 设置中心

Tab 切换式布局：

- **安全审计**：审计开关、策略模式、规则与黑白名单、检测项开关
- **服务配置**：监听地址、端口、重启服务、服务端点 Token 状态
- **通用设置**：开机自启、最小化到托盘、关闭到托盘、语言
- **界面设置**：深色 / 浅色 / 跟随系统
- **重试策略**：重试次数、退避、可重试状态码

其他设置包括语义缓存（默认关闭）与缓存清理。

### 6.9 自动更新与数据升级

- 启动 5 秒后静默检查 `https://github.com/lkk0205/LKAI-API/releases/latest/download/latest.json`。
- 有新版本时弹窗提示，可一键下载并静默安装；选择“稍后”后侧边栏保留红点。
- 安装包使用 minisign 签名，内置公钥校验；签名不匹配直接拒绝。
- 升级前自动备份数据库；行尾 checksum 差异自动修复；旧版本库可直接升级。
- 发布流水线会把 draft 转正并设为 latest，否则客户端检查不到新版本。

---

## 7. HTTP 接口

### 7.1 数据面（OpenAI / Anthropic 兼容）

| 方法 | 路径 | 说明 |
| :--- | :--- | :--- |
| POST | `/v1/chat/completions` | OpenAI Chat Completions，支持流式 |
| POST | `/v1/completions` | OpenAI Completions（legacy） |
| POST | `/v1/responses` | OpenAI Responses API |
| GET | `/v1/responses/{id}/events` | Responses 断线续传回放（按 offset 逐帧回放） |
| POST | `/v1/embeddings` | 嵌入 |
| GET | `/v1/models` | 模型列表 |
| POST | `/v1/images/generations` | 图像生成 |
| POST | `/v1/audio/transcriptions` | 语音转写 |
| POST | `/v1/audio/speech` | 语音合成 |
| POST | `/v1/messages` | Anthropic Messages API |
| POST | `/v1/messages/count_tokens` | Anthropic Token 计数 |
| GET | `/health` | 健康检查 |

全局请求体上限 50 MB；`/v1/messages` 与 `/v1/messages/count_tokens` 单独限制为 32 MB。

### 7.2 服务面与管理面

| 前缀 | 鉴权 | 说明 |
| :--- | :--- | :--- |
| `/api/kb/*` | `LKAPI_ADMIN_TOKEN` 或已授权 API Key | RAG 知识库 CRUD、文档、检索、问答、来源、索引 |
| `/api/wiki/*` | `LKAPI_ADMIN_TOKEN` 或已授权 API Key | Wiki 项目、源、页面、搜索、问答、图谱、会话、队列 |
| `/api/wiki/projects/{id}/assets/{token}/{file}` | token 即凭证 | Wiki 图片资产，免 Bearer |
| `/mcp`、`/mcp/`、`/mcp/sse` | `LKAPI_MCP_TOKEN` 或已授权 API Key | MCP 工具端点 |
| `/admin/api/auth/login` | 公开 | Web 管理面板登录 |
| `/admin/api/auth/logout`、`check`、`change-password`、`change-username` | 会话 Bearer | 管理面板认证 |
| `/admin/api/invoke` | 会话 Bearer + CSRF 头 | 管理面板命令分发 |
| `/admin/api/events` | 会话 Bearer | 管理面板事件流 |

Web 管理面板使用 `admin_users` 表 + Argon2id 哈希 + Bearer Token 会话（7 天 TTL），首次启动自动创建 `admin` 账号并生成 16 位随机临时密码，打印到 stdout 并写入数据目录的 `INITIAL_PASSWORD` 文件，登录后需立即修改。

---

## 8. 部署形态

### 8.1 桌面应用

适合个人本机使用：内置窗口、托盘、开机自启、文件对话框、系统浏览器 OAuth 回调。

### 8.2 Headless 服务（lkapi-web）

适合 Docker / 无显示 Linux / 服务器部署：

```bash
# 直接启动（start 为可选子命令）
lkapi-web --host 0.0.0.0 --port 8777 --data-dir /data

# 或显式指定
lkapi-web start --host 0.0.0.0 --port 8777 --data-dir /data
```

默认监听 `127.0.0.1`，默认端口 `8777`。

**流式日志修复子命令**

```bash
# 默认 dry-run，只报告不改库
lkapi-web repair-stream-logs --data-dir /data

# 确认后写库
lkapi-web repair-stream-logs --data-dir /data --apply

# 只改判状态（499 → 200），不补 Token
lkapi-web repair-stream-logs --data-dir /data --status-only

# 只补 Token 与响应内容，保留 499 状态
lkapi-web repair-stream-logs --data-dir /data --usage-only
```

> 执行前请停止使用同一数据目录的实例。SQLite 写事务需要独占锁，在线写入并行会导致双方 `SQLITE_BUSY`。

编译无桌面依赖的 headless 版本：

```bash
cd src-tauri
cargo build --release --bin lkapi-web --no-default-features
```

如需把前端管理面板静态资源内嵌进二进制，追加 `--features embed-web`，并确保仓库根目录的 `web/dist` 存在构建产物。

### 8.3 环境变量

| 变量 | 作用 |
| :--- | :--- |
| `LKAPI_SERVER_HOST` | headless 监听地址 |
| `LKAPI_SERVER_PORT` | headless 监听端口 |
| `LKAPI_DATA_DIR` | 数据目录（优先于平台默认目录） |
| `XDG_DATA_HOME` | Linux 数据目录回退 |
| `LKAPI_ADMIN_TOKEN` | `/api/kb`、`/api/wiki` 的管理员 Bearer Token |
| `LKAPI_MCP_TOKEN` | `/mcp*` 的独立 Bearer Token |
| `LKAPI_PUBLIC_URL` | 对外展示/生成配置时使用的公开地址 |
| `LKAPI_HIDE_WINDOW` | 启动时隐藏窗口（托盘常驻场景） |
| `LKAPI_TARGET_HOME` | 写入 Codex / Claude Code 等客户端配置时的目标用户目录 |
| `LKAPI_PDFIUM_PATH` | 指定 pdfium 动态库文件或所在目录 |
| `LKAPI_CODEX_CLIENT_VERSION` | 覆盖 Codex 客户端版本标识 |
| `LKAPI_ANTIGRAVITY_CLIENT_ID` / `LKAPI_ANTIGRAVITY_CLIENT_SECRET` | Antigravity OAuth 客户端凭据覆盖 |

> `LKAPI_ADMIN_TOKEN` 与 `LKAPI_MCP_TOKEN` 不应设置为相同值，否则 MCP 客户端会同时获得管理面权限。

---

## 9. 数据存储与迁移

### 9.1 位置

桌面端数据库位于系统应用数据目录（Tauri `app_data_dir`，标识 `lkapi.liangkun.cn`）：

- Windows：`%APPDATA%\lkapi.liangkun.cn\lkapi.db`
- Linux：`$XDG_DATA_HOME/lkapi.liangkun.cn/lkapi.db`，未设置时通常为 `~/.local/share/lkapi.liangkun.cn/lkapi.db`

headless 可用 `--data-dir` 或 `LKAPI_DATA_DIR` 指定。

同目录还可能包含：

- `lkapi.db.pre-upgrade-*`：迁移前快照，保留最近 3 份
- `lkapi.db.broken-*`：迁移失败时隔离的原库
- `INITIAL_PASSWORD`：Web 管理面板初始密码
- pdfium 动态库（如手动放置）
- Wiki 的 raw / assets 目录

### 9.2 迁移机制

- SQLx 增量迁移，当前共 53 个版本（001–053）。
- 启动顺序：连接 → 检查 schema 版本 → `VACUUM INTO` 生成一致性备份 → 行尾 checksum 容错修复 → 执行迁移。
- 迁移失败：原库连同 `-wal` / `-shm` 伴生文件整体重命名为 `lkapi.db.broken-<时间戳>`，保留现场。
- 旧产品名遗留库（`waliapi.db`、`xapi.db`）在启动时清理，不影响现有数据。
- 备份失败只记录日志，不阻断启动。

### 9.3 数据内容

渠道与账号、密钥与配额、请求日志与审计结果、用量统计、RAG 知识库与切片、Wiki 项目与页面、MCP 与软件实例、Prompt 模板、语义缓存、管理面板账号。

---

## 10. 项目结构

```text
lkai-api/
├─ src/                        前端
│  ├─ pages/                   仪表盘、渠道、账号渠道、密钥、日志、用量、服务、设置
│  ├─ components/              渠道表单、登录弹窗、日志审计、布局、更新检查等
│  ├─ lib/                     API 封装、常量、curl 生成、审计解析、运行时判断
│  ├─ hooks/ types/ assets/
│  └─ App.tsx main.tsx
├─ src-tauri/
│  ├─ src/
│  │  ├─ adaptor/              上游适配器（OpenAI / Claude / Gemini / DeepSeek / 自定义）
│  │  ├─ protocol/codec/       协议编解码与流式桥接
│  │  ├─ core/                 路由计划、调度、代理、流监管、协议边界
│  │  ├─ endpoint_executor/    端点执行器、SSE、用量估算、OpenCode 通道
│  │  ├─ server/               Axum 路由、处理器、管理面、请求关联 ID
│  │  ├─ auth_provider/        Codex / Gemini / Grok / Kimi / Qoder / WorkBuddy
│  │  ├─ services/             knowledge（RAG）、wiki、mcp、software（Link）
│  │  ├─ security/             扫描器、规则、脱敏、门禁
│  │  ├─ db/                   模型、仓储、迁移与备份
│  │  ├─ commands/             Tauri Commands（渠道、密钥、日志、设置、导入导出等）
│  │  ├─ lib.rs web_server.rs  桌面入口 / headless 入口
│  │  └─ semantic_cache.rs otlp_exporter.rs
│  ├─ migrations/              001–053 SQL 迁移
│  ├─ tests/                   集成测试（请求日志、用量、RAG、安全等）
│  ├─ resources/pdfium/        OCR 渲染动态库
│  ├─ Cargo.toml tauri.conf.json
├─ scripts/                    set-version / update-manifest / verify-updater-key / fetch-pdfium
├─ .github/workflows/          Release 流水线
├─ package.json vite.config.ts tsconfig.json
└─ README.md
```

---

## 11. 本地开发与构建

### 11.1 环境要求

- Node.js LTS
- pnpm 12（仓库使用 `pnpm-lock.yaml`）
- Rust stable（`x86_64-pc-windows-msvc` / `x86_64-unknown-linux-gnu`）
- Tauri 2 系统依赖：
    - Windows：WebView2、MSVC 构建工具
    - Linux：`libwebkit2gtk-4.1-dev`、`build-essential`、`libxdo-dev`、`libssl-dev`、`libayatana-appindicator3-dev`、`librsvg2-dev`、`patchelf`

### 11.2 常用命令

```bash
pnpm install          # 安装前端依赖
pnpm tauri dev        # 开发模式（Vite + Tauri）
pnpm build            # 仅构建前端（tsc + vite build）
pnpm tauri build      # 打包桌面应用
```

pdfium 是知识库 OCR 的运行时依赖，二进制不入库：

```bash
bash scripts/fetch-pdfium.sh            # 自动探测宿主平台
bash scripts/fetch-pdfium.sh --dev      # 同时复制到 target/debug/pdfium 供 tauri dev 使用
bash scripts/fetch-pdfium.sh --platform win-x64
```

无法运行脚本时，可手动下载并放置，然后用 `LKAPI_PDFIUM_PATH` 指向库文件或其目录。

### 11.3 测试

```bash
# Rust 单元与集成测试
cargo test --manifest-path src-tauri/Cargo.toml

# 前端 Node 原生单测（.test.mjs）
node --test src/lib/*.test.mjs src/components/auth/*.test.mjs
```

`src-tauri/tests/` 覆盖请求日志、用量统计、RAG 检索与来源、渠道探测、安全审计、协议转换等关键链路。

---

## 12. 版本与发布

### 12.1 版本号一致性

发布前四处版本号必须一致，CI 会校验：

- `package.json`
- `src-tauri/tauri.conf.json`
- `src-tauri/Cargo.toml`
- `src-tauri/Cargo.lock` 中的 `lkapi` 包

统一修改：

```bash
node scripts/set-version.mjs 0.4.5
```

### 12.2 发布流程

1. 推送 tag `lkapi-v0.4.5`。
2. GitHub Actions 在 Windows 构建 NSIS，在 Linux 构建 deb / AppImage / rpm。
3. 上传安装包、`.sig` 签名与 `latest.json`，先创建 draft。
4. `publish` job 校验版本不倒退、必需资产齐全，然后把 draft 转正并设为 latest。
5. 客户端通过 `releases/latest/download/latest.json` 检查更新。

辅助脚本：

```bash
node scripts/update-manifest.mjs --generate          # 生成 latest.json
node scripts/update-manifest.mjs --verify latest.json  # 逐端点真实验签
node scripts/verify-updater-key.mjs                  # 校验签名私钥与内置 pubkey 配套
```

---

## 13. 常见问题

**Q：侧边栏显示“服务未运行”？**

先确认至少有一个启用中的渠道；仍显示未运行，到「设置 → 服务配置」点“重启服务”。

**Q：端口被占用？**

把端口改为 `0`（随机）或换一个端口，保存后重启服务。

**Q：渠道测试失败？**

检查上游 Key、Base URL、网络与代理；部分供应商需要特定区域网络。账号渠道则检查登录态是否过期。

**Q：下游返回 401？**

确认使用 `sk-lkapi-*` 本地密钥，而不是上游 Key；确认密钥已启用且未超配额；请求头为 `Authorization: Bearer ...`。

**Q：流式没有逐字输出？**

确认 Base URL 带 `/v1`，客户端开启 stream；某些客户端会自行聚合。日志详情可查看流式分段与首字延迟。

**Q：Token 显示 0 或不准确？**

部分上游不返回用量，网关会用本地分词器估算，日志中的“用量来源”会标注；缓存命中时输入 Token 可能为 0。

**Q：升级后数据还在吗？**

在。迁移前自动备份，渠道、密钥、日志、知识库沿用；失败时原库以 `broken-*` 隔离保留。

**Q：知识库 PDF OCR 报错？**

缺少 pdfium 动态库。运行 `scripts/fetch-pdfium.sh`，或用 `LKAPI_PDFIUM_PATH` 指定路径。

**Q：Web 管理面板登录密码是什么？**

首次启动自动生成，见进程 stdout 或数据目录 `INITIAL_PASSWORD` 文件；登录后立即修改。

**Q：安全审计会不会误伤正常请求？**

默认“只审计”不改变请求。需要拦截时再切“阻断”，并可配置黑白名单与严重风险强制阻断。

---

## 14. 安全与隐私

- 所有数据默认保存在本机 SQLite；LKAPI 本身不上传渠道、密钥、日志或知识库内容。
- 上游请求只会发往你配置的 Base URL；知识库导入对 URL 做 scheme 白名单与重定向校验，凭证通过请求头注入而非拼进 URL。
- 界面中密钥以掩码显示；日志中的敏感字段可被审计引擎脱敏。
- Web 管理面板使用 Argon2id 密码哈希、Bearer 会话与 CSRF 防护；MCP 使用独立 Token，避免管理面权限外溢。
- 安全审计可扫描请求与响应，但默认不影响转发；请在理解策略影响后再启用“脱敏”或“阻断”。
- 账号渠道使用你本人的登录态，请遵守对应服务条款；共享账号或公开部署前请评估风险。

---

## 15. License

MIT

---

**关键词**：本地 LLM 网关 · OpenAI 兼容 API · 协议转换 · Claude Code 接入 · Codex 接入 · Ollama · RAG 知识库 · MCP · 请求审计 · Token 统计 · Tauri 2 · Rust · React
