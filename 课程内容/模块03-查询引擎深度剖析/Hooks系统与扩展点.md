# 第11课：Hooks 系统与扩展点

**课时长度**：约50分钟

## 一、Hooks 系统概述（10分钟）

### 1.1 什么是 Hooks？

**Hooks 是一种扩展机制**，允许在特定时机插入自定义逻辑，而不需要修改核心代码。

```
Hook 示意图：

┌─────────────────────────────────────────────────────┐
│                                                     │
│  QueryEngine                                         │
│  ┌─────────────────────────────────────────────┐   │
│  │                                             │   │
│  │   pre_query_hook?()                         │   │
│  │         │                                  │   │
│  │         ▼                                  │   │
│  │   ┌──────────────────┐                     │   │
│  │   │   Query Loop     │                     │   │
│  │   └──────────────────┘                     │   │
│  │         │                                  │   │
│  │         ▼                                  │   │
│  │   post_response_hook?()                    │   │
│  │         │                                  │   │
│  │         ▼                                  │   │
│  │   stop_hook?()                             │   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB 的 Hook 类型

```typescript
// src/hooks/types.ts

export type HookType =
  | 'pre_query'      // 查询前
  | 'post_query'     // 查询后
  | 'pre_tool'       // 工具执行前
  | 'post_tool'      // 工具执行后
  | 'stop'           // 终止条件检查
  | 'compact'        // 压缩触发时
  | 'error'          // 错误处理

export interface Hook {
  name: string
  type: HookType
  enabled?: boolean

  // 执行函数
  execute(context: HookContext): Promise<HookResult> | HookResult
}

export interface HookContext {
  // 通用
  sessionId: string
  messages: Message[]

  // 特定于类型的上下文
  queryContext?: { prompt: string; params: QueryParams }
  toolContext?: { tool: ToolUse; result?: ToolResult }
  errorContext?: { error: Error }
}

export interface HookResult {
  // 是否继续执行
  continue: boolean

  // 可选的修改
  modifications?: {
    messages?: Message[]
    params?: Partial<QueryParams>
    toolResult?: ToolResult
  }

  // 错误信息
  error?: string
}
```

---

## 二、Pre-query Hooks（10分钟）

```typescript
// Pre-query Hook 示例

export class PreQueryHooks {
  async execute(
    params: QueryParams,
    context: HookContext
  ): Promise<HookResult> {
    // 1. 验证输入
    const validation = await this.validateInput(params)
    if (!validation.valid) {
      return { continue: false, error: validation.error }
    }

    // 2. 预处理参数
    const modifiedParams = await this.preprocessParams(params)

    // 3. 添加上下文
    const enrichedContext = await this.enrichContext(context, params)

    return {
      continue: true,
      modifications: {
        params: modifiedParams,
      },
    }
  }

  private async preprocessParams(params: QueryParams): Promise<QueryParams> {
    return {
      ...params,
      // 添加默认参数
      maxTokens: params.maxTokens ?? 4096,

      // 清理输入
      message: this.sanitizeInput(params.message),
    }
  }
}

// 使用示例：日志记录 Hook
export class LoggingHook implements Hook {
  name = 'logging'
  type = 'pre_query'

  async execute(context: HookContext): Promise<HookResult> {
    console.log(`[Query] Session: ${context.sessionId}`)
    console.log(`[Query] Prompt: ${context.queryContext?.prompt.slice(0, 100)}...`)
    return { continue: true }
  }
}
```

---

## 三、Post-response Hooks（10分钟）

```typescript
// Post-response Hook 示例

export class PostQueryHooks {
  async execute(
    response: QueryResult,
    context: HookContext
  ): Promise<HookResult> {
    // 1. 记录响应统计
    await this.recordStats(response)

    // 2. 后处理响应
    const processedResponse = await this.postProcess(response)

    // 3. 通知外部系统
    await this.notifyExternal(response)

    return {
      continue: true,
      modifications: {
        messages: processedResponse.messages,
      },
    }
  }

  private async recordStats(response: QueryResult): Promise<void> {
    await analytics.track({
      event: 'query_completed',
      sessionId: response.sessionId,
      usage: response.usage,
      latencyMs: response.latencyMs,
    })
  }
}
```

---

## 四、Stop Hooks 与终止条件（10分钟）

```typescript
// Stop Hook 实现

export class StopHooks {
  async shouldStop(
    state: LoopState,
    context: HookContext
  ): Promise<StopDecision> {
    // 1. 检查内置终止条件
    if (this.checkBuiltInConditions(state)) {
      return { stop: true, reason: 'Built-in condition met' }
    }

    // 2. 执行 Stop Hooks
    for (const hook of this.hooks) {
      if (hook.type !== 'stop') continue

      const result = await hook.execute(context)
      if (!result.continue) {
        return { stop: true, reason: result.error ?? 'Hook stopped' }
      }
    }

    // 3. 检查循环次数
    if (state.loopCount > MAX_LOOP_COUNT) {
      return { stop: true, reason: 'Max loop count exceeded' }
    }

    // 4. 检查资源使用
    if (state.tokenUsage > MAX_TOKEN_USAGE) {
      return { stop: true, reason: 'Token budget exhausted' }
    }

    return { stop: false }
  }

  private checkBuiltInConditions(state: LoopState): boolean {
    // 纯文本响应 - 完成
    if (state.lastMessage.type === 'assistant' &&
        !hasToolCalls(state.lastMessage)) {
      return true
    }

    // 用户中断
    if (state.isInterrupted) {
      return true
    }

    return false
  }
}
```

---

## 五、Hook 链执行（10分钟）

```typescript
// Hook 链执行器

export class HookChain {
  private hooks: Hook[] = []

  addHook(hook: Hook) {
    this.hooks.push(hook)
  }

  removeHook(name: string) {
    this.hooks = this.hooks.filter(h => h.name !== name)
  }

  async execute<T extends HookType>(
    type: T,
    context: HookContext
  ): Promise<HookResult> {
    // 获取同类型的 Hooks
    const relevantHooks = this.hooks.filter(h => h.type === type && h.enabled !== false)

    // 按优先级排序
    const sorted = this.sortByPriority(relevantHooks)

    // 依次执行
    for (const hook of sorted) {
      try {
        const result = await hook.execute(context)

        if (!result.continue) {
          return result  // Hook 拒绝继续
        }

        // 应用修改
        if (result.modifications) {
          context = this.applyModifications(context, result.modifications)
        }
      } catch (error) {
        // 单个 Hook 失败不影响整体
        console.error(`Hook ${hook.name} failed:`, error)
      }
    }

    return { continue: true, modifications: {} }
  }

  private sortByPriority(hooks: Hook[]): Hook[] {
    return [...hooks].sort((a, b) => {
      const priorityA = (a as any).priority ?? 50
      const priorityB = (b as any).priority ?? 50
      return priorityA - priorityB  // 数字越小越先执行
    })
  }
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│           第11课 关键概念            │
├─────────────────────────────────────┤
│ ✅ Hook 系统设计理念                 │
│ ✅ Pre/Post-query Hooks            │
│ ✅ Stop Hooks 终止条件              │
│ ✅ Hook 链执行顺序                  │
│ ✅ 错误隔离与恢复                    │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│         CCB Hook 类型                │
├─────────────────────────────────────┤
│  pre_query  │ 查询前执行            │
│  post_query │ 查询后执行            │
│  pre_tool   │ 工具前执行            │
│  post_tool  │ 工具后执行            │
│  stop       │ 终止条件检查          │
│  compact    │ 压缩时执行            │
│  error      │ 错误处理             │
└─────────────────────────────────────┘
```

---
