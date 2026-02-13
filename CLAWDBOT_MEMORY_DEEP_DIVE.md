# Clawdbot Memory System: A Deep Dive into Local-First Semantic Architecture

**An In-Depth Technical Analysis of OpenClaw's Persistent Memory Architecture**

---

## Abstract

Clawdbot represents a paradigm shift in AI assistant design: a local-first, open-source personal AI that maintains persistent memory across sessions. Unlike cloud-hosted solutions like ChatGPT or Claude, Clawdbot keeps all memory, context, and personality on your local machine—giving you complete ownership and transparency.

This article provides a comprehensive technical analysis of Clawdbot's memory system, examining its architecture from first principles: file system storage, semantic indexing, hybrid retrieval, and intelligent compaction. We'll explore design decisions, examine actual source code, and understand why this architecture scales gracefully while maintaining privacy.

**Target Audience**: System architects, ML engineers, and developers building RAG systems or AI agents.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Context vs. Memory: The Fundamental Distinction](#context-vs-memory)
3. [Storage Layer: The Two-Tier File System](#storage-layer)
4. [Indexing Pipeline: From Markdown to Vectors](#indexing-pipeline)
5. [Retrieval System: Hybrid Search Architecture](#retrieval-system)
6. [Embedding Providers: Multi-Backend Strategy](#embedding-providers)
7. [Compaction & Memory Flush](#compaction--memory-flush)
8. [Session Management](#session-management)
9. [Multi-Agent Isolation](#multi-agent-isolation)
10. [Performance Optimizations](#performance-optimizations)
11. [Design Philosophy](#design-philosophy)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CLAWDBOT MEMORY SYSTEM                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐     │
│  │   Bootstrap      │     │   Memory Files   │     │  Session         │     │
│  │   Files          │     │   (Markdown)     │     │  Transcripts     │     │
│  │  ────────────    │     │  ────────────    │     │  ────────────    │     │
│  │  • AGENTS.md     │     │  • MEMORY.md     │     │  • JSONL logs    │     │
│  │  • SOUL.md       │     │  • memory/       │     │  • Per-session   │     │
│  │  • USER.md       │     │    └ YYYY-MM-DD  │     │    histories     │     │
│  │  • TOOLS.md      │     │                  │     │                  │     │
│  └────────┬─────────┘     └────────┬─────────┘     └────────┬─────────┘     │
│           │                        │                        │               │
│           │   ┌────────────────────┴────────────────────┐   │               │
│           │   │         File System Watcher           │   │               │
│           │   │         (Chokidar + Debounce)         │   │               │
│           │   └────────────────────┬─────────────────┘   │               │
│           │                        │                        │               │
│           ▼                        ▼                        ▼               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        Memory Manager                                │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │   │
│  │  │   Chunker    │  │  Embedder    │  │   Indexer    │              │   │
│  │  │  (400/80)   │  │  Multi-Prov  │  │   SQLite     │              │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘              │   │
│  └──────────────────────────────────────┬──────────────────────────────┘   │
│                                         │                                   │
│                                         ▼                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                       SQLite Database                                │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐│   │
│  │  │    files    │ │   chunks    │ │ chunks_vec  │ │ chunks_fts  ││   │
│  │  │ (metadata)  │ │  (content)  │ │ (vectors)   │ │  (BM25)     ││   │
│  │  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘│   │
│  │  ┌─────────────────────────────────────────────────────────────┐   │   │
│  │  │              embedding_cache (hash → vector)                 │   │   │
│  │  └─────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                         │                                   │
│                                         ▼                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      Hybrid Search Engine                             │   │
│  │  ┌─────────────────┐          ┌─────────────────┐                  │   │
│  │  │  Vector Search   │   0.7    │   BM25 Search   │                  │   │
│  │  │  (sqlite-vec)   │  ◄────►  │    (FTS5)       │                  │   │
│  │  └────────┬────────┘          └────────┬────────┘                  │   │
│  │           │                            │                            │   │
│  │           └──────────┬─────────────────┘                            │   │
│  │                      │ mergeHybridResults()                         │   │
│  │                      ▼                                             │   │
│  │              Ranked Results (score 0-1)                            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Key Design Principles:**

1. **Transparent Storage**: Everything is human-readable Markdown
2. **Incremental Indexing**: Only changed content is re-embedded
3. **Hybrid Retrieval**: Semantic + keyword search for robust recall
4. **Local-First**: No cloud dependency for core functionality

---

## Context vs. Memory

Understanding this distinction is critical to understanding Clawdbot's architecture:

### Context

```
Context = System Prompt + Bootstrap Files + Conversation History + Tool Results
```

**Properties:**
- **Ephemeral**: Exists only for the current request
- **Bounded**: Limited by model context window (200K-1M tokens)
- **Expensive**: Every token counts toward API costs and latency
- **Transient**: Lost after compaction or session reset

**Source:** `src/agents/pi-embedded-runner/run.ts`

### Memory

```
Memory = MEMORY.md + memory/*.md + Session Transcripts (indexed)
```

**Properties:**
- **Persistent**: Survives restarts, compaction, and session resets
- **Unbounded**: Can grow indefinitely (limited only by disk space)
- **Cheap**: No API cost for storage or retrieval
- **Searchable**: Indexed for semantic and keyword retrieval

**Source:** `src/memory/manager.ts`

### The Bridge: memory_search and memory_get

Clawdbot bridges context and memory through two specialized tools:

```typescript
// src/agents/tools/memory-tool.ts:42-44
{
  name: "memory_search",
  description: "Mandatory recall step: semantically search MEMORY.md + " +
               "memory/*.md before answering questions about prior work, " +
               "decisions, dates, people, preferences, or todos"
}
```

```typescript
// src/agents/tools/memory-tool.ts:107-109
{
  name: "memory_get",
  description: "Safe snippet read from MEMORY.md or memory/*.md with " +
               "optional from/lines; use after memory_search"
}
```

This two-step approach—**search then retrieve**—keeps context small while enabling access to vast amounts of stored information.

---

## Storage Layer

### File System Layout

```
~/.openclaw/workspace/                    # Agent workspace
├── AGENTS.md                             # Agent instructions
├── SOUL.md                               # Personality definition
├── USER.md                               # User information
├── TOOLS.md                              # Tool usage guidance
├── MEMORY.md                             # Tier 2: Long-term curated knowledge
└── memory/                               # Tier 1: Daily logs
    ├── 2026-01-26.md                     # Today's notes (append-only)
    ├── 2026-01-25.md                     # Yesterday's notes
    ├── 2026-01-24.md
    └── ...

~/.clawdbot/memory/                       # State directory (indexes)
├── main.sqlite                           # Vector index for "main" agent
└── work.sqlite                           # Vector index for "work" agent
```

**Source:** `src/agents/workspace.ts:21-29`

### Tier 1: Daily Logs (`memory/YYYY-MM-DD.md`)

These are **append-only** files for day-to-day notes:

```markdown
# 2026-01-26

## 10:30 AM - API Discussion
Discussed REST vs GraphQL with user. Decision: use REST for simplicity.
Key endpoints: /users, /auth, /projects.

## 2:15 PM - Deployment
Deployed v2.3.0 to production. No issues.

## 4:00 PM - User Preference
User mentioned they prefer TypeScript over JavaScript.
```

### Tier 2: Long-Term Memory (`MEMORY.md`)

This contains **curated, persistent knowledge**:

```markdown
# Long-term Memory

## User Preferences
- Prefers TypeScript over JavaScript
- Likes concise explanations
- Working on project "Acme Dashboard"

## Important Decisions
- 2026-01-15: Chose PostgreSQL for database
- 2026-01-20: Adopted REST over GraphQL
- 2026-01-26: Using Tailwind CSS for styling

## Key Contacts
- Alice (alice@acme.com) - Design lead
- Bob (bob@acme.com) - Backend engineer
```

**Source:** `docs/concepts/memory.md`

### Bootstrap Files: Identity and Personality

```typescript
// src/agents/workspace.ts:21-28
export const DEFAULT_AGENTS_FILENAME = "AGENTS.md";
export const DEFAULT_SOUL_FILENAME = "SOUL.md";
export const DEFAULT_TOOLS_FILENAME = "TOOLS.md";
export const DEFAULT_IDENTITY_FILENAME = "IDENTITY.md";
export const DEFAULT_USER_FILENAME = "USER.md";
export const DEFAULT_HEARTBEAT_FILENAME = "HEARTBEAT.md";
export const DEFAULT_MEMORY_FILENAME = "MEMORY.md";
```

Each file serves a specific purpose:

| File | Purpose | Injected Into |
|------|---------|---------------|
| `AGENTS.md` | Agent instructions, memory guidelines | Every request |
| `SOUL.md` | Personality and tone | System prompt |
| `USER.md` | Information about the user | Context |
| `TOOLS.md` | Usage guidance for external tools | Context |
| `HEARTBEAT.md` | Periodic check-in prompts | Scheduled events |

---

## Indexing Pipeline

### The Chunking Algorithm

Before embedding, documents are split into chunks with overlap:

```typescript
// src/agents/memory-search.ts:76-77
const DEFAULT_CHUNK_TOKENS = 400;
const DEFAULT_CHUNK_OVERLAP = 80;
```

**Why 400/80?**

- **400 tokens (~1600 chars)**: Balances semantic coherence with granularity
  - Small enough for focused semantic meaning
  - Large enough to capture complete thoughts
- **80 tokens (~320 chars) overlap**: Ensures facts spanning chunk boundaries are captured in both adjacent chunks

```typescript
// src/memory/internal.ts:166-222
export function chunkMarkdown(
  content: string,
  chunking: { tokens: number; overlap: number },
): MemoryChunk[] {
  const maxChars = Math.max(32, chunking.tokens * 4);  // 1 token ≈ 4 chars
  const overlapChars = Math.max(0, chunking.overlap * 4);

  // Split content into chunks with overlap
  // When chunk is full, flush it and carry over overlap lines
  // ...
}
```

### File Watching & Incremental Updates

```typescript
// src/memory/manager.ts:86-103
const SNIPPET_MAX_CHARS = 700;
const SESSION_DIRTY_DEBOUNCE_MS = 5000;
const EMBEDDING_BATCH_MAX_TOKENS = 8000;
const EMBEDDING_INDEX_CONCURRENCY = 4;
```

**The Indexing Flow:**

```
┌─────────────────────────────────────────────────────────────────────┐
│  1. File Changed                                                 │
│     ~/clawd/memory/2026-01-26.md                                 │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  2. Chokidar Detects Change                                       │
│     awaitWriteFinish.stabilityThreshold = 1500ms                   │
│     (Ensures file write is complete)                              │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  3. Debounce Window (1.5s)                                       │
│     Multiple rapid writes are batched                             │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  4. Compute File Hash                                             │
│     If unchanged from index, skip embedding                        │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼ (if changed)
┌─────────────────────────────────────────────────────────────────────┐
│  5. Chunk Document                                                │
│     Split into ~400 token chunks with 80 token overlap            │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  6. Check Embedding Cache                                         │
│     If chunk hash exists in cache, reuse vector                  │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼ (if not cached)
┌─────────────────────────────────────────────────────────────────────┐
│  7. Generate Embedding                                            │
│     Call embedding provider (OpenAI/Gemini/Local)                │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  8. Store in SQLite                                               │
│     - chunks table: text, metadata                              │
│     - chunks_vec: vector (sqlite-vec)                           │
│     - chunks_fts: full-text index (FTS5)                        │
│     - embedding_cache: hash → vector mapping                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Source:** `src/memory/manager.ts:370-500`

### Database Schema

```typescript
// src/memory/memory-schema.ts:9-49
CREATE TABLE IF NOT EXISTS meta (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS files (
  path TEXT PRIMARY KEY,
  source TEXT NOT NULL DEFAULT 'memory',
  hash TEXT NOT NULL,
  mtime INTEGER NOT NULL,
  size INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS chunks (
  id TEXT PRIMARY KEY,
  path TEXT NOT NULL,
  source TEXT NOT NULL DEFAULT 'memory',
  start_line INTEGER NOT NULL,
  end_line INTEGER NOT NULL,
  hash TEXT NOT NULL,
  model TEXT NOT NULL,
  text TEXT NOT NULL,
  embedding TEXT NOT NULL,
  updated_at INTEGER NOT NULL
);

CREATE VIRTUAL TABLE IF NOT EXISTS chunks_fts USING fts5(
  text,
  id UNINDEXED,
  path UNINDEXED,
  source UNINDEXED,
  model UNINDEXED,
  start_line UNINDEXED,
  end_line UNINDEXED
);

CREATE TABLE IF NOT EXISTS embedding_cache (
  provider TEXT NOT NULL,
  model TEXT NOT NULL,
  provider_key TEXT NOT NULL,
  hash TEXT NOT NULL,
  embedding TEXT NOT NULL,
  dims INTEGER,
  updated_at INTEGER NOT NULL,
  PRIMARY KEY (provider, model, provider_key, hash)
);
```

---

## Retrieval System

### Hybrid Search: The Best of Both Worlds

```typescript
// src/agents/memory-search.ts:83-86
const DEFAULT_HYBRID_ENABLED = true;
const DEFAULT_HYBRID_VECTOR_WEIGHT = 0.7;
const DEFAULT_HYBRID_TEXT_WEIGHT = 0.3;
const DEFAULT_HYBRID_CANDIDATE_MULTIPLIER = 4;
```

**The Formula:**

```typescript
// src/memory/hybrid.ts:103
finalScore = (0.7 × vectorScore) + (0.3 × textScore)
```

**Why 70/30?**

| Aspect | Vector Search | BM25 Keyword |
|--------|--------------|--------------|
| Strengths | Semantic understanding, synonyms | Exact matches (names, IDs, dates) |
| Weaknesses | Misses exact terms | Misses semantic similarity |
| Use Case | "that database thing" | "POSTGRES_URL" |

**Candidate Multiplier = 4:**

Retrieves 4× more candidates than needed, then reranks. This ensures vector and keyword results have enough overlap for meaningful merging.

```typescript
// src/memory/hybrid.ts:41-114
export function mergeHybridResults(params: {
  vector: HybridVectorResult[];
  keyword: HybridKeywordResult[];
  vectorWeight: number;
  textWeight: number;
}): Array<{...}> {
  // 1. Combine results by ID
  // 2. For overlapping IDs, keep both scores
  // 3. Calculate: score = 0.7 * vectorScore + 0.3 * textScore
  // 4. Sort by combined score
}
```

### Search Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│  User Query: "What did we decide about the API?"                  │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 1: Vector Search (sqlite-vec)                               │
│     1. Generate query embedding                                    │
│     2. Find top K = maxResults × 4 = 24 nearest neighbors        │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 2: BM25 Search (FTS5)                                       │
│     1. Build FTS query: "what" AND "decide" AND "api"           │
│     2. Find top K = maxResults × 4 = 24 keyword matches           │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Step 3: Merge and Rerank                                         │
│     1. Combine by chunk ID                                         │
│     2. Calculate: score = 0.7 × vectorScore + 0.3 × textScore    │
│     3. Filter: score < 0.35 (minScore threshold)                  │
│     4. Return top 6 results (maxResults)                          │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Embedding Providers

### Multi-Backend Strategy

```typescript
// src/memory/embeddings.ts:23-28
export type EmbeddingProvider = {
  id: string;
  model: string;
  embedQuery: (text: string) => Promise<number[]>;
  embedBatch: (texts: string[]) => Promise<number[][]>;
};
```

**Supported Providers:**

| Provider | Default Model | Use Case | Cost |
|----------|--------------|----------|------|
| **OpenAI** | `text-embedding-3-small` | General purpose | Paid |
| **Gemini** | `text-embedding-004` | Google ecosystem | Paid |
| **Voyage** | `voyage-4-large` | Document retrieval | Paid |
| **Local** | `embeddinggemma-300M-GGUF` | Privacy-first | Free (local) |

```typescript
// src/memory/embeddings.ts:57
const DEFAULT_LOCAL_MODEL =
  "hf:ggml-org/embeddinggemma-300M-GGUF/embeddinggemma-300M-Q8_0.gguf";
```

### Auto-Selection Logic

```typescript
// src/memory/embeddings.ts:59-73
function canAutoSelectLocal(options: EmbeddingProviderOptions): boolean {
  const modelPath = options.local?.modelPath?.trim();
  if (!modelPath) return false;
  if (/^(hf:\|https?:)/i.test(modelPath)) return false;  // Remote URL

  const resolved = resolveUserPath(modelPath);
  try {
    return fsSync.statSync(resolved).isFile();  // File exists locally
  } catch {
    return false;
  }
}
```

**Priority Order (auto mode):**

1. **Local**: If model file exists on disk
2. **OpenAI**: If API key configured
3. **Gemini**: If API key configured
4. **Voyage**: If API key configured

### Batch Processing

```typescript
// src/memory/manager.ts:91-92
const EMBEDDING_BATCH_MAX_TOKENS = 8000;
const EMBEDDING_INDEX_CONCURRENCY = 4;
```

**Optimizations:**

- **Token Batching**: Groups texts up to 8000 tokens per batch
- **Parallel Processing**: 4 concurrent batches
- **Async Queues**: Non-blocking batch API (poll-based)
- **Retry Logic**: Exponential backoff with jitter

```typescript
// src/memory/manager.ts:94-97
const EMBEDDING_RETRY_MAX_ATTEMPTS = 3;
const EMBEDDING_RETRY_BASE_DELAY_MS = 500;
const EMBEDDING_RETRY_MAX_DELAY_MS = 8000;
const BATCH_FAILURE_LIMIT = 2;
```

---

## Compaction & Memory Flush

### The Compaction Problem

Every LLM has a context window limit. Long conversations eventually hit this ceiling:

```
Before Compaction:
Context: 180,000 / 200,000 tokens

[Turn 1] User: "Let's build an API"
[Turn 2] Agent: "Sure! What endpoints do you need?"
...
[Turn 150] User: "What's the status?"

⚠️ APPROACHING LIMIT
```

### Memory Flush: Safety Net Before Compaction

```typescript
// src/auto-reply/reply/memory-flush.ts:8-19
export const DEFAULT_MEMORY_FLUSH_SOFT_TOKENS = 4000;

export const DEFAULT_MEMORY_FLUSH_PROMPT = [
  "Pre-compaction memory flush.",
  "Store durable memories now (use memory/YYYY-MM-DD.md; create memory/ if needed).",
  `If nothing to store, reply with NO_REPLY.`,
].join(" ");
```

**The Flush Flow:**

```
┌─────────────────────────────────────────────────────────────────────┐
│  Context Approaching Limit                                        │
│  ████████████████████████████░░░░░░░░  75% of context           │
│                    ↑                                            │
│         Soft threshold crossed                                    │
│  threshold = contextWindow - reserve - softThreshold             │
│  threshold = 200000 - 20000 - 4000 = 174000                    │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Silent Memory Flush Turn                                         │
│                                                                     │
│  System: "Pre-compaction memory flush. Store durable memories     │
│           now (use memory/YYYY-MM-DD.md).                         │
│           If nothing to store, reply with NO_REPLY."              │
│                                                                     │
│  Agent: Reviews conversation for important info                    │
│         Writes key decisions/facts to memory files                 │
│         -> NO_REPLY (user sees nothing)                           │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Compaction Proceeds Safely                                        │
│  Important information is now on disk                             │
│  Compaction can proceed without losing knowledge                   │
└─────────────────────────────────────────────────────────────────────┘
```

**Source:** `src/auto-reply/reply/memory-flush.ts:77-105`

### Compaction Algorithm

```typescript
// src/agents/pi-embedded-runner/compact.ts:439
const result = await session.compact(params.customInstructions);
```

**After Compaction:**

```
Context: 45,000 / 200,000 tokens

[SUMMARY] "Built REST API with /users, /auth endpoints.
 Implemented JWT auth, rate limiting (100 req/min),
 PostgreSQL database. Deployed to staging v2.4.0.
 Current focus: production deployment prep."

[Turn 141-150 preserved as-is]
```

The summary is persisted to the session's JSONL transcript, so future sessions start with the compacted history.

---

## Session Management

### Session Lifecycle

```
┌─────────────────────────────────────────────────────────────────────┐
│  Session Modes                                                    │
├─────────────────────────────────────────────────────────────────────┤
│  Mode    │ Behavior                                                │
│  ──────┼────────────────────────────────────────────────────────  │
│  daily   │ Reset at fixed hour (default: 4 AM local)             │
│  idle    │ Reset after N minutes of inactivity                    │
│  daily+idle │ Whichever expires first                              │
└─────────────────────────────────────────────────────────────────────┘
```

### Session Memory Hook

When `/new` is called to start a fresh session:

```
/new
      │
      ▼
┌─────────────────────────────────────────────────────────────────────┐
│  SESSION-MEMORY HOOK TRIGGERED                                    │
│                                                                     │
│  1. Extract last 15 messages from ending session                   │
│  2. Generate descriptive slug via LLM                              │
│  3. Save to ~/clawd/memory/2026-01-26-api-design.md              │
└─────────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────────┐
│  NEW SESSION STARTS                                              │
│  Previous context is now searchable via memory_search              │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Multi-Agent Isolation

### Complete Memory Isolation

```
~/.clawdbot/memory/                      # State directory (indexes)
├── main.sqlite                          # Vector index for "main" agent
└── work.sqlite                          # Vector index for "work" agent

~/.openclaw/workspace/                   # "main" agent workspace
├── MEMORY.md
└── memory/
    └── 2026-01-26.md

~/.openclaw/workspace-work/              # "work" agent workspace
├── MEMORY.md
└── memory/
    └── 2026-01-26.md
```

### Cache Key Construction

```typescript
// src/memory/manager.ts:180
const key = `${agentId}:${workspaceDir}:${JSON.stringify(settings)}`;
```

Each agent gets:
- **Separate workspace**: Different markdown files
- **Separate index**: Different SQLite database
- **No cross-search**: Memory is not shared by default

---

## Performance Optimizations

### Cache Strategies

```typescript
// src/memory/manager.ts:604-620
private pruneEmbeddingCacheIfNeeded(): void {
  const max = this.cache.maxEntries;
  if (!max || max <= 0) return;

  const count = this.db.prepare(
    `SELECT COUNT(*) as c FROM embedding_cache`
  ).get()?.c ?? 0;

  if (count <= max) return;

  const excess = count - max;
  this.db.prepare(
    `DELETE FROM embedding_cache WHERE rowid IN (
      SELECT rowid FROM embedding_cache
      ORDER BY updated_at ASC
      LIMIT ?
    )`
  ).run(excess);
}
```

**Three-Level Caching:**

1. **Embedding Cache**: Hash → vector mapping (avoids re-embedding)
2. **Manager Cache**: Reuse MemoryIndexManager instances
3. **Result Snippets**: Trim to 700 chars max

### Pruning: Context Window Management

```
┌─────────────────────────────────────────────────────────────────────┐
│  BEFORE PRUNING (in-memory)                                      │
│                                                                     │
│  Tool Result (exec): [50,000 chars of npm install output]        │
│  Tool Result (read): [Large config file, 10,000 chars]            │
│  Tool Result (exec): [Build logs, 30,000 chars]                  │
│  User: "Did the build succeed?"                                   │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼ (Soft trim + hard clear)
┌─────────────────────────────────────────────────────────────────────┐
│  AFTER PRUNING (sent to model)                                    │
│                                                                     │
│  Tool Result (exec): "npm WARN deprecated...[truncated]            │
│                       ...Successfully installed."                   │
│  Tool Result (read): "[Old tool result content cleared]"           │
│  Tool Result (exec): [Kept - too recent to prune]                  │
│  User: "Did the build succeed?"                                   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Design Philosophy

### 1. Transparency Over Black Boxes

Memory is plain Markdown. You can:
- **Read it**: Human-readable format
- **Edit it**: Use any text editor
- **Version control**: Git-friendly
- **Debug it**: No opaque binary formats

### 2. Search Over Injection

Rather than stuffing context with everything:
- **Search first**: Find only relevant chunks
- **Inject second**: Add only what's needed
- **Result**: Focused context, lower costs

### 3. Persistence Over Session

Important information survives in files:
- **Compaction-safe**: Can't be lost during summarization
- **Session-independent**: Available across resets
- **User-controlled**: Edit anytime, re-indexed automatically

### 4. Hybrid Over Pure

Neither pure vector nor pure keyword search is sufficient:
- **Vector**: Excellent for semantic similarity
- **BM25**: Excellent for exact matches
- **Hybrid**: Best of both, weighted appropriately

---

## Configuration

### Key Configuration Parameters

```yaml
# clawdbot.yaml
agents:
  defaults:
    memory:
      enabled: true
      sources: ["memory", "sessions"]  # What to index
      provider: "auto"                 # auto, openai, gemini, local, voyage
      model: "text-embedding-3-small"
      fallback: "none"                 # Fallback provider
      chunking:
        tokens: 400
        overlap: 80
      query:
        maxResults: 6
        minScore: 0.35
        hybrid:
          enabled: true
          vectorWeight: 0.7
          textWeight: 0.3
          candidateMultiplier: 4
      cache:
        enabled: true
        maxEntries: 10000
    compaction:
      reserveTokensFloor: 20000
      memoryFlush:
        enabled: true
        softThresholdTokens: 4000
```

---

## Conclusion

Clawdbot's memory system demonstrates how thoughtful architecture can enable:

- **Infinite Memory**: Unbounded, persistent storage
- **Fast Retrieval**: Sub-second semantic search
- **Privacy-First**: Local-only operation
- **Transparent Debugging**: Human-readable everything
- **Graceful Scaling**: Incremental indexing, intelligent caching

The system excels because it embraces simplicity—Markdown files, SQLite, standard search algorithms—while composing them into a coherent whole that's greater than the sum of its parts.

For developers building AI agents, Clawdbot offers a compelling reference architecture: one that prioritizes user ownership, transparency, and long-term memory over short-term convenience.

---

## References

- **Source Code**: https://github.com/OpenClaw/clawdbot
- **Documentation**: https://clawdbot.com/docs
- **Related Article**: "How Clawdbot Remembers Everything" by Manthan Gupta

---

*Article Version: 1.0*
*Last Updated: 2025-01-26*
*Based on Clawdbot commit: 8fae55e*
