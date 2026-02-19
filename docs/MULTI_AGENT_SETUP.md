# OpenClaw 多 Agent 定义指南

> 如何在 OpenClaw 中定义和配置多个 Agent

## 目录

1. [基础结构](#基础结构)
2. [Agent 配置字段](#agent-配置字段)
3. [路由绑定](#路由绑定)
4. [工作区隔离](#工作区隔离)
5. [完整示例](#完整示例)

---

## 基础结构

### 最小配置

```yaml
# openclaw.config.yaml
agents:
  list:
    - id: main
      name: "主助手"

    - id: work
      name: "工作助手"
```

### 完整结构

```yaml
agents:
  # 全局默认值 (所有 Agent 继承)
  defaults:
    model: "anthropic/claude-sonnet-4.5"
    subagents:
      model: "openai/gpt-4o-mini"
      maxConcurrent: 4

  # Agent 列表
  list:
    - id: main
      default: true
      name: "主助手"
      # ... 其他配置

    - id: coder
      name: "代码助手"
      # ... 其他配置
```

---

## Agent 配置字段

### 完整类型定义

```typescript
interface AgentConfig {
  // ===== 必填 =====
  id: string;                    // 唯一标识符 (a-z, 0-9, -)

  // ===== 基本信息 =====
  default?: boolean;             // 标记为默认 Agent
  name?: string;                 // 显示名称

  // ===== 路径配置 =====
  workspace?: string;             // 工作区路径 (默认: ~/.openclaw/workspace-<id>)
  agentDir?: string;              // Agent 状态目录

  // ===== 模型配置 =====
  model?: string | {
    primary?: string;             // 主模型 (provider/model)
    fallbacks?: string[];        // 回退模型列表
  };

  // ===== 能力配置 =====
  skills?: string[];             // 技能白名单 (省略=全部, 空数组=禁用)

  // ===== 记忆配置 =====
  memorySearch?: {
    enabled?: boolean;
    provider?: string;
    // ... 其他记忆设置
  };

  // ===== 子 Agent 配置 =====
  subagents?: {
    allowAgents?: string[];       // 允许生成的子 Agent ID ("*" = 任意)
    model?: string | {
      primary?: string;
      fallbacks?: string[];
    };
    maxConcurrent?: number;       // 最大并发子 Agent 数
    archiveAfterMinutes?: number; // 归档时间 (默认 60)
  };

  // ===== 沙箱配置 =====
  sandbox?: {
    mode?: "off" | "non-main" | "all";
    workspaceAccess?: "none" | "ro" | "rw";
    scope?: "session" | "agent" | "shared";
    docker?: { ... };
    browser?: { ... };
  };

  // ===== 工具限制 =====
  tools?: {
    subagents?: {
      deny?: string[];           // 子 Agent 禁用的工具
      allow?: string[];           // 子 Agent 允许的工具
    };
  };

  // ===== 身份配置 =====
  identity?: {
    name?: string;
    emoji?: string;
    avatar?: string;
    theme?: string;
  };

  // ===== 其他 =====
  humanDelay?: { ... };
  heartbeat?: { ... };
  groupChat?: { ... };
}
```

---

## 路由绑定

### 绑定结构

```typescript
interface AgentBinding {
  agentId: string;               // 目标 Agent ID
  match: {
    channel: string;             // 平台 (discord, slack, telegram, etc.)
    accountId?: string;          // 账户实例 (多账号平台)
    peer?: {
      kind: "direct" | "group" | "channel";
      id: string;               // 用户/群组/频道 ID
    };
    guildId?: string;           // Discord 服务器 ID
    teamId?: string;            // Slack Workspace ID
    roles?: string[];            // Discord 角色 ID 列表
  };
}
```

### 匹配优先级

```
1. peer (精确匹配)          → 最高优先级
2. guild + roles             → Discord 服务器 + 角色
3. guild                    → Discord 服务器
4. team                     → Slack Workspace
5. account                  → 特定账户
6. channel                  → 整个平台
7. default                  → 兜底
```

### 绑定示例

```yaml
bindings:
  # Discord 特定用户 DM → 使用 admin Agent
  - agentId: admin
    match:
      channel: discord
      peer:
        kind: direct
        id: "123456789"

  # Discord 特定服务器的管理员角色 → 使用 admin Agent
  - agentId: admin
    match:
      channel: discord
      guildId: "987654321"
      roles:
        - "111111111"  # Admin role ID
        - "222222222"  # Moderator role ID

  # Discord 特定服务器 → 使用 work Agent
  - agentId: work
    match:
      channel: discord
      guildId: "987654321"

  # Slack 特定频道 → 使用 coder Agent
  - agentId: coder
    match:
      channel: slack
      teamId: "T12345"

  # WhatsApp 个人账号 → 使用 personal Agent
  - agentId: personal
    match:
      channel: whatsapp
      accountId: "personal"

  # Telegram 全部 → 使用 main Agent
  - agentId: main
    match:
      channel: telegram
```

---

## 工作区隔离

### 目录结构

```
~/.openclaw/
├── workspace/              # main Agent 默认工作区
│   ├── AGENTS.md
│   ├── SOUL.md
│   ├── MEMORY.md
│   ├── memory/
│   └── skills/
│
├── workspace-coder/        # coder Agent 独立工作区
│   ├── AGENTS.md
│   ├── SOUL.md
│   └── memory/
│
├── workspace-researcher/   # researcher Agent 独立工作区
│   ├── AGENTS.md
│   ├── SOUL.md
│   └── memory/
│
├── agents/                # Agent 状态目录
│   ├── main/
│   ├── coder/
│   └── researcher/
│
└── sessions/             # 会话存储
    ├── agent:main:...
    ├── agent:coder:...
    └── agent:researcher:...
```

### 自定义工作区路径

```yaml
agents:
  list:
    # 使用相对路径 (相对于 ~/.openclaw/)
    - id: coder
      workspace: "./workspace-coder"

    # 使用绝对路径
    - id: researcher
      workspace: "/home/user/projects/research-workspace"

    # 使用 ~ 展开
    - id: personal
      workspace: "~/Documents/personal-assistant"
```

### 工作区文件

| 文件 | 用途 | 作用域 |
|------|------|--------|
| **AGENTS.md** | Agent 能力描述 | 子 Agent 可见 |
| **SOUL.md** | 个性、语调、边界 | 仅本 Agent |
| **MEMORY.md** | 长期记忆 | 仅本 Agent |
| **memory/** | 每日日志 | 仅本 Agent |
| **USER.md** | 用户信息 | 仅本 Agent |
| **TOOLS.md** | 工具使用指南 | 子 Agent 可见 |

---

## 完整示例

### 示例 1: 个人 + 工作 Agent

```yaml
# openclaw.config.yaml
agents:
  defaults:
    model: "anthropic/claude-sonnet-4.5"
    subagents:
      model: "openai/gpt-4o-mini"
      maxConcurrent: 3

  list:
    # 个人助手
    - id: personal
      default: true
      name: "Claude"
      model: "anthropic/claude-sonnet-4.5"
      workspace: "./workspace-personal"
      identity:
        name: "Claude"
        emoji: "🤖"
        theme: "calm"

    # 工作助手
    - id: work
      name: "Work Assistant"
      model: "anthropic/claude-opus-4.6"
      workspace: "./workspace-work"
      subagents:
        allowAgents: ["researcher", "coder"]
        maxConcurrent: 5
      identity:
        name: "WorkBot"
        emoji: "💼"
        theme: "professional"

  # 路由绑定
bindings:
  # WhatsApp 个人账号 → personal
  - agentId: personal
    match:
      channel: whatsapp
      accountId: "personal"

  # WhatsApp 工作账号 → work
  - agentId: work
    match:
      channel: whatsapp
      accountId: "business"

  # Slack 工作区 → work
  - agentId: work
    match:
      channel: slack
      teamId: "T12345"
```

### 示例 2: 专用角色 Agent

```yaml
agents:
  list:
    # 管理员 Bot
    - id: admin
      name: "Admin Bot"
      model: "anthropic/claude-opus-4.6"
      workspace: "./workspace-admin"
      skills:
        - user-management
        - server-configuration
        - audit-logs

    # 版主 Bot
    - id: moderator
      name: "Moderator Bot"
      model: "anthropic/claude-sonnet-4.5"
      workspace: "./workspace-moderator"
      skills:
        - message-filtering
        - spam-detection
        - warning-system

    # 通用 Bot
    - id: general
      name: "General Bot"
      default: true
      model: "anthropic/claude-sonnet-4.5"
      workspace: "./workspace-general"

bindings:
  # 服务器管理员角色 → admin
  - agentId: admin
    match:
      channel: discord
      guildId: "987654321"
      roles:
        - "111111111"  # Admin role

  # 版主角色 → moderator
  - agentId: moderator
    match:
      channel: discord
      guildId: "987654321"
      roles:
        - "222222222"  # Moderator role

  # 服务器其他成员 → general
  - agentId: general
    match:
      channel: discord
      guildId: "987654321"
```

### 示例 3: 技能专用 Agent

```yaml
agents:
  list:
    # 研究助手
    - id: researcher
      name: "Research Assistant"
      model: "openai/gpt-4o"
      workspace: "./workspace-researcher"
      skills:
        - web-search
        - academic-db
        - paper-analysis
        - citation-format

    # 代码助手
    - id: coder
      name: "Code Assistant"
      model: "anthropic/claude-sonnet-4.5"
      workspace: "./workspace-coder"
      skills:
        - typescript
        - python
        - rust
        - code-review
        - debugging
      subagents:
        allowAgents: ["tester"]
        model: "openai/gpt-4o-mini"

    # 测试助手
    - id: tester
      name: "Test Assistant"
      model: "openai/gpt-4o-mini"
      workspace: "./workspace-tester"
      skills:
        - test-generation
        - tdd-framework

bindings:
  # 所有平台默认 → researcher
  - agentId: researcher
    match:
      channel: discord
      guildId: "111111111"

  # 开发频道 → coder
  - agentId: coder
    match:
      channel: discord
      guildId: "111111111"
      peer:
        kind: channel
        id: "222222222"  # #development channel

  # 测试频道 → tester
  - agentId: tester
    match:
      channel: discord
      guildId: "111111111"
      peer:
        kind: channel
        id: "333333333"  # #testing channel
```

### 示例 4: 语言专用 Agent

```yaml
agents:
  list:
    # 英文助手
    - id: english
      name: "English Assistant"
      model: "anthropic/claude-sonnet-4.5"
      workspace: "./workspace-english"
      identity:
        name: "English Bot"
        theme: "friendly"
      skills:
        - english-grammar
        - writing-style
        - proofreading

    # 中文助手
    - id: chinese
      name: "中文助手"
      model: "anthropic/claude-sonnet-4.5"
      workspace: "./workspace-chinese"
      identity:
        name: "中文助手"
        theme: "polite"
      skills:
        - chinese-writing
        - translation
        - cultural-context

bindings:
  # 英文频道 → english
  - agentId: english
    match:
      channel: discord
      guildId: "123456"
      peer:
        kind: channel
        id: "789012"  # #english channel

  # 中文频道 → chinese
  - agentId: chinese
    match:
      channel: discord
      guildId: "123456"
      peer:
        kind: channel
        id: "789013"  # #中文 channel
```

---

## Agent 继承规则

### 默认值继承

```yaml
agents:
  defaults:
    model: "anthropic/claude-sonnet-4.5"
    subagents:
      model: "openai/gpt-4o-mini"
      maxConcurrent: 4

  list:
    # main 继承所有默认值
    - id: main
      default: true

    # work 覆盖 subagents.maxConcurrent
    - id: work
      subagents:
        maxConcurrent: 8    # 覆盖默认的 4
```

### 子 Agent 配置继承

```yaml
agents:
  defaults:
    subagents:
      model: "openai/gpt-4o-mini"
      maxConcurrent: 4

  list:
    # main 可以生成任意子 Agent，使用默认配置
    - id: main
      default: true
      subagents:
        allowAgents: ["*"]

    # work 只能生成特定子 Agent，使用自己的模型配置
    - id: work
      subagents:
        allowAgents: ["coder", "tester"]
        model: "anthropic/claude-haiku-4.2"  # 覆盖默认
```

---

## CLI 命令

```bash
# 列出所有 Agent
openclaw agents list

# 添加新 Agent
openclaw agents add my-agent --workspace ./workspace-my-agent

# 设置 Agent 身份
openclaw agents set-identity --agent my-agent --name "My Bot" --emoji "🤖"

# 列出绑定
openclaw agents list --bindings

# 与特定 Agent 交互
openclaw --agent my-agent chat

# 查看当前 Agent
openclaw agents current

# 切换默认 Agent
openclaw agents default my-agent
```

---

## 常见问题

### Q1: 如何设置默认 Agent？

```yaml
agents:
  list:
    - id: main
      default: true    # 标记为默认
```

### Q2: Agent ID 命名规则？

- 只能包含: 小写字母 (a-z)、数字 (0-9)、连字符 (-)
- 必须以字母开头
- 例如: `main`, `work-bot`, `ai-assistant-2`

### Q3: 如何让 Agent 共享记忆？

目前每个 Agent 有独立的记忆。如需共享，可以：

1. 使用符号链接共享 `MEMORY.md`
2. 使用 `sessions_send` 工具在 Agent 间通信
3. 使用子 Agent 机制保持关联

### Q4: 一个频道可以使用多个 Agent 吗？

可以，通过绑定规则：
- 不同角色使用不同 Agent (基于 `roles`)
- 不同子频道使用不同 Agent (基于 `peer.id`)

### Q5: 子 Agent 继承父 Agent 的配置吗？

不完全继承。子 Agent：
- 使用自己的 `agentId` 对应的配置
- 只能看到父 Agent 的 `AGENTS.md` 和 `TOOLS.md`
- 工作区与父 Agent 独立
