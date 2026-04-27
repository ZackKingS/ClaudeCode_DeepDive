# 第X课：Reactive Compact 响应式压缩

**课时长度**：约50分钟

---

## 一、Reactive Compact 概述（10分钟）

### 1.1 什么是 Reactive Compact？

**Reactive Compact 是一种响应式的上下文压缩机制，替代主动式 Autocompact。**

```
┌─────────────────────────────────────────────────────┐
│  主动压缩 vs 响应式压缩                                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  主动压缩（Autocompact）：                            │
│  • 达到阈值后自动触发                                │
│  • 提前执行                                        │
│  • 可能与 Context Collapse 冲突                       │
│                                                     │
│  响应式压缩（Reactive Compact）：                     │
│  • 等待 API 返回 prompt_too_long 错误               │
│  • 收到错误后执行压缩                               │
│  • 与 Context Collapse 协同                         │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 核心概念

```typescript
// Reactive Compact 核心概念

const REACTIVE_COMPACT_CONCEPTS = {
  // 1. 错误等待
  errorWaiting: '等待 prompt_too_long 错误',

  // 2. 抑制机制
  withholding: '抑制错误直到压缩完成',

  // 3. 失败保护
  circuitBreaker: '连续失败时停止重试',
}
```

---

## 二、错误抑制机制（15分钟）

### 2.1 Withholding 设计

```typescript
// 错误抑制实现

class ErrorWithholding {
  // 抑制 prompt_too_long 错误
  isWithheldPromptTooLong(msg: Message): boolean {
    // 只有当 Reactive Compact 启用时才抑制
    if (!this.isReactiveCompactEnabled()) {
      return false
    }

    // 检查是否是 prompt_too_long 错误
    return (
      msg.type === 'assistant' &&
      msg.apiError === 'invalid_request' &&
      this.isPromptTooLongError(msg)
    )
  }

  // 抑制 max_output_tokens 错误
  isWithheldMaxOutputTokens(msg: Message): boolean {
    return (
      msg.type === 'assistant' &&
      msg.apiError === 'max_output_tokens'
    )
  }

  // 抑制媒体大小错误
  isWithheldMediaSizeError(msg: Message): boolean {
    if (!this.isMediaRecoveryEnabled()) {
      return false
    }

    return this.isMediaSizeError(msg)
  }
}
```

### 2.2 抑制与恢复流程

```typescript
// 抑制与恢复流程

async function* queryLoop(...) {
  // ...

  try {
    for await (const message of deps.callModel({...})) {
      // 检查是否需要抑制
      let withheld = false

      // Context Collapse 检查
      if (feature('CONTEXT_COLLAPSE')) {
        if (contextCollapse?.isWithheldPromptTooLong(...)) {
          withheld = true
        }
      }

      // Reactive Compact 检查
      if (reactiveCompact?.isWithheldPromptTooLong(message)) {
        withheld = true
      }

      // 媒体恢复检查
      if (mediaRecoveryEnabled && reactiveCompact?.isWithheldMediaSizeError(message)) {
        withheld = true
      }

      // Max Output Tokens 检查
      if (isWithheldMaxOutputTokens(message)) {
        withheld = true
      }

      // 抑制时不 yield
      if (!withheld) {
        yield message
      }

      // 处理消息...
    }
  } catch (error) {
    // 处理错误...
  }

  // 检查是否需要 Reactive Compact
  if (!needsFollowUp) {
    const lastMessage = assistantMessages.at(-1)

    // 尝试 Reactive Compact
    if (isWithheld413) {
      const compacted = await reactiveCompact.tryReactiveCompact({
        hasAttempted: hasAttemptedReactiveCompact,
        querySource,
        aborted,
        messages: messagesForQuery,
        cacheSafeParams,
      })

      if (compacted) {
        // 压缩成功，继续
        return { state: {...}, continue: true }
      }

      // 压缩失败，输出错误
      yield lastMessage
      return { reason: 'prompt_too_long' }
    }
  }
}
```

---

## 三、压缩执行（15分钟）

### 3.1 尝试压缩

```typescript
// 尝试 Reactive Compact

async function tryReactiveCompact(params: {
  hasAttempted: boolean
  querySource: string
  aborted: boolean
  messages: Message[]
  cacheSafeParams: CacheSafeParams
}): Promise<CompactionResult | null> {
  // 1. 检查是否已经尝试过
  if (params.hasAttempted) {
    // Circuit breaker: 不再重试
    return null
  }

  // 2. 检查是否被中断
  if (params.aborted) {
    return null
  }

  // 3. 执行压缩
  const result = await compactConversation(
    params.messages,
    toolUseContext,
    params.cacheSafeParams,
    false, // 不压制用户问题（因为已经出错）
    undefined, // 无自定义指令
    false, // 非自动压缩
    undefined, // 无 recompactionInfo
  )

  return result
}
```

### 3.2 媒体恢复

```typescript
// 媒体恢复

async function tryMediaRecovery(
  messages: Message[],
): Promise<{ stripped: boolean; mediaRemoved: string[] }> {
  // 1. 识别媒体类型错误
  const mediaErrors = identifyMediaErrors(messages)

  if (mediaErrors.length === 0) {
    return { stripped: false, mediaRemoved: [] }
  }

  // 2. 移除媒体内容
  const strippedMessages = stripMediaFromMessages(
    messages,
    mediaErrors.map(e => e.contentId)
  )

  // 3. 更新消息
  messages = strippedMessages

  return {
    stripped: true,
    mediaRemoved: mediaErrors.map(e => e.contentId),
  }
}

// 在 Reactive Compact 中使用
async function tryReactiveCompact(params) {
  // 尝试压缩
  const compactResult = await compactConversation(...)

  if (compactResult) {
    return compactResult
  }

  // 尝试媒体恢复
  const mediaResult = await tryMediaRecovery(params.messages)

  if (mediaResult.stripped) {
    // 返回处理后的消息
    return {
      summaryMessages: [],
      messages: mediaResult.messages,
    }
  }

  return null
}
```

---

## 四、Circuit Breaker（5分钟）

### 4.1 失败保护

```typescript
// Circuit Breaker 实现

class ReactiveCompactBreaker {
  // 最大尝试次数
  static readonly MAX_ATTEMPTS = 1

  // 检查是否应该继续尝试
  shouldAttempt(hasAttempted: boolean): boolean {
    return !hasAttempted
  }

  // 记录尝试
  recordAttempt(hasAttempted: boolean): boolean {
    return true // 标记为已尝试
  }
}

// 在查询循环中使用
const compacted = await reactiveCompact.tryReactiveCompact({
  hasAttempted: hasAttemptedReactiveCompact,
  // ...
})

if (compacted) {
  // 继续执行
  state = {
    ...state,
    hasAttemptedReactiveCompact: true,
    transition: { reason: 'reactive_compact_retry' },
  }
  continue
}

// 没有压缩结果，输出错误
yield lastMessage
return { reason: 'prompt_too_long' }
```

---

## 五、与 Autocompact 的对比（5分钟）

```
┌─────────────────────────────────────────────────────┐
│  Autocompact vs Reactive Compact                           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Autocompact：                                      │
│  • 主动触发                                        │
│  • 占用 API 调用                                   │
│  • 可能与 Collapse 冲突                             │
│  • 适合稳定场景                                    │
│                                                     │
│  Reactive Compact：                                   │
│  • 被动响应                                        │
│  • 不浪费 API 调用                                  │
│  • 与 Collapse 协同                                 │
│  • 适合变化场景                                    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Reactive Compact 原理         │
│ ✅ 错误抑制机制               │
│ ✅ 压缩执行流程             │
│ ✅ 媒体恢复               │
│ ✅ Circuit Breaker           │
└─────────────────────────────────────┘

Reactive Compact 优势：
┌─────────────────────────────────────┐
│  1. 不浪费 API 调用           │
│  2. 与 Collapse 协同          │
│  3. 按需压缩                 │
│  4. 失败保护                 │
└─────────────────────────────────────┘
```

---

*第X课完成*
