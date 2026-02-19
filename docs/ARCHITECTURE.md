# OpenClaw Core Architecture

> OpenClaw (Clawdbot) 核心架构设计文档

## 目录

1. [架构概览](#架构概览)
2. [核心设计原则](#核心设计原则)
3. [分层架构](#分层架构)
4. [消息处理流程](#消息处理流程)
5. [Agent 执行模型](#agent-执行模型)
6. [插件系统](#插件系统)
7. [会话与路由](#会话与路由)
8. [知识库系统](#知识库系统)
9. [平台集成](#平台集成)
10. [核心文件索引](#核心文件索引)

---

## 架构概览

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              OPENCLAW ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌───────────┐  │
│  │   Channels   │    │     CLI      │    │   Gateway    │    │   WebUI   │  │
│  │  (Discord,   │    │  (openclaw   │    │   (HTTP/WS)   │    │ (Browser) │  │
│  │  Slack, ...) │    │   command)   │    │               │    │           │  │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘    └─────┬─────┘  │
│         │                    │                    │                   │         │
│         └────────────────────┼────────────────────┼───────────────────┘         │
│                              ▼                    │                             │
│                    ┌─────────────────┐           │                             │
│                    │  Auto-Reply      │◄──────────┘                             │
│                    │  Dispatcher      │                                                 │
│                    └────────┬─────────┘                                                 │
│                             │                                                           │
│                             ▼                                                           │
│                    ┌─────────────────┐                                                  │
│                    │  Routing Layer   │                                                  │
│                    │  (Agent Binding) │                                                  │
│                    └────────┬─────────┘                                                  │
│                             │                                                           │
│                             ▼                                                           │
│                    ┌──────────────────────────────────────────────────────────────┐      │
│                    │                    AGENT EXECUTION LAYER                      │      │
│                    │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │      │
│                    │  │   Claude    │  │   OpenAI    │  │   Gemini    │  ...    │      │
│                    │  │   Runner    │  │   Runner    │  │   Runner    │         │      │
│                    │  └─────────────┘  └─────────────┘  └─────────────┘         │      │
│                    └──────────────────────────────────────────────────────────────┘      │
│                             │                                                           │
│                             ▼                                                           │
│                    ┌──────────────────────────────────────────────────────────────┐      │
│                    │                    SUPPORTING SYSTEMS                          │      │
│                    │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │      │
│                    │  │   Memory    │  │   Plugins   │  │   Config    │         │      │
│                    │  │   System    │  │   Runtime   │  │   Layer     │         │      │
│                    │  └─────────────┘  └─────────────┘  └─────────────┘         │      │
│                    └──────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 核心设计原则

### 1. 提供商无关 (Provider-Agnostic)

支持多个 AI 提供商，通过统一的接口抽象：

| 提供商 | Runner | 特性 |
|--------|--------|------|
| **Claude CLI** | `claude-cli-runner.ts` | 官方 CLI 集成，支持流式 |
| **OpenAI** | API 直接调用 | GPT-4o, o1 等 |
| **Gemini** | Google API 集成 | Gemini 2.0, Flash Thinking |
| **Bedrock** | AWS 集成 | 企业级部署 |
| **Local** | Ollama/Llama.cpp | 本地模型 |

### 2. 平台解耦 (Platform Decoupling)

通过 Channel 插件系统统一多个消息平台：

```typescript
// src/channels/plugins/types.ts
interface ChannelPlugin {
  id: string;
  name: string;
  capabilities: ChannelCapabilities;
  monitor: (config: ChannelConfig) => MessageMonitor;
  send: (message: OutboundMessage) => Promise<void>;
  normalize: (message: InboundMessage) => NormalizedMessage;
}
```

### 3. 会话隔离 (Session Isolation)

每个会话拥有独立的状态和记忆：

```
~/.openclaw/workspace/{agentId}/
├── AGENTS.md          # Agent 指令
├── SOUL.md            # 个性定义
├── USER.md            # 用户信息
├── MEMORY.md          # 长期记忆
└── memory/            # 每日日志
    └── YYYY-MM-DD.md

~/.openclaw/sessions/
└── {sessionKey}/
    └── transcript.jsonl   # 会话历史
```

### 4. 插件可扩展 (Plugin Extensibility)

运行时动态加载功能扩展：

- **Tools**: AI 可调用的工具
- **Channels**: 新的消息平台
- **Hooks**: 事件拦截和处理
- **HTTP Handlers**: 自定义 API 端点

---

## 分层架构

### Layer 1: 配置层 (Configuration Layer)

**目录**: `src/config/`

| 文件 | 职责 |
|------|------|
| `config.ts` | 主配置加载器 (JSON5 支持) |
| `paths.ts` | 状态目录路径解析 |
| `sessions.ts` | 会话存储和检索 |
| `types.ts` | 配置类型定义 |
| `validation.ts` | Zod schema 验证 |
| `runtime-overrides.ts` | 运行时配置覆盖 |

```typescript
// 核心配置结构
interface OpenClawConfig {
  agents?: {
    defaults?: {
      model?: string;
      provider?: string;
      memory?: MemoryConfig;
      compaction?: CompactionConfig;
    };
    bindings?: AgentBinding[];  // 路由绑定规则
  };
  channels?: {
    discord?: DiscordConfig;
    slack?: SlackConfig;
    telegram?: TelegramConfig;
    // ... 其他平台
  };
  plugins?: PluginConfig[];
}
```

### Layer 2: 路由层 (Routing Layer)

**目录**: `src/routing/`

| 文件 | 职责 |
|------|------|
| `resolve-route.ts` | Agent 路由解析 |
| `session-key.ts` | 会话密钥构建 |
| `bindings.ts` | 绑定规则列表 |

```typescript
// 路由决策流程
interface ResolveAgentRouteInput {
  cfg: OpenClawConfig;
  channel: string;        // "discord", "slack", etc.
  accountId?: string;
  peer?: RoutePeer;       // 用户/群组信息
  guildId?: string;      // Discord 服务器 ID
  teamId?: string;       // Slack Team ID
  memberRoleIds?: string[]; // 用户角色
}

// 路由匹配优先级
// 1. binding.peer          - 精确匹配用户
// 2. binding.guild+roles   - 服务器+角色
// 3. binding.guild          - 服务器级别
// 4. binding.team          - Slack Team
// 5. binding.account       - 账户级别
// 6. binding.channel       - 频道级别
// 7. default              - 默认 Agent
```

### Layer 3: Agent 执行层 (Agent Execution Layer)

**目录**: `src/agents/`

| 子目录 | 职责 |
|--------|------|
| `pi-embedded-runner/` | 内嵌式 AI 运行时 |
| `claude-cli-runner.ts` | Claude CLI 集成 |
| `cli-runner/` | 统一 CLI 接口 |
| `auth-profiles/` | 认证配置管理 |
| `tools/` | Agent 工具集 |
| `workspace.ts` | 工作区管理 |

```typescript
// 核心执行接口
interface AgentRunner {
  run(params: {
    prompt: string;
    system?: string;
    tools?: Tool[];
    session?: Session;
    onChunk?: (chunk: string) => void;
  }): Promise<AgentResult>;
}

// Session 压缩逻辑
// src/agents/pi-embedded-runner/compact.ts
// 当会话过长时，自动总结历史以节省 token
```

### Layer 4: 自动回复层 (Auto-Reply Layer)

**目录**: `src/auto-reply/`

| 文件 | 职责 |
|------|------|
| `reply/agent-runner.ts` | Agent 执行协调器 |
| `reply/queue.ts` | 消息队列管理 |
| `reply/memory-flush.ts` | 压缩前记忆保存 |
| `command-detection.ts` | 命令检测 |
| `inbound-debounce.ts` | 防抖处理 |

```typescript
// 消息处理流程
async function processInbound(message: InboundMessage) {
  // 1. 防抖检查
  if (!shouldProcess(message)) return;

  // 2. 命令检测
  if (isControlCommand(message)) {
    await executeCommand(message);
    return;
  }

  // 3. 路由解析
  const route = resolveAgentRoute(message);

  // 4. 会话解析/创建
  const session = resolveSession(route);

  // 5. Agent 执行
  const result = await runAgent(session, message);

  // 6. 回复发送
  await sendReply(message.channel, result);
}
```

### Layer 5: 通道层 (Channel Layer)

**目录**: `src/channels/`

| 子目录 | 职责 |
|--------|------|
| `plugins/` | 平台集成插件 |
| `discord/` | Discord 专属逻辑 |
| `slack/` | Slack 专属逻辑 |
| `telegram/` | Telegram 专属逻辑 |
| `command-gating.ts` | 命令权限控制 |
| `allowlist-match.ts` | 白名单匹配 |

```typescript
// 统一的消息接口
interface NormalizedMessage {
  id: string;
  channelId: string;
  accountId: string;
  sender: {
    id: string;
    username: string;
    displayName?: string;
  };
  content: {
    text: string;
    attachments?: Attachment[];
    mentions?: Mention[];
  };
  context: {
    guildId?: string;
    threadId?: string;
    replyToId?: string;
  };
}
```

### Layer 6: Gateway 层 (Gateway Layer)

**目录**: `src/gateway/`

| 文件 | 职责 |
|------|------|
| `server-http.ts` | HTTP API 服务器 |
| `server-ws-runtime.ts` | WebSocket 运行时 |
| `server-chat.ts` | 聊天 API |
| `server-methods.ts` | RPC 方法注册 |
| `server-discovery.ts` | 节点发现 |
| `server-browser.ts` | 浏览器控制 UI |

```typescript
// WebSocket 协议示例
interface GatewayMessage {
  type: "chat" | "agents" | "models" | "sessions";
  method: string;
  params?: unknown;
}

// 常用方法
// - chat/completions: 流式聊天
// - agents/list: 列出可用 agents
// - models/catalog: 模型目录
// - sessions/create: 创建新会话
```

### Layer 7: 插件系统 (Plugin System)

**目录**: `src/plugins/`

| 文件 | 职责 |
|------|------|
| `loader.ts` | 插件加载器 |
| `runtime/index.ts` | 运行时注册表 |
| `types.ts` | 插件类型定义 |

```typescript
// 插件清单 (openclaw.plugin.json)
interface PluginManifest {
  name: string;
  version: string;
  openclawVersion: string;
  capabilities?: {
    tools?: ToolDefinition[];
    channels?: ChannelPlugin[];
    hooks?: HookDefinition[];
    httpHandlers?: HttpHandler[];
  };
}
```

---

## 消息处理流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  INCOMING MESSAGE                                                         │
│  "部署到生产环境"                                                           │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  1. CHANNEL LAYER                                                         │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │ Discord Plugin:                                                   │ │
│     │ - normalize() → NormalizedMessage                                  │ │
│     │ - Extract: channelId, userId, guildId, roles, content             │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  2. INBOUND PROCESSING                                                   │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │ Checks:                                                           │ │
│     │ - Debounce: Is this a duplicate/rapid-fire message?              │ │
│     │ - Allowlist: Is this user/channel allowed?                        │ │
│     │ - Mentions: Did user @mention the bot? (group chats)             │ │
│     │ - Command: Is this a slash command like /status?                  │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  3. ROUTING LAYER                                                        │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │ resolveAgentRoute():                                              │ │
│     │   Input: channel=discord, guildId=123, userId=456, roles=[...]  │ │
│     │   Output: agentId="work" (matched via binding.guild+roles)       │ │
│     │                                                                  │ │
│     │ buildAgentSessionKey():                                           │ │
│     │   Output: "work:discord:456:direct"                              │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  4. SESSION RESOLUTION                                                     │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │ resolveSession():                                                  │ │
│     │   - Load existing or create new                                    │ │
│     │   - Check session mode (daily/idle reset)                          │ │
│     │   - Load transcript from JSONL                                     │ │
│     │   - Resolve workspace directory                                    │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  5. CONTEXT BUILDING                                                      │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │ buildContext():                                                    │ │
│     │   1. System Prompt (SOUL.md + AGENTS.md)                          │ │
│     │   2. Bootstrap Files (USER.md, TOOLS.md, etc.)                   │ │
│     │   3. Session History (transcript, up to context window)           │ │
│     │   4. Memory Search (if query requires prior knowledge)            │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  6. AGENT EXECUTION                                                       │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │ runReplyAgent():                                                   │ │
│     │   1. Select provider/model (claude, openai, etc.)                │ │
│     │   2. Check auth profile credentials                                 │ │
│     │   3. Run attempt with streaming                                    │ │
│     │   4. Handle tool calls (bash, web_search, etc.)                   │ │
│     │   5. Collect response chunks                                       │ │
│     │   6. Check compaction need                                        │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  7. RESPONSE DELIVERY                                                     │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │ buildReplyPayloads():                                              │ │
│     │   - Format markdown for platform                                   │ │
│     │   - Split into chunks if too long                                  │ │
│     │   - Add mentions/references                                        │ │
│     │                                                                  │ │
│     │ send[Platform]():                                                 │ │
│     │   - Discord: sendMessageDiscord()                                 │ │
│     │   - Slack: sendMessageSlack()                                     │ │
│     │   - Telegram: sendMessageTelegram()                               │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  8. CLEANUP                                                               │
│     ┌─────────────────────────────────────────────────────────────────────┐ │
│     │ - Update session transcript                                        │ │
│     │ - Record usage metrics                                             │ │
│     │ - Trigger memory flush if near context limit                       │ │
│     │ - Emit diagnostic events                                          │ │
│     └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Agent 执行模型

### 执行状态机

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          AGENT EXECUTION STATES                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────┐ │
│  │  IDLE   │────▶│ PENDING │────▶│ RUNNING │────▶│STREAMING│────▶│DONE │ │
│  └─────────┘     └─────────┘     └─────────┘     └─────────┘     └─────┘ │
│       │                                    │                            │
│       │                              ┌─────┴─────┐                      │
│       └──────────────────────────────▶│  ERROR    │◀─────────────────────┘
│                                      └───────────┘                         │
│                                                                             │
│  状态转换:                                                                  │
│  - IDLE → PENDING: 消息加入队列                                              │
│  - PENDING → RUNNING: 开始执行 (检查 Auth, Context)                           │
│  - RUNNING → STREAMING: 收到首个 AI 响应块                                    │
│  - STREAMING → DONE: 流结束                                                  │
│  - 任何状态 → ERROR: 执行失败 (Auth, Rate Limit, 等)                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Tool Call 处理

```typescript
// src/agents/tools/
interface ToolCall {
  name: string;
  params: Record<string, unknown>;
}

// 工具分类
// 1. Bash Tools: bash, bash_process_send_keys
// 2. Memory Tools: memory_search, memory_get
// 3. Channel Tools: discord_, slack_, telegram_*
// 4. Web Tools: web_search, web_fetch
// 5. File Tools: read, write, edit, glob, grep

// 执行流程
async function executeToolCall(call: ToolCall) {
  // 1. 检查权限 (tool-policy)
  // 2. 检查沙箱限制
  // 3. 执行工具
  // 4. 格式化结果
  // 5. 返回给 AI 进行下一轮
}
```

### 压缩 (Compaction)

当会话接近上下文窗口限制时触发：

```typescript
// 触发条件
if (sessionTokens > contextWindow - reserveTokens - softThreshold) {
  // 运行内存清理
  await runMemoryFlush(session);

  // 压缩会话
  await compactSession(session);
}

// 压缩后:
// - 旧对话被总结为摘要
// - 保留最近 N 条完整消息
// - 摘要持久化到 transcript.jsonl
```

---

## 插件系统

### 插件类型

```typescript
// 1. Tool Plugin
{
  name: "database",
  capabilities: {
    tools: [{
      name: "query_database",
      description: "Query PostgreSQL database",
      inputSchema: { ... }
    }]
  }
}

// 2. Channel Plugin
{
  name: "whatsapp",
  capabilities: {
    channels: [{
      id: "whatsapp",
      monitor: (cfg) => new WhatsAppMonitor(cfg),
      send: (msg) => sendWhatsAppMessage(msg),
      normalize: (msg) => normalizeWhatsAppMessage(msg)
    }]
  }
}

// 3. Hook Plugin
{
  name: "audit-log",
  capabilities: {
    hooks: [{
      event: "agent:after",
      handler: async (ctx) => {
        await logToDatabase(ctx.result);
      }
    }]
  }
}
```

### 插件加载顺序

```
1. 扫描扩展目录
   ├── extensions/*/openclaw.plugin.json
   └── 用户配置路径

2. 解析清单
   ├── 验证版本兼容性
   ├── 检测依赖
   └── 构建依赖图

3. 按依赖顺序加载
   ├── 加载依赖项
   ├── 初始化插件
   └── 注册功能

4. 运行时注册
   ├── tools → PluginRuntime.tools
   ├── channels → PluginRuntime.channels
   ├── hooks → PluginRuntime.hooks
   └── httpHandlers → Gateway server
```

---

## 会话与路由

### Session Key 结构

```
格式: {agentId}:{channel}:{accountId}:{peerType}:{peerId}

示例:
- work:discord:default:direct:123456789   (Work agent, Discord DM)
- main:slack:default:direct:U12345       (Main agent, Slack DM)
- code:discord:default:guild:123:456     (Code agent, Discord channel)
```

### Agent 绑定规则

```yaml
# openclaw.config.yaml
agents:
  bindings:
    # 开发助手 - 绑定到 Discord 开发服务器
    - agentId: code-assistant
      channel: discord
      guildId: "123456789"

    # 管理员 - 绑定到特定角色
    - agentId: admin-bot
      channel: discord
      guildId: "123456789"
      memberRoleIds: ["admin", "moderator"]

    # 工作助手 - 绑定到 Slack 频道
    - agentId: work-assistant
      channel: slack
      teamId: "T12345"

    # 默认
    - agentId: main  # 兜底
```

---

## 知识库系统

详见: `CLAWDBOT_MEMORY_DEEP_DIVE.md`

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              MEMORY SYSTEM                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐   │
│  │   Bootstrap      │     │   Memory Files   │     │  Session          │   │
│  │   Files          │     │   (Markdown)     │     │  Transcripts     │   │
│  │  ────────────    │     │  ────────────    │     │  ────────────    │   │
│  │  • AGENTS.md     │     │  • MEMORY.md     │     │  • JSONL logs    │   │
│  │  • SOUL.md       │     │  • memory/       │     │  • Indexed for   │   │
│  │  • USER.md       │     │    └ YYYY-MM-DD  │     │    semantic search│   │
│  └────────┬─────────┘     └────────┬─────────┘     └────────┬─────────┘   │
│           │                        │                        │               │
│           ▼                        ▼                        ▼               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    SQLite + sqlite-vec                              │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐│   │
│  │  │    files    │ │   chunks    │ │ chunks_vec  │ │ chunks_fts  ││   │
│  │  │ (metadata)  │ │  (content)  │ │ (vectors)   │ │  (BM25)     ││   │
│  │  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘│   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│           │                        │                        │               │
│           └────────────────────────┼────────────────────────┘               │
│                                  ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      Hybrid Search Engine                             │   │
│  │  score = 0.7 × vectorScore + 0.3 × textScore                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 平台集成

### 支持的平台

| 平台 | 状态 | 功能 |
|------|------|------|
| **Discord** | ✅ 完整 | 文字、线程、Slash 命令、表情响应 |
| **Slack** | ✅ 完整 | Socket Mode、线程、快捷键 |
| **Telegram** | ✅ 完整 | Bot API、群组、内联键盘 |
| **WhatsApp** | ✅ 完整 | Web/QR 登录、媒体处理 |
| **Signal** | ✅ 支持 | signal-cli 集成 |
| **iMessage** | ✅ 支持 | Mac 本地、BlueBubbles |
| **IRC** | ✅ 基础 | 文字消息 |
| **LINE** | ✅ 支持 | 消息、Flex、Template |

### 消息规范化

所有平台消息统一转换为 `NormalizedMessage` 格式，确保后续处理逻辑无需关心平台差异。

---

## 核心文件索引

### 入口文件

| 文件 | 描述 |
|------|------|
| `src/index.ts` | 主入口点 |
| `cli/program.ts` | CLI 命令定义 |
| `scripts/run-node.mjs` | Node 运行时启动 |

### 核心模块

```
src/
├── agents/           # Agent 执行引擎
│   ├── pi-embedded-runner/    # 内嵌式运行时
│   ├── claude-cli-runner.ts   # Claude CLI 集成
│   ├── workspace.ts           # 工作区管理
│   └── tools/                # 内置工具
│
├── auto-reply/       # 自动回复系统
│   ├── reply/                 # 回复处理器
│   ├── command-detection.ts   # 命令检测
│   └── inbound-debounce.ts    # 消息防抖
│
├── channels/        # 平台集成
│   ├── plugins/              # 平台插件
│   ├── discord/              # Discord
│   ├── slack/               # Slack
│   └── telegram/            # Telegram
│
├── config/          # 配置系统
│   ├── config.ts             # 配置加载
│   ├── sessions.ts           # 会话存储
│   └── types.ts              # 类型定义
│
├── gateway/         # API Gateway
│   ├── server-http.ts        # HTTP 服务器
│   ├── server-ws-runtime.ts  # WebSocket
│   └── server-methods.ts     # RPC 方法
│
├── memory/          # 知识库系统
│   ├── manager.ts            # 索引管理器
│   ├── hybrid.ts             # 混合搜索
│   └── embeddings.ts         # 向量嵌入
│
├── plugins/         # 插件系统
│   ├── loader.ts             # 插件加载器
│   └── runtime/              # 运行时
│
└── routing/         # 路由系统
    ├── resolve-route.ts      # Agent 路由
    └── session-key.ts        # 会话密钥
```

---

## 总结

OpenClaw 的架构设计体现了以下核心思想：

1. **分层解耦**: 每一层职责清晰，相互独立
2. **接口抽象**: 提供商、平台、工具都通过统一接口交互
3. **可扩展性**: 插件系统支持运行时扩展
4. **会话隔离**: 每个 Agent/会话有独立状态
5. **本地优先**: 知识和配置存储在本地，用户完全掌控

这种设计使得 OpenClaw 既能作为个人 AI 助手，也能扩展为企业级 AI Gateway。
