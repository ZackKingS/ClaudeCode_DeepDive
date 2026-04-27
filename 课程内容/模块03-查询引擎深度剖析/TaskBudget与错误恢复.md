# 第X课：Task Budget 与错误恢复

**课时长度**：约50分钟

---

## 一、Task Budget 机制（15分钟）

### 1.1 什么是 Task Budget？

**Task Budget 控制整个 Agent 回合的 Token 消耗。**

```
┌─────────────────────────────────────────────────────┐
│  Task Budget 工作机制                                   │
├─────────────────────────────────────────────────────┤
│                                                     │
│  API 参数：task_budget                               │
│  • total: 总预算                                    │
│  • remaining: 剩余 Token                            │
│                                                     │
│  工作流程：                                         │
│  1. 设置总预算                                     │
│  2. API 自动递减 remaining                          │
│  3. 预算耗尽时触发续接（continuation）           │
│  4. 收益递减检测                                    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Task Budget 实现

```typescript
// Task Budget 实现

interface TaskBudgetConfig {
  total: number  // 总 Token 预算
  remaining?: number  // 剩余（API 计算）
}

// 创建 Task Budget 参数
function configureTaskBudgetParams(
  taskBudget: { total: number },
  taskBudgetRemaining?: number
): { task_budget: { total: number; remaining?: number } } {
  return {
    task_budget: {
      total: taskBudget.total,
      ...(taskBudgetRemaining !== undefined && {
        remaining: taskBudgetRemaining,
      }),
    },
  }
}
```

### 1.3 续接（Continuation）机制

```typescript
// 续接机制

class BudgetContinuation {
  // 触发续接的条件
  static shouldContinue(
    decision: CheckTokenBudgetResult,
  ): boolean {
    return decision.action === 'continue'
  }

  // 续接消息
  static createContinuationMessage(
    decision: CheckTokenBudgetResult,
  ): UserMessage {
    return createUserMessage({
      content: decision.nudgeMessage,
      isMeta: true,  // 标记为元消息
    })
  }
}

// 收益递减检测
interface DiminishingReturnsCheck {
  pct: number  // 已消耗百分比
  threshold: number  // 阈值

  // 收益递减标志
  diminishingReturns: boolean
}
```

---

## 二、Max Output Tokens 恢复（15分钟）

### 2.1 问题背景

```
┌─────────────────────────────────────────────────────┐
│  Max Output Tokens 问题                                   │
├─────────────────────────────────────────────────────┤
│                                                     │
│  问题：输出被截断，模型无法完成响应                     │
│                                                     │
│  原因：默认 max_tokens (8k) 不足                      │
│                                                     │
│  影响：                                            │
│  • 响应不完整                                      │
│  • 用户需要手动续接                                  │
│  • 任务无法自动完成                                │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 2.2 恢复策略

```typescript
// Max Output Tokens 恢复策略

class MaxOutputTokensRecovery {
  // 最大恢复尝试次数
  static readonly MAX_RECOVERY_LIMIT = 3

  // 恢复消息模板
  static readonly RECOVERY_MESSAGE = `
    Output token limit hit. Resume directly — no apology, no recap of what you were doing.
    Pick up mid-thought if that is where the cut happened.
    Break remaining work into smaller pieces.
  `.trim()

  // 升级到 64k
  static readonly ESCALATED_MAX_TOKENS = 64_000
}
```

### 2.3 恢复流程

```typescript
// 恢复流程实现

async function handleMaxOutputTokens(
  state: State,
): Promise<{ state: State; continue: boolean }> {
  // 1. 检查是否启用了 8k → 64k 升级
  const capEnabled = getFeatureValue('tengu_otk_slot_v1', false)

  // 2. 如果还没升级，尝试升级
  if (
    capEnabled &&
    state.maxOutputTokensOverride === undefined &&
    !process.env.CLAUDE_CODE_MAX_OUTPUT_TOKENS
  ) {
    // 升级到 64k
    logEvent('tengu_max_tokens_escalate', {
      escalatedTo: ESCALATED_MAX_TOKENS,
    })

    return {
      state: {
        ...state,
        maxOutputTokensOverride: ESCALATED_MAX_TOKENS,
        transition: { reason: 'max_output_tokens_escalate' },
      },
      continue: true,
    }
  }

  // 3. 如果已经升级但还是超限，使用多轮恢复
  if (state.maxOutputTokensRecoveryCount < MAX_RECOVERY_LIMIT) {
    // 注入续接消息
    const recoveryMessage = createUserMessage({
      content: RECOVERY_MESSAGE,
      isMeta: true,
    })

    return {
      state: {
        ...state,
        maxOutputTokensRecoveryCount: state.maxOutputTokensRecoveryCount + 1,
        transition: {
          reason: 'max_output_tokens_recovery',
          attempt: state.maxOutputTokensRecoveryCount + 1,
        },
      },
      continue: true,
    }
  }

  // 4. 恢复耗尽，输出错误
  return {
    state,
    continue: false,
  }
}
```

---

## 三、API 错误分类与恢复（10分钟）

### 3.1 错误类型

```typescript
// API 错误分类

const API_ERROR_CATEGORIES = {
  // 可恢复错误
  recoverable: [
    'rate_limit_error',      // 速率限制
    'overloaded_error',      // 服务器过载
    'prompt_too_long',       // 上下文超限
    'max_output_tokens',     // 输出超限
  ],

  // 不可恢复错误
  unrecoverable: [
    'authentication_error',   // 认证失败
    'permission_error',      // 权限错误
    'invalid_request_error', // 请求格式错误
  ],

  // 需要回退的错误
  fallback: [
    'overloaded_error',      // 可尝试备用模型
  ],
}
```

### 3.2 Model Fallback

```typescript
// Model Fallback 实现

class ModelFallbackHandler {
  async handleFallback(
    error: FallbackTriggeredError,
    state: State,
  ): Promise<{ state: State; continue: boolean }> {
    // 1. 切换到备用模型
    const fallbackModel = state.fallbackModel

    // 2. 清理之前的消息
    yield* yieldMissingToolResultBlocks(
      state.assistantMessages,
      'Model fallback triggered',
    )

    // 3. 丢弃流式工具执行器的待处理结果
    if (streamingToolExecutor) {
      streamingToolExecutor.discard()
      streamingToolExecutor = new StreamingToolExecutor(...)
    }

    // 4. 清理工具块
    state.assistantMessages = []
    state.toolResults = []
    state.toolUseBlocks = []
    state.needsFollowUp = false

    // 5. 更新模型
    toolUseContext.options.mainLoopModel = fallbackModel

    // 6. 剥离子信Thinking签名（不同模型不兼容）
    if (process.env.USER_TYPE === 'ant') {
      state.messages = stripSignatureBlocks(state.messages)
    }

    // 7. 记录事件
    logEvent('tengu_model_fallback_triggered', {
      original_model: error.originalModel,
      fallback_model: fallbackModel,
    })

    // 8. 继续执行
    return { state, continue: true }
  }
}
```

---

## 四、媒体错误恢复（5分钟）

### 4.1 媒体错误类型

```typescript
// 媒体错误类型

const MEDIA_ERROR_TYPES = {
  image_size_error: '图片尺寸超出限制',
  image_resize_error: '图片缩放失败',
  pdf_size_error: 'PDF 文件过大',
  too_many_images: '图片数量过多',
}
```

### 4.2 媒体错误恢复

```typescript
// 媒体错误恢复流程

async function handleMediaError(
  error: ImageSizeError | ImageResizeError,
): Promise<void> {
  // 1. 返回用户友好的错误消息
  yield createAssistantAPIErrorMessage({
    content: error.message,
  })

  // 2. 标记为媒体错误
  return { reason: 'image_error' }
}
```

---

## 五、Circuit Breaker 模式（5分钟）

### 5.1 Autocompact Circuit Breaker

```typescript
// Circuit Breaker 实现

class AutocompactCircuitBreaker {
  // 最大连续失败次数
  static readonly MAX_CONSECUTIVE_FAILURES = 3

  // 检查是否应该继续尝试
  shouldAttempt(
    tracking?: AutoCompactTrackingState,
  ): boolean {
    if (tracking?.consecutiveFailures === undefined) {
      return true
    }

    return tracking.consecutiveFailures < this.MAX_CONSECUTIVE_FAILURES
  }

  // 记录失败
  recordFailure(
    tracking?: AutoCompactTrackingState,
  ): number {
    const prev = tracking?.consecutiveFailures ?? 0
    const next = prev + 1

    if (next >= this.MAX_CONSECUTIVE_FAILURES) {
      logWarning(
        `autocompact: circuit breaker tripped after ${next} consecutive failures`
      )
    }

    return next
  }
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Task Budget 机制               │
│ ✅ 续接（Continuation）           │
│ ✅ Max Output Tokens 恢复        │
│ ✅ Model Fallback               │
│ ✅ Circuit Breaker 模式         │
└─────────────────────────────────────┘

错误恢复原则：
┌─────────────────────────────────────┐
│  1. 可恢复错误 → 自动重试       │
│  2. 不可恢复错误 → 立即返回      │
│  3. 回退模型 → 清理状态         │
│  4. 连续失败 → Circuit Breaker  │
└─────────────────────────────────────┘
```

---

*第X课完成*
