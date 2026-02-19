# 多 Agent 使用场景指南

> 什么情况下应该使用多 Agent 配置

## 目录

1. [核心概念](#核心概念)
2. [典型使用场景](#典型使用场景)
3. [场景选择指南](#场景选择指南)

---

## 核心概念

### 什么是"一个 Agent"？

一个 Agent 是一个**完全隔离的 AI 大脑**，拥有独立的：

| 组件 | 隔离内容 |
|--------|----------|
| **工作区** | `AGENTS.md`, `SOUL.md`, `MEMORY.md`, `memory/` |
| **认证** | `~/.openclaw/agents/<agentId>/agent/auth-profiles.json` |
| **会话** | `~/.openclaw/agents/<agentId>/sessions/` |
| **能力** | 不同的 `skills` 和工具配置 |

### 多 Agent vs 单 Agent

| 特性 | 单 Agent | 多 Agent |
|--------|----------|----------|
| **配置复杂度** | 简单 | 较复杂 |
| **资源隔离** | 无 | 完全隔离 |
| **用途** | 通用助手 | 专业化分工 |
| **适用场景** | 个人使用 | 团队/多用途 |

---

## 典型使用场景

### 场景 1: 个人生活 vs 工作分离

**需求描述**：
- 希望私事（购物、旅行、娱乐）和工作相关对话完全分开
- 工作内容不希望出现在个人对话历史中
- 两者可能有不同的个性/语调

**解决方案**：

```yaml
agents:
  list:
    # 个人助手 - 轻松、友好
    - id: personal
      default: true
      name: "Claude"
      model: "anthropic/claude-sonnet-4.5"
      identity:
        name: "Claude"
        emoji: "🤖"
        theme: "friendly"
      workspace: "./workspace-personal"

    # 工作助手 - 专业、简洁
    - id: work
      name: "Work Assistant"
      model: "anthropic/claude-opus-4.6"
      identity:
        name: "WorkBot"
        emoji: "💼"
        theme: "professional"
      workspace: "./workspace-work"

bindings:
  # WhatsApp 个人账号 → personal
  - agentId: personal
    match: { channel: whatsapp, accountId: "personal" }

  # Slack 工作区 → work
  - agentId: work
    match: { channel: slack, teamId: "T12345" }
```

**收益**：
- ✅ 记忆完全隔离（生活/工作分开）
- ✅ 可以用不同模型（生活用便宜模型，工作用高阶模型）
- ✅ 不同个性（生活友好，工作专业）

---

### 场景 2: 家庭共享 vs 个人使用

**需求描述**：
- 家庭成员共用一个 WhatsApp 号
- 每个家庭成员需要独立的 AI 助手
- 家庭群聊需要专门的 Family Agent

**解决方案**：

```yaml
agents:
  list:
    # 爸爸的专用 Agent
    - id: dad
      name: "Dad's Assistant"
      workspace: "./workspace-dad"

    # 妈妈的专用 Agent
    - id: mom
      name: "Mom's Assistant"
      workspace: "./workspace-mom"

    # 家庭群专用 Agent
    - id: family
      name: "Family Bot"
      workspace: "./workspace-family"
      groupChat:
        mentionPatterns: ["@family", "@familybot"]

bindings:
  # 爸爸的 WhatsApp 消息 → dad
  - agentId: dad
    match:
      channel: whatsapp
      peer: { kind: direct, id: "+15551230001" }

  # 妈妈的 WhatsApp 消息 → mom
  - agentId: mom
    match:
      channel: whatsapp
      peer: { kind: direct, id: "+15551230002" }

  # 家庭群 → family
  - agentId: family
    match:
      channel: whatsapp
      peer: { kind: group, id: "120363900123@g.us" }
```

**收益**：
- ✅ 每个家庭成员有独立的记忆和上下文
- ✅ 家庭群可以有自己的个性
- ✅ 一个 WhatsApp 号服务全家

---

### 场景 3: 专业化能力分工

**需求描述**：
- 不同任务需要不同专业能力的 Agent
- 主 Agent 可以协调调用专门的子 Agent
- 例如：研究、编码、测试各司其职

**解决方案**：

```yaml
agents:
  list:
    # 主协调者
    - id: main
      default: true
      name: "Coordinator"
      subagents:
        allowAgents: ["researcher", "coder", "tester"]
        maxConcurrent: 5

    # 研究专家
    - id: researcher
      name: "Research Assistant"
      model: "openai/gpt-4o"
      skills: ["web-search", "academic-db", "citation"]
      workspace: "./workspace-researcher"

    # 编码专家
    - id: coder
      name: "Code Assistant"
      model: "anthropic/claude-sonnet-4.5"
      skills: ["typescript", "python", "rust", "code-review"]
      workspace: "./workspace-coder"

    # 测试专家
    - id: tester
      name: "Test Assistant"
      model: "openai/gpt-4o-mini"
      skills: ["test-generation", "tdd-framework"]
      workspace: "./workspace-tester"
```

**工作流程**：

```
用户: "帮我实现一个 TypeScript 装饰器编译插件"
    │
    ▼
主 Agent 分析任务，需要：
  1. 研究现有方案 → researcher 子 Agent
  2. 实现代码 → coder 子 Agent
  3. 编写测试 → tester 子 Agent
```

**收益**：
- ✅ 任务并行处理（研究 + 编码同时进行）
- ✅ 每个领域用最优模型
- ✅ 子 Agent 完成后自动报告结果

---

### 场景 4: 平台差异化服务

**需求描述**：
- 不同平台用户有不同期望
- WhatsApp 用于日常聊天（快速、友好）
- Telegram 用于深度工作（详细、专业）

**解决方案**：

```yaml
agents:
  list:
    # 日常聊天 Agent
    - id: chat
      name: "Everyday"
      model: "anthropic/claude-sonnet-4.5"
      identity:
        name: "Claude"
        theme: "casual"
        emoji: "💬"

    # 深度工作 Agent
    - id: deep
      name: "Deep Work"
      model: "anthropic/claude-opus-4.6"
      identity:
        name: "Opus"
        theme: "professional"
        emoji: "🧠"

bindings:
  # WhatsApp → chat
  - agentId: chat
    match: { channel: whatsapp }

  # Telegram → deep
  - agentId: deep
    match: { channel: telegram }
```

**收益**：
- ✅ WhatsApp 响应快速（便宜模型）
- ✅ Telegram 思考深入（高级模型）
- ✅ 用户在不同平台有不同体验

---

### 场景 5: 服务器/频道级权限控制

**需求描述**：
- Discord 服务器有不同的安全需求
- 管理员需要完全访问
- 普通成员有受限权限
- 特定频道使用专用 Agent

**解决方案**：

```yaml
agents:
  list:
    # 管理员 Agent - 完全权限
    - id: admin
      name: "Admin Bot"
      sandbox: { mode: "off" }

    # 版主 Agent - 有限权限
    - id: moderator
      name: "Moderator Bot"
      sandbox: { mode: "non-main" }
      tools:
        subagents:
          deny: ["browser", "exec"]

    # 普通 Agent - 最受限
    - id: general
      name: "General Bot"
      sandbox: { mode: "all" }
      tools:
        subagents:
          deny: ["exec", "write", "edit"]

bindings:
  # 管理员角色 → admin
  - agentId: admin
    match:
      channel: discord
      guildId: "987654321"
      roles: ["111111111"]  # Admin role ID

  # 版主角色 → moderator
  - agentId: moderator
    match:
      channel: discord
      guildId: "987654321"
      roles: ["222222222"]  # Moderator role ID

  # 服务器其他成员 → general
  - agentId: general
    match:
      channel: discord
      guildId: "987654321"

  # 特定开发频道 → coder（忽略角色）
  - agentId: coder
    match:
      channel: discord
      guildId: "987654321"
      peer:
        kind: channel
        id: "222222222"  # #development channel
```

**收益**：
- ✅ 基于角色的细粒度权限控制
- ✅ 不同频道不同能力
- ✅ 安全隔离（沙箱配置）

---

### 场景 6: 语言专用 Agent

**需求描述**：
- 多语言环境，不同语言频道
- 每种语言有文化差异
- 需要语言特定的能力

**解决方案**：

```yaml
agents:
  list:
    # 英文 Agent
    - id: english
      name: "English Assistant"
      identity:
        name: "English Bot"
        theme: "western"
      skills: ["english-grammar", "english-writing"]
      workspace: "./workspace-english"

    # 中文 Agent
    - id: chinese
      name: "中文助手"
      identity:
        name: "中文助手"
        theme: "polite"
      skills: ["chinese-writing", "chinese-culture"]
      workspace: "./workspace-chinese"

    # 日文 Agent
    - id: japanese
      name: "日本語アシスタント"
      identity:
        name: "日本語ボット"
        theme: "polite"
      skills: ["japanese-keigo", "japanese-writing"]
      workspace: "./workspace-japanese"

bindings:
  # #english 频道 → english
  - agentId: english
    match:
      channel: discord
      peer: { kind: channel, id: "789012" }

  # #中文 频道 → chinese
  - agentId: chinese
    match:
      channel: discord
      peer: { kind: channel, id: "789013" }

  # #japanese 频道 → japanese
  - agentId: japanese
    match:
      channel: discord
      peer: { kind: channel, id: "789014" }
```

**收益**：
- ✅ 文化适应性（礼貌程度、表达方式）
- ✅ 语言特定技能（敬语、语法）
- ✅ 独立的记忆上下文

---

## 场景选择指南

### 决策树

```
你需要多 Agent 吗？
    │
    ├─ 需要隔离不同类型的对话/记忆？
    │   │
    │   ├─ 是 → 考虑多 Agent
    │   │         │
    │   │         ├─ 生活 vs 工作？ → 场景 1
    │   │         ├─ 多个用户？ → 场景 2
    │   │         └─ 不同平台风格？ → 场景 4
    │   │
    │   └─ 否 → 单 Agent 够用
    │
    ├─ 需要专业化能力？
    │   │
    │   └─ 是 → 考虑子 Agent（场景 3）
    │
    ├─ 需要权限分级？
    │   │
    │   └─ 是 → 考虑基于角色的绑定（场景 5）
    │
    └─ 需要语言/文化差异化？
        │
        └─ 是 → 考虑语言专用 Agent（场景 6）
```

### 快速参考表

| 场景 | 推荐方案 | 复杂度 | 收益 |
|------|----------|----------|------|
| **个人使用** | 单 Agent | 低 | - |
| **生活+工作分离** | 2 Agent（personal/work） | 低 | 高 |
| **家庭共享** | 每人 1 Agent + 群组 Agent | 中 | 高 |
| **专业分工** | 主 Agent + 子 Agent | 高 | 很高 |
| **平台差异化** | 每平台 1 Agent | 低 | 中 |
| **权限控制** | 基于角色绑定 | 中 | 高 |
| **多语言** | 每语言 1 Agent | 中 | 中 |

---

## 什么时候不需要多 Agent

以下情况**单 Agent** 更合适：

| 场景 | 原因 |
|--------|--------|
| **个人使用** | 配置简单，记忆统一 |
| **轻度使用** | 多 Agent 增加管理复杂度 |
| **预算有限** | 多实例增加资源消耗 |
| **偶尔使用** | 无需复杂配置 |

---

## 总结

使用多 Agent 的核心原则：

1. **需要隔离** → 多 Agent
2. **需要分工** → 子 Agent
3. **需要差异化** → 平台/语言/角色专用 Agent
4. **保持简单** → 单 Agent 能用就不用复杂化
