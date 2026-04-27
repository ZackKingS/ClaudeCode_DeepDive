# 第X课：Snip 与 Microcompact 深度解析

**课时长度**：约55分钟

---

## 一、Snip 机制详解（15分钟）

### 1.1 什么是 Snip？

**Snip 是按 Token 数量裁剪历史消息的机制。**

```
┌─────────────────────────────────────────────────────┐
│  Snip 工作原理                                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  触发条件：                                         │
│  • HISTORY_SNIP feature flag 启用                   │
│  • 消息数量超过保护尾部的消息                        │
│                                                     │
│  裁剪策略：                                         │
│  • 保护最近的消息（preserved_tail）                 │
│  • 裁剪中间的历史消息                                │
│  • 生成边界标记                                      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Snip 实现

```typescript
// Snip 实现

interface SnipResult {
  messages: Message[]
  tokensFreed: number
  boundaryMessage?: SystemCompactBoundaryMessage
}

// 关键代码逻辑
function snipCompactIfNeeded(
  messages: Message[],
  options?: { force?: boolean }
): SnipResult {
  // 1. 检查是否需要 Snip
  if (!shouldSnip(messages) && !options?.force) {
    return { messages, tokensFreed: 0 }
  }

  // 2. 计算要保留的消息（保护尾部）
  const preservedTail = getPreservedTail(messages)

  // 3. 计算 Token 数量
  const preservedTokens = countTokens(preservedTail)
  const targetTokens = getSnipThreshold()

  // 4. 从头部开始裁剪
  let currentTokens = preservedTokens
  let tokensFreed = 0
  const newMessages: Message[] = [...preservedTail]

  // 从后向前遍历，找到需要裁剪的点
  const messagesToCheck = messages.slice(0, -preservedTail.length)

  for (let i = messagesToCheck.length - 1; i >= 0; i--) {
    const msg = messagesToCheck[i]
    const msgTokens = countTokens(msg)

    if (currentTokens + msgTokens > targetTokens) {
      break
    }

    currentTokens += msgTokens
    tokensFreed += msgTokens
    newMessages.unshift(msg)
  }

  // 5. 生成边界消息
  const boundaryMessage = createSnipBoundaryMessage({
    removedCount: messages.length - newMessages.length,
    tokensFreed,
    preservedTail,
  })

  return {
    messages: newMessages,
    tokensFreed,
    boundaryMessage,
  }
}
```

### 1.3 保护尾部机制

```typescript
// 保护尾部机制

function getPreservedTail(messages: Message[]): Message[] {
  // 1. 保留最后一条用户消息
  const lastUserMessage = findLastUserMessage(messages)

  // 2. 保留最后一条助手消息
  const lastAssistantMessage = findLastAssistantMessage(messages)

  // 3. 保留最近的工具调用和结果
  const recentTools = getRecentTools(messages, 5)

  // 4. 组装保护尾部
  const preservedTail = []

  if (lastUserMessage) {
    preservedTail.push(lastUserMessage)
  }

  for (const tool of recentTools) {
    preservedTail.push(tool.toolCall, tool.toolResult)
  }

  if (lastAssistantMessage) {
    preservedTail.push(lastAssistantMessage)
  }

  return preservedTail
}
```

### 1.4 Snip Replay 机制

```typescript
// Snip Replay 实现

function snipReplay(
  yieldedSystemMsg: Message,
  store: Message[],
): { messages: Message[]; executed: boolean } | undefined {
  // 1. 检查是否是 Snip 边界消息
  if (!isSnipBoundaryMessage(yieldedSystemMsg)) {
    return undefined
  }

  // 2. 执行 Snip
  const result = snipCompactIfNeeded(store, { force: true })

  // 3. 清空并重建消息
  store.length = 0
  store.push(...result.messages)

  return {
    messages: result.messages,
    executed: true,
  }
}
```

---

## 二、Microcompact 详解（20分钟）

### 2.1 什么是 Microcompact？

**Microcompact 压缩重复的工具调用结果，节省 Token。**

```
┌─────────────────────────────────────────────────────┐
│  Microcompact 工作原理                                    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  问题：                                             │
│  • 相同文件的多次编辑产生大量重复内容                │
│  • 每次 Read 都返回完整内容                         │
│                                                     │
│  解决：                                             │
│  • 识别相同的工具调用                                │
│  • 用缓存结果替换重复内容                            │
│  • 记录 cache_deleted_input_tokens                  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 2.2 Microcompact 实现

```typescript
// Microcompact 实现

interface MicrocompactResult {
  messages: Message[]
  compactionInfo?: {
    pendingCacheEdits?: PendingCacheEdits
    removedCount: number
    tokensSaved: number
  }
}

interface PendingCacheEdits {
  baselineCacheDeletedTokens: number
  trigger: string
  deletedToolIds: Set<string>
}

// 核心逻辑
async function microcompact(
  messages: Message[],
  toolUseContext: ToolUseContext,
  querySource: string,
): Promise<MicrocompactResult> {
  // 1. 收集所有工具调用
  const toolCalls = extractToolCalls(messages)

  // 2. 按输入哈希分组
  const grouped = groupByInputHash(toolCalls)

  // 3. 查找重复调用
  const duplicates: DuplicateGroup[] = []

  for (const [hash, calls] of grouped) {
    if (calls.length > 1) {
      duplicates.push({ hash, calls })
    }
  }

  if (duplicates.length === 0) {
    return { messages, compactionInfo: undefined }
  }

  // 4. 替换重复内容
  const newMessages = [...messages]
  const deletedToolIds = new Set<string>()
  let totalTokensSaved = 0

  for (const group of duplicates) {
    // 保留第一个，其余替换为缓存引用
    const [first, ...rest] = group.calls

    for (const dup of rest) {
      // 找到对应的工具结果
      const result = findToolResult(messages, dup.id)
      if (result) {
        // 用缓存引用替换
        replaceWithCacheReference(newMessages, dup.id, first.id)
        deletedToolIds.add(dup.id)
        totalTokensSaved += countTokens(result)
      }
    }
  }

  // 5. 生成边界消息
  const pendingCacheEdits = feature('CACHED_MICROCOMPACT')
    ? {
        baselineCacheDeletedTokens: getBaseline(),
        trigger: 'microcompact',
        deletedToolIds,
      }
    : undefined

  return {
    messages: newMessages,
    compactionInfo: {
      pendingCacheEdits,
      removedCount: deletedToolIds.size,
      tokensSaved: totalTokensSaved,
    },
  }
}
```

### 2.3 缓存引用替换

```typescript
// 缓存引用替换

function replaceWithCacheReference(
  messages: Message[],
  duplicateId: string,
  originalId: string,
): void {
  // 找到重复的工具调用
  const dupIndex = messages.findIndex(m => m.uuid === duplicateId)
  if (dupIndex === -1) return

  // 替换为缓存引用消息
  const cacheReference = {
    type: 'system',
    subtype: 'cache_reference',
    originalId,
    removedAt: Date.now(),
  }

  messages[dupIndex] = cacheReference as Message
}
```

### 2.4 cache_deleted_input_tokens 追踪

```typescript
// cache_deleted_input_tokens 追踪

function getBaselineCacheDeletedTokens(): number {
  // 获取 API 返回的上一次 cache_deleted_input_tokens
  const lastUsage = getLastAPIUsage()
  return lastUsage?.cache_deleted_input_tokens ?? 0
}

function calculateDeletedTokens(
  cumulative: number,
  baseline: number,
): number {
  // 计算本次删除的 Token 数量
  return Math.max(0, cumulative - baseline)
}

// 在流处理中使用
function handleMessageDelta(event: StreamEvent): void {
  if (event.type === 'message_delta') {
    const usage = event.usage as { cache_deleted_input_tokens?: number }
    if (usage.cache_deleted_input_tokens) {
      // 计算本次实际删除的 Token
      const deleted = calculateDeletedTokens(
        usage.cache_deleted_input_tokens,
        pendingCacheEdits.baselineCacheDeletedTokens,
      )

      if (deleted > 0) {
        // 发送边界消息
        yield createMicrocompactBoundaryMessage(
          pendingCacheEdits.trigger,
          0,
          deleted,
          pendingCacheEdits.deletedToolIds,
          [],
        )
      }
    }
  }
}
```

---

## 三、Tool Result Budget（10分钟）

### 3.1 工具结果预算

```typescript
// Tool Result Budget 实现

interface ToolResultBudget {
  maxChars: number  // 最大字符数
  maxResultSizeChars: number  // 单个结果最大
}

// 应用工具结果预算
function applyToolResultBudget(
  messages: Message[],
  contentReplacementState?: ContentReplacementState,
  persistReplacements?: (records: ContentReplacementRecord[]) => void,
  unlimitedTools?: Set<string>,
): Message[] {
  const result = [...messages]

  for (let i = 0; i < result.length; i++) {
    const msg = result[i]

    if (msg.type === 'user') {
      const content = msg.message?.content

      if (Array.isArray(content)) {
        for (let j = 0; j < content.length; j++) {
          const block = content[j]

          if (block.type === 'tool_result') {
            // 检查是否无限工具
            const toolName = getToolNameFromId(block.tool_use_id)
            if (unlimitedTools?.has(toolName)) {
              continue
            }

            // 应用大小限制
            const originalSize = block.content.length
            if (originalSize > MAX_RESULT_SIZE_CHARS) {
              block.content = truncateContent(
                block.content,
                MAX_RESULT_SIZE_CHARS,
              )
              block.is_artifact = true

              // 记录替换
              if (contentReplacementState) {
                contentReplacementState.records.push({
                  id: block.tool_use_id,
                  originalSize,
                  truncatedSize: MAX_RESULT_SIZE_CHARS,
                  truncatedAt: Date.now(),
                })
              }
            }
          }
        }
      }
    }
  }

  // 持久化记录
  if (persistReplacements && contentReplacementState) {
    persistReplacements(contentReplacementState.records)
  }

  return result
}
```

---

## 四、与 Autocompact 的协作（10分钟）

### 4.1 执行顺序

```
┌─────────────────────────────────────────────────────┐
│  压缩层执行顺序                                          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. Snip           ← Token 数量裁剪                 │
│  2. Microcompact   ← 工具结果缓存                   │
│  3. Context Collapse ← 上下文折叠                   │
│  4. Autocompact    ← 自动摘要压缩                   │
│                                                     │
│  关键：按顺序执行，每层影响 Token 计数                │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 4.2 Token 释放计算

```typescript
// Token 释放计算

function calculateTotalTokensFreed(
  snipTokensFreed: number,
  microcompactTokensSaved: number,
  contextCollapseTokensSaved: number,
): number {
  // 总释放 = 各层释放之和
  // 但需要注意：后面的层可能看不到前面的释放
  return (
    snipTokensFreed +
    microcompactTokensSaved +
    contextCollapseTokensSaved
  )
}

// 在 shouldAutoCompact 中使用
function shouldAutoCompact(
  messages: Message[],
  model: string,
  snipTokensFreed: number,
): boolean {
  // Token 计数需要减去 Snip 释放的
  const adjustedTokenCount =
    tokenCountWithEstimation(messages) - snipTokensFreed

  const threshold = getAutoCompactThreshold(model)

  return adjustedTokenCount >= threshold
}
```

---

## 五、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Snip 机制原理                │
│ ✅ 保护尾部策略               │
│ ✅ Snip Replay 机制           │
│ ✅ Microcompact 实现          │
│ ✅ cache_deleted_input_tokens │
│ ✅ 与 Autocompact 协作       │
└─────────────────────────────────────┘

压缩层优先级：
┌─────────────────────────────────────┐
│  Snip → Microcompact → Collapse   │
│       → Autocompact              │
│                                     │
│  越靠前越轻量，越靠后越彻底       │
└─────────────────────────────────────┘
```

---

*第X课完成*
