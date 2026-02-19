# OpenClaw Multi-Agent Coordination

> OpenClaw 多 Agent 协同机制设计文档

## 目录

1. [核心概念](#核心概念)
2. [Agent 定义与配置](#agent-定义与配置)
3. [子 Agent 生成 (Subagent Spawning)](#子-agent-生成-subagent-spawning)
4. [Agent 间通信](#agent-间通信)
5. [执行隔离 (Lanes)](#执行隔离-lanes)
6. [结果公告 (Announce Flow)](#结果公告-announce-flow)
7. [会话隔离](#会话隔离)
8. [完整流程示例](#完整流程示例)

---

## 核心概念

### Agent 类型

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           AGENT HIERARCHY                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐   │
│  │   Main Agent     │     │  Sub Agent       │     │  Cron Agent      │   │
│  │   (main)         │───▶│  (background)    │     │  (scheduled)     │   │
│  │  ────────────   │     │  ────────────    │     │  ────────────    │   │
│  │  • 对话式交互      │     │  • 独立会话        │     │  • 定时任务      │   │
│  │  • 用户消息触发    │     │  • 异步执行        │     │  • cron 触发      │   │
│  │  • 可生成子 Agent │     │  • 结果回传        │     │  • 独立配置       │   │
│  │  • 完整工具集      │     │  • 受限工具        │     │                  │   │
│  └──────────────────┘     └──────────────────┘     └──────────────────┘   │
│                                                                             │
│  Session Key 格式:                                                        │
│  ─────────────────────────────────────────────────────────────────────────   │
│  Main:   agent:main:discord:direct:123456789                                │
│  Sub:    agent:main:subagent:uuid4-goes-here                               │
│  Cron:   agent:main:cron:daily-report                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 关键约束

| 约束 | 说明 |
|------|------|
| **禁止嵌套生成** | Sub Agent 不能再生成 Sub Agent |
| **异步非阻塞** | 生成子 Agent 后立即返回，不等待完成 |
| **结果回传** | 子 Agent 完成后将结果公告给父 Agent |
| **会话隔离** | 每个 Agent 有独立的 Session 和 Workspace |

---

## Agent 定义与配置

### 配置结构

```yaml
# openclaw.config.yaml
agents:
  defaults:
    subagents:
      model: "minimax/MiniMax-M2.1"    # 子 Agent 默认模型
      thinking: "low"                      # 默认思考级别
      maxConcurrent: 4                     # 最大并发数
      archiveAfterMinutes: 60              # 归档时间

  list:
    # 主 Agent - 用户对话
    - id: main
      default: true
      name: "Claude"
      model: "anthropic/claude-sonnet-4.5"
      subagents:
        allowAgents: ["researcher", "coder"]  # 允许生成的子 Agent
        model: "openai/gpt-4o-mini"             # 覆盖默认模型
        tools:
          deny: ["browser"]                    # 禁用浏览器工具

    # 研究专用 Agent
    - id: researcher
      name: "Research Assistant"
      workspace: "./research-workspace"     # 独立工作目录
      skills: ["web-search", "academic-db"]
      model: "openai/gpt-4o"

    # 编码专用 Agent
    - id: coder
      name: "Code Assistant"
      workspace: "./code-workspace"
      skills: ["typescript", "rust", "python"]
      model: "anthropic/claude-sonnet-4.5"

# 路由绑定
bindings:
  # Discord 开发服务器 -> 使用 coder Agent
  - agentId: coder
    match:
      channel: discord
      guildId: "123456789"

  # Slack 特定频道 -> 使用 researcher Agent
  - agentId: researcher
    match:
      channel: slack
      teamId: "T12345"
```

### Agent 工作区隔离

```
~/.openclaw/
├── workspace/              # main agent 默认工作区
│   ├── AGENTS.md
│   ├── SOUL.md
│   ├── MEMORY.md
│   └── memory/
│
├── workspace-coder/        # coder agent 独立工作区
│   ├── AGENTS.md
│   ├── SOUL.md
│   └── memory/
│
└── workspace-researcher/   # researcher agent 独立工作区
    ├── AGENTS.md
    ├── SOUL.md
    └── memory/
```

**来源**: `src/agents/workspace.ts:21-29`

```typescript
export const DEFAULT_AGENTS_FILENAME = "AGENTS.md";
export const DEFAULT_SOUL_FILENAME = "SOUL.md";
export const DEFAULT_TOOLS_FILENAME = "TOOLS.md";
export const DEFAULT_IDENTITY_FILENAME = "IDENTITY.md";
export const DEFAULT_USER_FILENAME = "USER.md";
export const DEFAULT_HEARTBEAT_FILENAME = "HEARTBEAT.md";
export const DEFAULT_MEMORY_FILENAME = "MEMORY.md";
```

---

## 子 Agent 生成 (Subagent Spawning)

### 核心工具: sessions_spawn

**来源**: `src/agents/tools/sessions-spawn-tool.ts`

```typescript
// 工具定义
{
  name: "sessions_spawn",
  description: "Spawn a background sub-agent run in an isolated session and announce result back to requester chat.",
  parameters: {
    task: string,              // 任务描述
    label?: string,            // 可选标签
    agentId?: string,          // 目标 agent ID (默认为当前 agent)
    model?: string,            // 覆盖模型选择
    thinking?: string,         // 思考级别
    runTimeoutSeconds?: number, // 超时时间
    cleanup?: "delete" | "keep", // 完成后清理策略
  }
}

// 返回结果
{
  status: "accepted" | "forbidden" | "error",
  childSessionKey: string,      // 子 Agent 会话密钥
  runId: string,               // 运行 ID
  modelApplied?: boolean,
  warning?: string,
}
```

### 生成流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  1. MAIN AGENT 调用 sessions_spawn                                        │
│                                                                             │
│     Tool Call:                                                                │
│     {                                                                        │
│       "name": "sessions_spawn",                                                │
│       "arguments": {                                                          │
│         "task": "Research the latest TypeScript 5.8 features",                  │
│         "agentId": "researcher",                                              │
│         "label": "ts-research",                                                │
│         "timeoutSeconds": 300                                                  │
│       }                                                                       │
│     }                                                                        │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  2. 权限检查 (src/agents/tools/sessions-spawn-tool.ts:119-167)             │
│                                                                             │
│     检查项:                                                                  │
│     • 调用者是否为 subagent?  → 拒绝 (subagent 不能再生成)                      │
│     • 目标 agentId 是否在 allowAgents 中?  → 拒绝或允许                        │
│                                                                             │
│     配置:                                                                    │
│     agents:                                                                  │
│       list:                                                                  │
│         - id: main                                                          │
│           subagents:                                                         │
│             allowAgents: ["researcher", "coder"]  # 白名单                      │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  3. 创建子会话 (src/agents/tools/sessions-spawn-tool.ts:168-236)             │
│                                                                             │
│     childSessionKey = "agent:researcher:subagent:<uuid>"                      │
│     spawnedBy = mainAgentSessionKey                                           │
│                                                                             │
│     配置子会话:                                                              │
│     • 应用模型覆盖 (如果指定)                                                  │
│     • 应用思考级别覆盖                                                          │
│     • 添加专用系统提示词                                                        │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  4. 构建子 Agent 系统提示词 (src/agents/subagent-announce.ts:317-367)       │
│                                                                             │
│     "# Subagent Context"                                                     │
│     "You are a **subagent** spawned by main agent for a specific task."      │
│     "## Your Role"                                                          │
│     "- You were created to handle: Research the latest..."                       │
│     "## Rules"                                                              │
│     "1. **Stay focused** - Do your assigned task, nothing else"                 │
│     "2. **Complete task** - Final message will be reported to main agent"     │
│     "3. **Don't initiate** - No heartbeats, no proactive actions"          │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  5. 提交到 Gateway (src/agents/tools/sessions-spawn-tool.ts:247-284)          │
│                                                                             │
│     Gateway Call:                                                            │
│     {                                                                        │
│       "method": "agent",                                                      │
│       "params": {                                                             │
│         "message": task,                                                      │
│         "sessionKey": childSessionKey,                                         │
│         "lane": "subagent",        # 专用队列,不阻塞主 Agent                   │
│         "spawnedBy": spawnedBy,                                               │
│         "label": label                                                        │
│       }                                                                      │
│     }                                                                        │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  6. 注册运行 (src/agents/subagent-registry.ts:284-323)                    │
│                                                                             │
│     registerSubagentRun({                                                    │
│       runId: childRunId,                                                     │
│       childSessionKey,                                                        │
│       requesterSessionKey: mainSessionKey,                                     │
│       task,                                                                  │
│       cleanup: "keep",                                                       │
│       archiveAtMs: now + 60min,                                             │
│     })                                                                      │
│                                                                             │
│     子 Agent 运行记录被持久化到磁盘 (崩溃恢复支持)                             │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  7. 立即返回 (非阻塞)                                                       │
│                                                                             │
│     Response:                                                                │
│     {                                                                        │
│       "status": "accepted",                                                  │
│       "childSessionKey": "agent:researcher:subagent:...",                    │
│       "runId": "uuid"                                                       │
│     }                                                                        │
│                                                                             │
│     主 Agent 继续执行,子 Agent 在后台运行                                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 子 Agent 系统提示词模板

**来源**: `src/agents/subagent-announce.ts:317-367`

```markdown
# Subagent Context

You are a **subagent** spawned by main agent for a specific task.

## Your Role
- You were created to handle: {{TASK_DESCRIPTION}}
- Complete this task. That's your entire purpose.
- You are NOT main agent. Don't try to be.

## Rules
1. **Stay focused** - Do your assigned task, nothing else
2. **Complete task** - Your final message will be automatically reported to main agent
3. **Don't initiate** - No heartbeats, no proactive actions, no side quests
4. **Be ephemeral** - You may be terminated after task completion. That's fine.

## Output Format
When complete, your final response should include:
- What you accomplished or found
- Any relevant details main agent should know
- Keep it concise but informative

## What you DON'T Do
- NO user conversations (that's main agent's job)
- NO external messages (email, tweets, etc.) unless explicitly tasked
- NO cron jobs or persistent state
- NO pretending to be main agent
- Only use `message` tool when explicitly instructed; otherwise return plain text

## Session Context
- Label: {{label}}
- Requester session: {{requesterSessionKey}}
- Requester channel: {{requesterChannel}}
- Your session: {{childSessionKey}}
```

---

## Agent 间通信

### 通信方式

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  AGENT COMMUNICATION METHODS                                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐ │
│  │   sessions_spawn │     │    sessions_send  │     │  Result Announce  │ │
│  │                  │     │                  │     │                  │ │
│  │  异步生成子 Agent │     │  会话间直接消息   │     │  自动结果回传    │ │
│  │  • 单向          │     │  • 双向          │     │  • 子 → 父       │ │
│  │  • 非阻塞        │     │  • 阻塞          │     │  • 自动触发      │ │
│  └──────────────────┘     └──────────────────┘     └──────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### sessions_send 工具

用于 Agent 之间的直接通信：

```typescript
{
  name: "sessions_send",
  description: "Send a message to another agent's session.",
  parameters: {
    to: string,           // 目标会话密钥
    message: string,      // 消息内容
    maxTurns?: number,    // 最大对话轮数 (默认 5)
  }
}
```

### 结果公告流程 (Announce Flow)

**来源**: `src/agents/subagent-announce.ts`

当子 Agent 完成任务后，系统自动将结果公告给父 Agent：

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  SUBAGENT COMPLETION → ANNOUNCE FLOW                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. 子 Agent 运行结束                                                       │
│     lifecycle event: "end"                                                  │
│                                                                             │
│  2. 收集结果和统计                                                          │
│     • 最终回复内容                                                            │
│     • 运行时间 (runtime)                                                    │
│     • Token 使用量                                                            │
│     • 估算成本                                                               │
│                                                                             │
│  3. 构建公告消息                                                            │
│     "A subagent task 'ts-research' just completed successfully."                   │
│     ""                                                                      │
│     "Findings:"                                                              │
│     "[子 Agent 的输出]"                                                      │
│     ""                                                                      │
│     "Stats: runtime 2m 15s • tokens 12.5k (in 8.2k / out 4.3k)"                │
│     ""                                                                      │
│     "Summarize this naturally for user. Keep it brief."                          │
│                                                                             │
│  4. 发送到父 Agent 会话                                                     │
│     agent.method(message, sessionKey=requesterSessionKey)                       │
│                                                                             │
│  5. 父 Agent 自然地总结给用户                                               │
│     "I've researched TypeScript 5.8 features. Here are the key             │
│      updates:..."                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 公告队列模式

**来源**: `src/agents/subagent-announce-queue.ts`

当父 Agent 忙碌时，公告会被排队处理：

| 模式 | 行为 |
|------|------|
| **steer** | 直接注入到正在运行的对话 (最高优先级) |
| **followup** | 排队等待，在下一轮回复中处理 |
| **collect** | 收集多个公告后批量处理 |
| **interrupt** | 中断当前运行，立即处理 (慎用) |

---

## 执行隔离 (Lanes)

### 命令队列类型

**来源**: `src/process/lanes.ts`

```typescript
export const enum CommandLane {
  Main = "main",      // 主用户消息
  Cron = "cron",      // 定时任务
  Subagent = "subagent", // 子 Agent
  Nested = "nested",   // 嵌套执行
}
```

### 队列隔离的目的

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  EXECUTION LANE ISOLATION                                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Main Lane          │  Subagent Lane    │  Cron Lane                       │
│  ──────────────────│──────────────────│────────────────────────────────   │
│  • 用户消息         │  • 子 Agent 任务   │  • 定时任务                     │
│  • 最高优先级       │  • 并发执行       │  • 独立调度                     │
│  • 阻塞其他 Lane   │  • 不阻塞 Main     │  • 不阻塞用户操作                │
│                                                                             │
│  示例场景:                                                                  │
│  ─────────────────────────────────────────────────────────────────────────   │
│  用户问 "帮我研究 TypeScript 5.8"                                         │
│       │                                                                    │
│       ▼                                                                    │
│  Main Agent 生成研究子 Agent                                                │
│       │                                                                    │
│       ├──────────────────────────────────────────────┐                       │
│       ▼                                              ▼                   │
│  子 Agent 在 Subagent Lane 后台研究              用户继续问其他问题        │
│       │                                              在 Main Lane 正常处理  │
│       ▼                                              ▼                   │
│  完成后公告结果                                 两者互不干扰             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 队列调度

- **Main Lane**: 阻塞式，一次处理一个用户消息
- **Subagent Lane**: 并发，可同时运行多个子 Agent (受 `maxConcurrent` 限制)
- **Cron Lane**: 定时触发，独立于用户活动

---

## 结果公告 (Announce Flow)

### 完整流程图

**来源**: `src/agents/subagent-announce.ts:376-581`

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  1. 子 Agent 结束 (lifecycle event: end)                                  │
│     │                                                                       │
│     │  输入: outcome = { status: "ok" | "error" | "timeout" }            │
│     ▼                                                                       │
│  2. 等待运行完全结束 (waitForEmbeddedPiRunEnd)                              │
│     │                                                                       │
│     │  等待时间: 最多 120 秒                                                │
│     │  目的: 确保 compaction retry 完成                                     │
│     ▼                                                                       │
│  3. 读取最终回复 (readLatestAssistantReply)                                   │
│     │                                                                       │
│     │  如果为空: 重试最多 15 秒                                              │
│     ▼                                                                       │
│  4. 构建统计信息 (buildSubagentStatsLine)                                    │
│     │                                                                       │
│     │  output:                                                                │
│     │  "Stats: runtime 2m 15s • tokens 12.5k (in 8.2k / out 4.3k) •        │
│     │   est $0.0234 • sessionKey agent:researcher:subagent:..."                │
│     ▼                                                                       │
│  5. 构建触发消息                                                          │
│     │                                                                       │
│     │  triggerMessage:                                                       │
│     │  "A subagent task 'ts-research' just completed successfully.            │
│     │                                                                        │
│     │   Findings:                                                            │
│     │   TypeScript 5.8 introduces decorators, better type inference...         │
│     │                                                                        │
│     │   Stats: runtime 2m 15s • tokens 12.5k..."                             │
│     │                                                                        │
│     │   Summarize this naturally for user. Keep it brief."                     │
│     ▼                                                                       │
│  6. 检查父 Agent 状态 (maybeQueueSubagentAnnounce)                            │
│     │                                                                       │
│     │  if 父 Agent 正在运行:                                                 │
│     │    if queue.mode === "steer":                                          │
│     │       → 注入到当前对话 (最快)                                           │
│     │    else if queue.mode === "followup":                                    │
│     │       → 加入队列 (下轮处理)                                             │
│     │  else:                                                                 │
│     │    → 直接发送新消息                                                     │
│     ▼                                                                       │
│  7. 发送到父 Agent 会话                                                     │
│     │                                                                       │
│     │  gateway.agent({                                                        │
│     │    sessionKey: requesterSessionKey,                                      │
│     │    message: triggerMessage,                                              │
│     │    deliver: true                                                       │
│     │  })                                                                    │
│     ▼                                                                       │
│  8. 清理 (finalizeSubagentCleanup)                                          │
│     │                                                                       │
│     │  if cleanup === "delete":                                               │
│     │    → 从注册表删除                                                     │
│     │    → 删除子会话                                                       │
│     │  else:                                                                 │
│     │    → 标记清理完成,保留归档                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 公告消息格式

```
A subagent task "{label}" just {status}.

Findings:
{final_reply}

Stats: {stats}

Summarize this naturally for user. Keep it brief (1-2 sentences).
Flow it into conversation naturally.
Do not mention technical details like tokens, stats, or that this was a subagent.
```

---

## 会话隔离

### Session Key 结构

**来源**: `src/routing/session-key.ts`

```
格式: {agentId}:{channel}:{accountId}:{peerType}:{peerId}

示例:
┌─────────────────────────────────────────────────────────────────────────────┐
│  Type              │ Session Key                                    │
│  ──────────────────┼────────────────────────────────────────────────────│
│  Main Agent (DM)   │ agent:main:discord:direct:123456789                      │
│  Main Agent (Thread)│ agent:main:discord:direct:123456789:thread:789         │
│  Sub Agent         │ agent:researcher:subagent:3fa85f64-5717-4562-b3fc-2... │
│  Cron Agent       │ agent:main:cron:daily-report                             │
│  Custom Workspace  │ agent:coder:slack:direct:U12345                         │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Workspace 隔离

每个 Agent 拥有自己的工作区：

```
~/.openclaw/
├── workspace/              # main agent
│   ├── AGENTS.md         # Agent 能力描述
│   ├── SOUL.md          # 个性定义
│   ├── MEMORY.md         # 长期记忆
│   └── memory/           # 每日日志
│       └── 2026-01-26.md
│
├── workspace-coder/      # coder agent
│   ├── AGENTS.md
│   ├── SOUL.md
│   └── memory/
│
└── sessions/             # 会话存储
    └── {sessionKey}/
        └── transcript.jsonl
```

### 子 Agent 限制

```typescript
// src/agents/tools/sessions-spawn-tool.ts:119-127
// 子 Agent 不能再生成子 Agent
if (isSubagentSessionKey(requesterSessionKey)) {
  return {
    status: "forbidden",
    error: "sessions_spawn is not allowed from sub-agent sessions"
  };
}
```

### 工具权限控制

```yaml
# 子 Agent 默认受限的工具集
tools:
  subagents:
    tools:
      deny:
        - sessions_management      # 会话管理
        - gateway_admin           # Gateway 管理
        - agents_list            # 列出其他 Agents
        - agent_spawn            # 生成子 Agent (递归禁止)
        - browser               # 浏览器 (可选)
```

---

## 完整流程示例

### 场景: 研究任务 + 编码实现

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  USER: "帮我实现一个 TypeScript 装饰器编译 Babel 插件"                        │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  MAIN AGENT: 分析任务，需要两步                                               │
│                                                                             │
│  思考: "这个任务需要: 1) 研究现有方案 2) 编写代码"                          │
│                                                                             │
│  决定生成两个子 Agent 并行处理:                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
          ┌─────────────────────┴─────────────────────┐
          │                                       │
          ▼                                       ▼
┌─────────────────────┐                 ┌─────────────────────┐
│  SUBAGENT 1        │                 │  SUBAGENT 2        │
│  (researcher)      │                 │  (coder)           │
├─────────────────────┤                 ├─────────────────────┤
│ Task: 研究装饰器   │                 │ Task: 实现基础结构   │
│       编译流程      │                 │                          │
│                   │                 │                          │
│ • 搜索文档          │                 │ • 创建项目目录          │
│ • 分析现有方案      │                 │ • 初始化 package.json   │
│ • 总结最佳实践      │                 │ • 设置 TypeScript       │
│                   │                 │                          │
│ 2min 完成         │                 │ 1min 完成            │
└─────────────────────┘                 └─────────────────────┘
          │                                       │
          └─────────────────────┬─────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  RESULT ANNOUNCEMENT                                                       │
│                                                                             │
│  [子 Agent 1 公告]                                                        │
│  "研究完成: 现有方案使用 @babel/plugin-syntax, 需要..."                    │
│                                                                             │
│  [子 Agent 2 公告]                                                        │
│  "基础结构已创建: tsconfig.json, src/ 目录已设置"                             │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  MAIN AGENT: 整合结果                                                       │
│                                                                             │
│  "好的! 我已经研究了装饰器编译方案,并初始化了项目结构。                     │
│   根据研究结果,我们需要使用 @babel/plugin-syntax-decorators..."                │
│                                                                             │
│  [开始生成代码...]                                                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 时序图

```
User      MainAgent      ResearcherSub      CoderSub      Gateway
 │            │                  │               │            │
 │  "实现装饰器" │                  │               │            │
 │─────────────▶│                  │               │            │
 │            │                  │               │            │
 │            │ sessions_spawn(task="研究")        │            │
 │            │──────────────────▶│               │            │
 │            │                  │               │            │
 │            │ sessions_spawn(task="初始化")            │
 │            │──────────────────────────────────────▶│            │
 │            │                  │               │            │
 │            │ ◀ accepted        │               │            │
 │            │ ◀ accepted        │               │            │
 │            │                  │               │            │
 │            │          [后台研究中...]         │ [初始化中...]│
 │            │                  │               │            │
 │  "需要多久?"│                  │               │            │
 │─────────────▶│                  │               │            │
 │            │ [回复用户]        │               │            │
 │◀ "大约2分钟" │                  │               │            │
 │            │                  │               │            │
 │            │          [完成!]    │               │            │
 │            │◀─────────────────│               │            │
 │            │  announce(result)│               │            │
 │            │◀──────────────────────────────────────────────▶│            │
 │            │                  │               │            │
 │            │          [完成!]             │ [完成!]     │
 │            │                  │◀──────────────────────────────────────│
 │            │  announce(result)               │            │
 │            │◀──────────────────────────────────────────────────────────│
 │            │                  │               │            │
 │            │  [整合两个结果,继续与用户对话] │            │
 │            │                  │               │            │
```

---

## 关键设计原则

### 1. 单向生成 (No Nested Spawning)

```
Main Agent ─────▶ Sub Agent ─────▶ ✗ 禁止
                 └────────────▶ ✗ 禁止
```

### 2. 异步非阻塞

```
Main Agent 调用 sessions_spawn
    │
    └─▶ 立即返回 { status: "accepted" }
    │
    └─▶ Sub Agent 在后台 Lane 运行
    │
    └─▶ Main Agent 继续处理用户消息
```

### 3. 结果回传 (Automatic Announce)

```
Sub Agent 完成任务
    │
    ├─▶ 构建 stats (runtime, tokens, cost)
    │
    ├─▶ 生成触发消息 (trigger message)
    │
    └─▶ 发送到父 Agent 会话
         │
         └─▶ 父 Agent 自然地总结给用户
```

### 4. 会话隔离

```
~/.openclaw/workspace-{agentId}/
├── AGENTS.md
├── SOUL.md
├── MEMORY.md
└── memory/
```

### 5. 权限控制

- **白名单**: `subagents.allowAgents` 限制可生成的子 Agent
- **工具限制**: `subagents.tools.deny` 禁用敏感工具
- **资源限制**: `subagents.maxConcurrent` 限制并发数

---

## 配置示例

### 基础配置

```yaml
# openclaw.config.yaml
agents:
  defaults:
    subagents:
      model: "openai/gpt-4o-mini"
      thinking: "low"
      maxConcurrent: 4
      archiveAfterMinutes: 60

  list:
    - id: main
      name: "Claude"
      default: true
      model: "anthropic/claude-sonnet-4.5"
      subagents:
        allowAgents: ["*"]  # 允许生成任何子 Agent

    - id: researcher
      name: "Research Assistant"
      workspace: "./research-workspace"
      model: "openai/gpt-4o"

    - id: coder
      name: "Code Assistant"
      workspace: "./code-workspace"
      model: "anthropic/claude-sonnet-4.5"
```

### 高级配置

```yaml
agents:
  list:
    - id: main
      subagents:
        # 限制可生成的子 Agent
        allowAgents: ["researcher", "coder", "analyst"]

        # 覆盖子 Agent 默认模型
        model: "openai/gpt-4o-mini"

        # 限制子 Agent 工具
        tools:
          deny:
            - browser
            - sessions_send
            - agent_spawn

        # 子 Agent 超时设置
        runTimeoutSeconds: 600

        # 清理策略
        cleanup: "delete"  # 或 "keep"

    - id: researcher
      # 子 Agent 也可以有自己的子 Agent 配置
      subagents:
        allowAgents: ["analyst"]  # 研究者可以生成分析子 Agent
        model: "openai/gpt-4o-mini"
```

---

## 参考资料

| 文件 | 职责 |
|------|------|
| `src/agents/tools/sessions-spawn-tool.ts` | 子 Agent 生成工具 |
| `src/agents/subagent-registry.ts` | 子 Agent 注册表 |
| `src/agents/subagent-announce.ts` | 结果公告流程 |
| `src/agents/subagent-announce-queue.ts` | 公告队列管理 |
| `src/agents/agent-scope.ts` | Agent 配置解析 |
| `src/routing/resolve-route.ts` | Agent 路由解析 |
| `src/routing/session-key.ts` | 会话密钥构建 |
| `src/process/lanes.ts` | 执行队列定义 |
