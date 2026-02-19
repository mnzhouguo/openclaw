# Agentic Loop：深度解析 LLM Agent 的循环执行机制

**——OpenClaw 架构剖析与前沿研究综述**

> 作者：Claude Opus 4.6
> 日期：2025-01-26
> 基于：OpenClaw (openclaw/openclaw) commit 8fae55e

---

## 摘要

Agentic Loop（代理循环）是现代 LLM Agent 的核心执行范式，描述了 Agent 如何通过 **观察-推理-行动-观察** 的迭代循环与环境交互。本文深入分析 OpenClaw 项目中的 Agentic Loop 实现机制，结合当前主流研究范式，阐述这一架构的技术细节、设计权衡与发展趋势。

**关键词**: Agentic Loop, ReAct, Tool Use, 流式处理, 压缩, 多轮对话

---

## 目录

1. [Agentic Loop 概念辨析](#1-agentic-loop-概念辨析)
2. [OpenClaw 的循环执行架构](#2-openclaw-的循环执行架构)
3. [核心循环：从 Prompt 到 Response](#3-核心循环从-prompt-到-response)
4. [工具调用与结果集成](#4-工具调用与结果集成)
5. [流式处理与中间输出](#5-流式处理与中间输出)
6. [压缩：上下文管理的艺术](#6-压缩上下文管理的艺术)
7. [错误处理与回退](#7-错误处理与回退)
8. [前沿研究与趋势](#8-前沿研究与趋势)
9. [总结](#9-总结)

---

## 1. Agentic Loop 概念辨析

### 1.1 什么是 Agentic Loop？

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AGENTIC LOOP PATTERN                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    ┌─────────┐      ┌─────────┐      ┌─────────┐      ┌─────────┐        │
│    │ OBSERVE │  ──▶ │ REASON  │  ──▶ │  ACT    │  ──▶ │ OBSERVE │        │
│    └─────────┘      └─────────┘      └─────────┘      └─────────┘        │
│         ▲                                    │                             │
│         └────────────────────────────────────┘                             │
│                    (反馈循环)                                                │
│                                                                             │
│  • OBSERVE: 感知环境状态（用户消息、工具结果、系统上下文）                   │
│  • REASON: 基于 LLM 的推理决策（Chain-of-Thought、ReAct）                  │
│  • ACT: 执行操作（回复用户、调用工具、更新状态）                             │
│  • 重复循环直到任务完成                                                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 与传统对话的区别

| 特性 | 传统 Chatbot | Agentic Loop |
|------|-------------|--------------|
| **交互模式** | 单轮问答 | 多轮迭代 |
| **能力边界** | 仅文本生成 | 工具调用、状态管理 |
| **决策方式** | 直接响应 | 观察→推理→行动循环 |
| **上下文管理** | 被动累积 | 主动压缩 |
| **执行流程** | 线性 | 可能非线性（工具调用链） |

### 1.3 学术基础：ReAct 范式

**ReAct (Reasoning + Acting)** 由 Yao et al. (2022) 提出，其核心思想是将 **推理轨迹** 与 **动作执行** 融合：

```
Thought 1: 用户想查看天气，我需要使用 weather 工具
Action 1: weather(location="Beijing")
Observation 1: 温度 22°C，晴
Thought 2: 用户得到了天气信息，可以回复
Action 2: finish("北京今天温度 22°C，天气晴朗")
```

**关键论文**：
- ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al., 2022)
- Chain-of-Thought Prompting Elicits Reasoning (Wei et al., 2022)
- Toolformer: Language Models Can Teach Themselves to Use Tools (Schick et al., 2023)
- Function Calling (OpenAI, 2023)

---

## 2. OpenClaw 的循环执行架构

### 2.1 核心代码结构

```
src/agents/
├── pi-embedded-runner/
│   ├── run.ts                    # 主运行入口
│   ├── run/attempt.ts            # 单次运行尝试
│   ├── run/params.ts             # 运行参数
│   ├── compact.ts                # 会话压缩
│   ├── lanes.ts                  # 执行队列隔离
│   └── ...
├── pi-embedded-subscribe.ts      # 流式事件订阅
├── pi-tools.ts                   # 工具定义
└── pi-embedded-helpers.ts       # 辅助函数
```

### 2.2 执行流程概览

**来源**: `src/agents/pi-embedded-runner/run.ts:158-200`

```typescript
// 简化后的核心流程
async function runEmbeddedPiAgent(params) {
  // 1. 队列隔离（session lane + global lane）
  const sessionLane = resolveSessionLane(params.sessionKey);
  const globalLane = resolveGlobalLane(params.lane);

  return enqueueSession(() =>
    enqueueGlobal(async () => {
      // 2. 准备阶段：解析模型、认证、工作区
      const { provider, modelId, agentDir } = resolveModelConfig(params);

      // 3. 创建/恢复 SessionManager
      const sessionManager = await prepareSessionForRun({
        sessionFile, workspaceDir, agentDir
      });

      // 4. 订阅流事件（核心循环）
      const subscription = subscribeEmbeddedPiSession({
        session: sessionManager,
        onToolResult: params.onToolResult,    // 工具结果回调
        onPartialReply: params.onPartialReply, // 流式输出回调
        onReasoningStream: params.onReasoningStream, // 推理流回调
        // ...
      });

      // 5. 发起 Prompt
      await sessionManager.prompt(params.prompt);

      // 6. 等待完成/中断
      await waitForCompletion(sessionManager);

      // 7. 返回结果
      return buildResult(subscription);
    })
  );
}
```

---

## 3. 核心循环：从 Prompt 到 Response

### 3.1 循环状态机

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AGENTIC LOOP STATE MACHINE                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌───────────┐  │
│  │   START     │───▶│  PROMPTING  │───▶│  STREAMING  │───▶│  FINISHED  │  │
│  └─────────────┘    └─────────────┘    └─────────────┘    └───────────┘  │
│       │                    │                    │                    ▲        │
│       │                    ▼                    ▼                    │        │
│       │              ┌─────────────┐    ┌─────────────┐             │        │
│       │              │  COMPACTING │    │ TOOL_CALLS  │◀────────────┘        │
│       │              │   (后台)    │    │ (继续循环)   │             │        │
│       │              └─────────────┘    └─────────────┘             │        │
│       │                                                                     │
│       └───────────────► ERROR/FALLBACK ◄─────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Prompt 阶段

**来源**: `src/agents/pi-embedded-runner/run/attempt.ts:733-846`

```typescript
// 1. 执行 before_agent_start hooks（插件扩展点）
if (hookRunner?.hasHooks("before_agent_start")) {
  const hookResult = await hookRunner.runBeforeAgentStart({
    prompt: params.prompt,
    messages: activeSession.messages,
  });
  // 允许插件注入上下文
  if (hookResult?.prependContext) {
    effectivePrompt = `${hookResult.prependContext}\n\n${params.prompt}`;
  }
}

// 2. 修复孤儿用户消息（防止连续用户角色错误）
const leafEntry = sessionManager.getLeafEntry();
if (leafEntry?.type === "message" && leafEntry.message.role === "user") {
  // 回退到父节点或重置叶节点
  sessionManager.branch(leafEntry.parentId);
  activeSession.agent.replaceMessages(sanitizedMessages);
}

// 3. 检测和加载图像（多模态支持）
const imageResult = await detectAndLoadPromptImages({
  prompt: effectivePrompt,
  workspaceDir: effectiveWorkspace,
  model: params.model,
  existingImages: params.images,
  historyMessages: activeSession.messages,
});

// 4. 注入历史图像到原位置
injectHistoryImagesIntoMessages(
  activeSession.messages,
  imageResult.historyImagesByIndex
);

// 5. 发起 Prompt
await sessionManager.prompt(effectivePrompt, { images: imageResult.images });
```

### 3.3 Streaming 阶段：事件订阅

**来源**: `src/agents/pi-embedded-subscribe.ts:32-200`

```typescript
export function subscribeEmbeddedPiSession(params) {
  const state: EmbeddedPiSubscribeState = {
    assistantTexts: [],
    toolMetas: [],
    reasoningMode: params.reasoningMode ?? "off",
    blockReplyBreak: params.blockReplyBreak ?? "text_end",
    // ...
  };

  // 核心：订阅 Session 事件流
  const handler = createEmbeddedPiSessionEventHandler({
    session: params.session,
    state,

    // 文本增量事件
    onTextDelta: (delta) => {
      state.deltaBuffer += delta;
      params.onPartialReply?.({ text: state.deltaBuffer });
    },

    // 助手消息开始
    onAssistantMessage: (message) => {
      resetAssistantMessageState();
      params.onAssistantMessageStart?.(message);
    },

    // 工具调用事件
    onToolCall: (toolCall) => {
      const toolMeta = {
        id: toolCall.id,
        name: toolCall.name,
        arguments: toolCall.arguments,
        status: "pending"
      };
      state.toolMetaById.set(toolCall.id, toolMeta);
      state.toolMetas.push(toolMeta);
    },

    // 工具结果事件
    onToolResult: (toolResult) => {
      const toolMeta = state.toolMetaById.get(toolResult.toolCallId);
      if (toolMeta) {
        toolMeta.status = toolResult.error ? "error" : "ok";
        toolMeta.result = toolResult.result;
      }
      params.onToolResult?.(toolResult);
    },

    // 消息完成事件
    onMessageDone: (message) => {
      finalizeAssistantTexts({ text: message.text, ... });
    },

    // 运行完成事件
    onDone: (reason) => {
      cleanup();
      return buildFinalResult(state);
    }
  });

  return handler;
}
```

---

## 4. 工具调用与结果集成

### 4.1 工具调用流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  TOOL CALL EXECUTION FLOW                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. LLM 生成 tool_call                                                      │
│     { "name": "web_search", "arguments": "{\"query\": \"...\"}" }            │
│                                                                             │
│  2. onToolCall 事件触发                                                      │
│     ├─ 记录到 state.toolMetaById                                            │
│     ├─ state.toolMetas.push({ id, name, status: "pending" })                │
│     └─ 触发 params.onToolResult?                                            │
│                                                                             │
│  3. 工具执行（在沙箱中）                                                    │
│     ├─ 检查工具权限（tool-policy）                                           │
│     ├─ 执行工具逻辑                                                          │
│     └─ 返回结果                                                              │
│                                                                             │
│  4. onToolResult 事件触发                                                    │
│     ├─ 更新 toolMeta.status = "ok" | "error"                               │
│     ├─ 工具结果格式化（markdown/plain）                                     │
│     └─ 添加到下一轮上下文                                                    │
│                                                                             │
│  5. 继续循环（LLM 看到工具结果后继续生成）                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 OpenClaw 工具生态

**来源**: `src/agents/tool-display.json`

| 工具类别 | 核心工具 | 功能描述 |
|---------|---------|----------|
| **文件操作** | read, write, edit, apply_patch | 文件读写、编辑、打补丁 |
| **执行** | exec, process | 命令执行、进程管理 |
| **网络** | web_search, web_fetch | 网页搜索、抓取 |
| **浏览器** | browser | 自动化浏览器操作 |
| **消息** | message.send, message.poll | 跨平台消息发送 |
| **会话** | sessions_spawn, sessions_send | 子 Agent 生成、会话通信 |
| **记忆** | memory_search, memory_get | 知识库检索 |
| **Cron** | cron.add, cron.run | 定时任务管理 |
| **Canvas/Nodes** | canvas, nodes | UI 交互、移动节点 |

### 4.3 工具结果格式化

```typescript
// src/agents/pi-embedded-subscribe.ts
function formatToolResult(result: unknown, format: ToolResultFormat): string {
  if (format === "markdown") {
    return formatToolMarkdown(result);  // Markdown 格式
  } else if (format === "plain") {
    return formatToolPlain(result);     // 纯文本格式
  }
  return String(result);
}
```

---

## 5. 流式处理与中间输出

### 5.1 流式事件流

```typescript
// pi-coding-agent 事件流
AssistantMessageEventStream
├── "text_delta"     // 文本增量
├── "tool_call"      // 工具调用
├── "tool_result"    // 工具结果
├── "content_done"   // 内容完成
├── "message_done"   // 消息完成
└── "done"           // 运行完成
```

### 5.2 分块流式输出 (Block Reply Streaming)

OpenClaw 支持将长回复分块发送，提升用户体验：

```typescript
// src/agents/pi-embedded-block-chunker.ts
export class EmbeddedBlockChunker {
  private buffer = "";
  private minChars: number;
  private maxChars: number;

  shouldFlush(delta: string): boolean {
    this.buffer += delta;

    // 达到最大长度或遇到段落分隔符时发送
    if (this.buffer.length >= this.maxChars) {
      return true;
    }

    if (this.breakPreference === "paragraph") {
      return /\n\n+$/u.test(this.buffer);
    }

    return false;
  }

  flush(): string {
    const chunk = this.buffer;
    this.buffer = "";
    return chunk;
  }
}
```

### 5.3 Reasoning 模式流

```typescript
// 推理轨迹流（如 OpenAI o1 模式）
if (reasoningMode === "stream") {
  session.on("reasoning_delta", (chunk) => {
    params.onReasoningStream?.({
      content: chunk.text,
      done: false
    });
  });
}
```

---

## 6. 压缩：上下文管理的艺术

### 6.1 压缩触发条件

```typescript
// src/agents/pi-embedded-runner/run.ts:174-200
const shouldCompact = (sessionTokens: number): boolean => {
  const contextWindow = modelInfo.contextWindow;
  const reserveTokens = reserveTokensFloor;  // 默认 20000
  const softThreshold = agentsDefaults?.memoryFlush?.softThresholdTokens; // 4000

  return sessionTokens > (contextWindow - reserveTokens - softThreshold);
};
```

### 6.2 两阶段压缩策略

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COMPACTION STRATEGY                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Phase 1: Memory Flush (软阈值触发)                                       │
│  ────────────────────────────────────────────────────────────────────────  │
│  Trigger: sessionTokens > contextWindow - reserve - softThreshold           │
│                                                                             │
│  System Message to Agent:                                                 │
│  "Pre-compaction memory flush. Store durable memories now                 │
│   (use memory/YYYY-MM-DD.md; create memory/ if needed).                   │
│   If nothing to store, reply with NO_REPLY."                              │
│                                                                             │
│  Goal: 在强制压缩前，让 Agent 主动保存重要信息到永久记忆                     │
│                                                                             │
│  ────────────────────────────────────────────────────────────────────────  │
│                                                                             │
│  Phase 2: Compaction (硬阈值触发)                                         │
│  ────────────────────────────────────────────────────────────────────────  │
│  Trigger: sessionTokens approaching contextWindow                          │
│                                                                             │
│  Process:                                                                   │
│  1. 提取最近 N 条完整消息（保持连贯性）                                      │
│  2. 使用 LLM 生成摘要                                                        │
│  3. 构建压缩后的历史：                                                       │
│     [SUMMARY] "用户想实现 X，讨论了方案 A 和 B，决定使用..."                   │
│     [Turn N-2] User: "详细讨论方案 A"                                        │
│     [Turn N-1] Assistant: "方案 A 的分析..."                                 │
│     [Turn N] User: "那方案 B 呢？"                                             │
│  4. 保存到 transcript.jsonl                                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 6.3 压缩代码实现

**来源**: `src/agents/pi-embedded-runner/compact.ts`

```typescript
export async function compactEmbeddedPiSession(params) {
  const { sessionManager, workspaceDir, config } = params;

  // 1. 提取完整对话历史
  const messages = sessionManager.getSessionMessages();

  // 2. 构建压缩提示词
  const compactPrompt = buildCompactPrompt(messages, {
    maxTokens: contextWindow - reserveTokensFloor,
    preserveRecentTurns: 5
  });

  // 3. 调用 LLM 生成摘要（使用独立会话）
  const compactResult = await runCompactionAgent({
    prompt: compactPrompt,
    model: params.model,
    workspaceDir
  });

  // 4. 应用压缩结果
  sessionManager.compact({
    summary: compactResult.summary,
    firstKeptEntryId: compactResult.firstKeptEntryId
  });

  return { ok: true, compacted: true };
}
```

---

## 7. 错误处理与回退

### 7.1 错误分类

**来源**: `src/agents/pi-embedded-helpers.ts`

| 错误类型 | 检测方法 | 处理策略 |
|---------|---------|----------|
| **Auth Error** | `isAuthAssistantError` | 切换认证配置或重试 |
| **Rate Limit** | `isRateLimitAssistantError` | 指数退避重试 |
| **Context Overflow** | `isLikelyContextOverflowError` | 触发压缩或重置 |
| **Compaction Failure** | `isCompactionFailureError` | 会话重置 |
| **Timeout** | `isTimeoutErrorMessage` | 中止运行 |

### 7.2 模型回退机制

```typescript
// src/agents/model-fallback.ts
export async function runWithModelFallback(params) {
  const { model, fallbacks } = resolveModelFallbacks(params.config);

  for (const fallbackModel of [model, ...fallbacks]) {
    try {
      return await runAgent({ model: fallbackModel, ...params });
    } catch (err) {
      if (isFatalError(err)) throw err;
      // 尝试下一个回退模型
      continue;
    }
  }

  throw new Error("All models failed");
}
```

### 7.3 重试逻辑

```typescript
// 瞬时 HTTP 错误重试
if (isTransientHttpError(err)) {
  await delay(TRANSIENT_HTTP_RETRY_DELAY_MS);
  continue; // 重试循环
}

// 压缩失败后的会话重置
if (isCompactionFailureError(err)) {
  const didReset = await resetSessionAfterCompactionFailure(err.message);
  if (didReset) continue;
}
```

---

## 8. 前沿研究与趋势

### 8.1 当前主流 Agent 框架对比

| 框架 | 核心特性 | Agentic Loop 实现 |
|------|---------|------------------|
| **LangChain** | Tool Agent, AgentExecutor | `loop` 方法迭代执行工具 |
| **AutoGPT** | 自主目标达成 | ReAct 循环 + 计划反思 |
| **BabyAGI** | 任务分解执行 | 循环: plan → execute → reflect |
| **OpenAI o1** | 隐式推理 | 内部 thinking → 行动 |
| **OpenClaw** | 本地优先、多平台 | 流式工具调用 + 压缩 |

### 8.2 研究趋势 (2024-2025)

#### 8.2.1 推理-行动融合

**OpenAI o1 系列模型** 引入了显式的推理阶段：

```
用户问题
    │
    ▼
[Thinking Phase - 隐藏]
"我需要先分析这个问题...考虑因素 A、B、C..."
    │
    ▼
[Action Phase - 可见]
"基于以上分析，我建议..."
```

**OpenClaw 的支持**：通过 `reasoningLevel: "on" | "stream"` 配置。

#### 8.2.2 工具学习 (Tool Learning)

**Toolformer (Schick et al., 2023)** 展示了 LLM 可以自我学习使用工具：

```python
# Toolformer 的 API 生成学习
API_call("web_search(query='weather Tokyo')")
# → 通过自监督学习 API 调用时机
```

**OpenClaw 的实现**：
- 工具定义在 `pi-tools.ts` 中
- 自动生成工具 Schema
- 支持自定义工具扩展

#### 8.2.3 多 Agent 协同

**趋势**: 从单一 Agent 到 Agent 团队协作。

**OpenClaw 实现**：
- `sessions_spawn` 工具生成子 Agent
- 基于角色的路由绑定
- 结果自动回传

#### 8.2.4 长上下文与记忆

**研究方向**:
- 无限上下文 (Infinite Context)
- 层次化记忆 (Hierarchical Memory)
- 向量检索增强 (RAG)

**OpenClaw 实现**：
- 混合搜索 (向量 + BM25)
- 自动压缩机制
- 本地优先存储

### 8.3 学术论文引用

```bibtex
@article{react2022,
  title={ReAct: Synergizing Reasoning and Acting in Language Models},
  author={Yao, Shunyu and Zhao, Jeffrey and Durrett, George},
  journal={ICML},
  year={2022}
}

@article{chainofthought2022,
  title={Chain-of-Thought Prompting Elicits Reasoning in Large Language Models},
  author={Wei, Jason and Tay, Yi and Bommasani, Rishi},
  journal={NeurIPS},
  year={2022}
}

@article{toolformer2023,
  title={Toolformer: Language Models Can Teach Themselves to Use Tools},
  author={Schick, Timo and Schütze, Hinrich},
  journal={ICML},
  year={2023}
}

@article{functioncalling2023,
  title={OpenAI Function Calling},
  author={OpenAI},
  year={2023},
  howpublished={https://openai.com/blog/function-calling-and-other-api-updates}
}
```

---

## 9. 总结

### 9.1 OpenClaw Agentic Loop 的特点

1. **事件驱动架构**: 基于 `AssistantMessageEventStream` 的流式处理
2. **工具优先设计**: 完整的工具生态系统，支持沙箱隔离
3. **智能上下文管理**: Memory Flush + Compaction 两阶段压缩
4. **多提供商支持**: Anthropic、OpenAI、Gemini、本地模型
5. **可扩展性**: Hook 系统、插件机制、自定义工具

### 9.2 核心代码索引

| 功能 | 文件路径 |
|------|---------|
| 主运行入口 | `src/agents/pi-embedded-runner/run.ts` |
| 单次运行尝试 | `src/agents/pi-embedded-runner/run/attempt.ts` |
| 流式事件订阅 | `src/agents/pi-embedded-subscribe.ts` |
| 会话压缩 | `src/agents/pi-embedded-runner/compact.ts` |
| 错误处理 | `src/agents/pi-embedded-helpers.ts` |
| 工具定义 | `src/agents/pi-tools.ts` |
| 模型回退 | `src/agents/model-fallback.ts` |

### 9.3 设计哲学

OpenClaw 的 Agentic Loop 实现体现了以下设计原则：

- **本地优先**: 所有数据和状态保存在本地
- **透明可调试**: 完整的日志、转储、追踪
- **渐进增强**: 从基础对话到工具使用到推理
- **弹性设计**: 多层次错误处理和回退机制

---

**参考文献**

1. ReAct: Synergizing Reasoning and Acting in Language Models. Yao et al., ICML 2022.
2. Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. Wei et al., NeurIPS 2022.
3. Toolformer: Language Models Can Teach Themselves to Use Tools. Schick et al., ICML 2023.
4. OpenClaw Documentation. https://github.com/openclaw/openclaw

---

*本文基于 OpenClaw 源码分析，结合当前 Agent 研究前沿，旨在为开发者提供深入的技术参考。*
