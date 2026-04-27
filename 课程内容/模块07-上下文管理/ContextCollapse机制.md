# 第X课：Context Collapse 机制

**课时长度**：约50分钟

---

## 一、Context Collapse 概述（10分钟）

### 1.1 什么是 Context Collapse？

**Context Collapse 是一种渐进式上下文折叠机制。**

```
┌─────────────────────────────────────────────────────┐
│  Context Collapse vs 传统压缩                              │
├─────────────────────────────────────────────────────┤
│                                                     │
│  传统压缩（Autocompact）：                           │
│  • 一次性压缩整个历史                               │
│  • 生成单一摘要                                     │
│  • 丢失细粒度信息                                  │
│                                                     │
│  Context Collapse：                                   │
│  • 分阶段折叠                                      │
│  • 保留细粒度细节到后期                            │
│  • 渐进式摘要                                      │
│  • commit log 持久化                               │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 核心概念

```typescript
// Context Collapse 核心概念

const CONTEXT_COLLAPSE_CONCEPTS = {
  // 1. Commit Log
  commitLog: '记录所有折叠操作的日志',

  // 2. 渐进式阈值
  thresholds: {
    commit: 0.9,    // 90% 触发提交
    block: 0.95,    // 95% 触发阻塞
    spawn: 0.95,    // 95% 触发后台任务
  },

  // 3. Preserved Tail
  preservedTail: '保留最近的细粒度消息',

  // 4. Folded Segment
  foldedSegment: '已折叠的段落',
}
```

---

## 二、折叠流程详解（20分钟）

### 2.1 分阶段折叠

```typescript
// 分阶段折叠实现

interface CollapseStage {
  level: number
  threshold: number  // 0.0 - 1.0
  description: string
}

const COLLAPSE_STAGES: CollapseStage[] = [
  { level: 1, threshold: 0.90, description: 'Level 1: 轻微折叠' },
  { level: 2, threshold: 0.92, description: 'Level 2: 中度折叠' },
  { level: 3, threshold: 0.94, description: 'Level 3: 深度折叠' },
  { level: 4, threshold: 0.96, description: 'Level 4: 极度压缩' },
]

// 获取当前阶段
function getCurrentStage(tokenPercent: number): CollapseStage {
  for (let i = COLLAPSE_STAGES.length - 1; i >= 0; i--) {
    if (tokenPercent >= COLLAPSE_STAGES[i].threshold) {
      return COLLAPSE_STAGES[i]
    }
  }
  return COLLAPSE_STAGES[0]
}
```

### 2.2 Commit Log 机制

```typescript
// Commit Log 实现

interface CollapseCommit {
  id: string
  timestamp: number
  type: 'commit' | 'drain'
  segment: FoldedSegment
  tokenCount: number
}

class CollapseStore {
  private commits: CollapseCommit[] = []

  // 添加提交
  addCommit(segment: FoldedSegment): void {
    this.commits.push({
      id: crypto.randomUUID(),
      timestamp: Date.now(),
      type: 'commit',
      segment,
      tokenCount: countTokens(segment.messages),
    })
  }

  // 获取提交历史
  getCommits(): CollapseCommit[] {
    return [...this.commits]
  }

  // 投影视图
  projectView(currentMessages: Message[]): Message[] {
    // 从 commit log 重放所有折叠操作
    let messages = [...currentMessages]

    for (const commit of this.commits) {
      if (commit.type === 'commit') {
        // 将折叠段注入到消息中
        messages = injectSegment(messages, commit.segment)
      } else if (commit.type === 'drain') {
        // 移除折叠段
        messages = drainSegment(messages, commit.segment.id)
      }
    }

    return messages
  }
}
```

### 2.3 阈值与触发

```typescript
// 阈值检查

interface ThresholdCheck {
  shouldCommit: boolean   // 90% - 提交折叠
  shouldBlock: boolean    // 95% - 阻塞请求
  shouldSpawn: boolean    // 95% - 启动后台任务
}

function checkThresholds(tokenPercent: number): ThresholdCheck {
  return {
    shouldCommit: tokenPercent >= 0.90,
    shouldBlock: tokenPercent >= 0.95,
    shouldSpawn: tokenPercent >= 0.95,
  }
}

// 提交决策
function shouldCommit(
  tokenPercent: number,
  lastCommitPercent: number,
): boolean {
  // 只有当达到新阈值时才提交
  return (
    tokenPercent >= 0.90 &&
    lastCommitPercent < 0.90
  )
}
```

### 2.4 折叠执行

```typescript
// 折叠执行

async function applyCollapsesIfNeeded(
  messages: Message[],
  toolUseContext: ToolUseContext,
  querySource: string,
): Promise<{ messages: Message[]; collapseResult?: CollapseResult }> {
  // 1. 检查是否启用
  if (!isContextCollapseEnabled()) {
    return { messages }
  }

  // 2. 计算当前 Token 百分比
  const tokenPercent = calculateTokenPercent(messages)
  const thresholds = checkThresholds(tokenPercent)

  // 3. 检查是否需要阻塞
  if (thresholds.shouldBlock && isAutoCompactEnabled()) {
    // 阻止请求，让 Context Collapse 处理
    return {
      messages,
      collapseResult: { type: 'block', tokenPercent },
    }
  }

  // 4. 检查是否需要提交
  if (thresholds.shouldCommit) {
    // 执行折叠
    const foldResult = await executeCollapse(messages)

    // 添加到 commit log
    collapseStore.addCommit(foldResult.segment)

    // 更新消息
    messages = foldResult.messages
  }

  return { messages }
}
```

---

## 三、恢复机制（10分钟）

### 3.1 Prompt Too Long 恢复

```typescript
// Prompt Too Long 恢复

function recoverFromOverflow(
  messages: Message[],
  querySource: string,
): { messages: Message[]; committed: number } {
  // 1. 获取所有待处理的折叠
  const pendingCollapses = collapseStore.getPending()

  // 2. 按时间顺序处理
  let committed = 0
  let currentTokens = countTokens(messages)

  for (const collapse of pendingCollapses) {
    if (currentTokens < BLOCKING_LIMIT) {
      break
    }

    // 提交折叠
    collapseStore.commit(collapse)
    committed++

    // 更新 Token 计数
    currentTokens -= collapse.tokenCount
  }

  // 3. 重新投影消息
  const messages = collapseStore.projectView(messages)

  return { messages, committed }
}

// 在查询循环中使用
if (isWithheld413) {
  // 首先尝试 drain
  if (state.transition?.reason !== 'collapse_drain_retry') {
    const drained = recoverFromOverflow(messages, querySource)

    if (drained.committed > 0) {
      return {
        state: {
          ...state,
          messages: drained.messages,
          transition: {
            reason: 'collapse_drain_retry',
            committed: drained.committed,
          },
        },
        continue: true,
      }
    }
  }
}
```

### 3.2 与 Reactive Compact 协作

```typescript
// 与 Reactive Compact 协作

function checkCollapseWithholding(
  message: Message,
  isPromptTooLong: (msg: Message) => boolean,
  querySource: string,
): boolean {
  // 1. Context Collapse 拥有处理权
  if (collapseOwnsIt) {
    if (isWithheldPromptTooLong(message, isPromptTooLong)) {
      return true
    }
  }

  return false
}
```

---

## 四、持久化与跨 Turn 状态（10分钟）

### 4.1 状态持久化

```typescript
// 状态持久化

interface CollapsedSession {
  sessionId: string
  commits: CollapseCommit[]
  preservedTail: Message[]
  lastTokenPercent: number
}

// 保存到会话
function saveCollapseState(session: CollapsedSession): void {
  const path = `.claude/sessions/${session.sessionId}/collapse.json`

  fs.writeFileSync(path, JSON.stringify({
    commits: session.commits,
    preservedTailUuids: session.preservedTail.map(m => m.uuid),
  }))
}

// 恢复会话
function restoreCollapseState(sessionId: string): CollapsedSession | null {
  const path = `.claude/sessions/${sessionId}/collapse.json`

  if (!fs.existsSync(path)) {
    return null
  }

  const data = JSON.parse(fs.readFileSync(path, 'utf-8'))

  return {
    sessionId,
    commits: data.commits,
    preservedTail: loadMessagesByUuids(data.preservedTailUuids),
    lastTokenPercent: data.lastTokenPercent,
  }
}
```

### 4.2 跨 Turn 状态管理

```typescript
// 跨 Turn 状态

class CollapseStateManager {
  private currentCommitLevel = 0

  // 在每个 turn 开始时初始化
  initTurn(messages: Message[]): void {
    // 从持久化恢复状态
    const saved = loadCollapseState()

    if (saved) {
      collapseStore.commits = saved.commits
    }

    // 投影当前视图
    this.projectMessages(messages)
  }

  // 在 turn 结束时保存
  endTurn(messages: Message[]): void {
    // 保存新的折叠
    saveCollapseState({
      sessionId: getSessionId(),
      commits: collapseStore.getCommits(),
      preservedTail: getPreservedTail(messages),
      lastTokenPercent: calculateTokenPercent(messages),
    })
  }
}
```

---

## 五、与 Autocompact 的对比（5分钟）

```
┌─────────────────────────────────────────────────────┐
│  Context Collapse vs Autocompact                           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Autocompact：                                      │
│  • 单一阈值触发                                    │
│  • 整体摘要                                        │
│  • 丢失细粒度信息                                  │
│  • 每次都重新压缩                                  │
│                                                     │
│  Context Collapse：                                   │
│  • 多级阈值渐进折叠                                │
│  • 保留细粒度到后期                                │
│  • commit log 持久化                               │
│  • 增量更新                                        │
│                                                     │
│  场景选择：                                        │
│  • 简单场景 → Autocompact                         │
│  • 复杂长对话 → Context Collapse                  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Context Collapse 原理         │
│ ✅ 分阶段折叠机制             │
│ ✅ Commit Log 持久化           │
│ ✅ 阈值与触发策略             │
│ ✅ Prompt Too Long 恢复       │
│ ✅ 跨 Turn 状态管理           │
└─────────────────────────────────────┘

Context Collapse 优势：
┌─────────────────────────────────────┐
│  1. 渐进式保留细粒度            │
│  2. 增量更新更高效              │
│  3. 持久化支持跨 Turn          │
│  4. 可恢复性强                 │
└─────────────────────────────────────┘
```

---

*第X课完成*
