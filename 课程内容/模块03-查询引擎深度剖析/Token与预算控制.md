# 第10课：Token 与预算控制

**课时长度**：约45分钟

## 一、Token 计算模型（15分钟）

### 1.1 Token 的定义

**Token 是 LLM 处理文本的基本单位**：
- 英文：1 token ≈ 0.75 个单词
- 中文：1 token ≈ 1-2 个字符

```
Token 化示例：

英文: "Hello, world!"
Token: ["Hello", ",", " world", "!"] = 4 tokens

中文: "你好，世界！"
Token: ["你", "好", "，", "世", "界", "！"] = 6 tokens
```

### 1.2 Token 计算函数

```typescript
// src/utils/tokenizer.ts

import { encoding_for_model } from 'tiktoken'

export function countTokens(
  text: string,
  model: Model
): number {
  const encoder = encoding_for_model(getModelName(model))
  const tokens = encoder.encode(text)
  return tokens.length
}

export function countMessagesTokens(
  messages: Message[],
  model: Model
): number {
  const encoder = encoding_for_model(getModelName(model))

  let total = 0

  for (const message of messages) {
    // 每条消息的基础开销
    total += 4  // <im_start>{role}\n{content}<im_end>\n


    // 内容 token
    if (message.type === 'user' || message.type === 'assistant') {
      if ('content' in message) {
        total += countTokens(message.content, model)
      }
    }

    if (message.type === 'tool_result') {
      total += countTokens(message.content, model)
    }
  }

  // 额外的系统消息开销
  total += 3  // <im_start>system\n

  return total
}

export function estimateCost(
  inputTokens: number,
  outputTokens: number,
  model: Model
): number {
  const pricing = getModelPricing(model)
  const inputCost = (inputTokens / 1_000_000) * pricing.inputPerMillion
  const outputCost = (outputTokens / 1_000_000) * pricing.outputPerMillion
  return inputCost + outputCost
}
```

### 1.3 不同模型的 Token 计算

```typescript
// 模型定价
const MODEL_PRICING = {
  'claude-3-5-sonnet-20241022': {
    input: 3,      // $3 / M tokens
    output: 15,    // $15 / M tokens
  },
  'claude-3-opus-20240229': {
    input: 15,
    output: 75,
  },
  'claude-3-haiku-20240307': {
    input: 0.25,
    output: 1.25,
  },
}
```

---

## 二、预算控制机制（15分钟）

### 2.1 预算配置

**【关键】CCB 的预算控制设计**

```typescript
// src/types/budget.ts

export interface BudgetConfig {
  // Token 预算
  maxTokensPerQuery?: number      // 单次查询最大 token
  maxTokensTotal?: number         // 会话总 token 上限

  // USD 预算
  maxBudgetUsd?: number          // 会话最大费用（美元）
  warnAtPercent?: number         // 警告阈值（百分比）

  // 行为配置
  actionWhenExhausted?: 'error' | 'warn' | 'compact'
  allowOverage?: boolean         // 是否允许超出预算
}

export interface BudgetStatus {
  // Token 状态
  inputTokens: number
  outputTokens: number
  totalTokens: number
  maxTokens: number

  // USD 状态
  estimatedCost: number
  maxBudget: number
  budgetRemaining: number

  // 状态
  isWarning: boolean
  isExhausted: boolean
  percentUsed: number
}
```

### 2.2 预算检查

```typescript
// src/services/budget.ts

export class BudgetManager {
  private config: BudgetConfig
  private totalTokens = 0
  private totalCost = 0

  constructor(config: BudgetConfig) {
    this.config = config
  }

  checkBudget(usage: Usage): BudgetCheckResult {
    // 1. 检查 Token 预算
    if (this.config.maxTokensTotal) {
      const newTotal = this.totalTokens + usage.total_tokens
      if (newTotal > this.config.maxTokensTotal) {
        return {
          allowed: false,
          reason: `Token budget exceeded: ${newTotal} > ${this.config.maxTokensTotal}`,
          action: 'error',
        }
      }

      // 警告
      const percent = (newTotal / this.config.maxTokensTotal) * 100
      if (percent >= (this.config.warnAtPercent ?? 80)) {
        return {
          allowed: true,
          warning: `Token usage at ${percent.toFixed(1)}%`,
          action: 'warn',
        }
      }
    }

    // 2. 检查 USD 预算
    if (this.config.maxBudgetUsd) {
      const cost = this.estimateCost(usage)
      const newTotalCost = this.totalCost + cost

      if (newTotalCost > this.config.maxBudgetUsd) {
        return {
          allowed: this.config.allowOverage ?? false,
          reason: `Budget exceeded: $${newTotalCost.toFixed(4)} > $${this.config.maxBudgetUsd}`,
          action: this.config.actionWhenExhausted ?? 'error',
        }
      }

      // 警告
      const percent = (newTotalCost / this.config.maxBudgetUsd) * 100
      if (percent >= (this.config.warnAtPercent ?? 80)) {
        return {
          allowed: true,
          warning: `Budget at ${percent.toFixed(1)}% ($${newTotalCost.toFixed(4)})`,
          action: 'warn',
        }
      }
    }

    return { allowed: true, action: 'proceed' }
  }

  recordUsage(usage: Usage) {
    this.totalTokens += usage.total_tokens
    this.totalCost += this.estimateCost(usage)
  }

  getStatus(): BudgetStatus {
    return {
      inputTokens: 0,  // 从 usage 获取
      outputTokens: 0,
      totalTokens: this.totalTokens,
      maxTokens: this.config.maxTokensTotal ?? Infinity,
      estimatedCost: this.totalCost,
      maxBudget: this.config.maxBudgetUsd ?? Infinity,
      budgetRemaining: (this.config.maxBudgetUsd ?? Infinity) - this.totalCost,
      isWarning: false,
      isExhausted: this.totalTokens >= (this.config.maxTokensTotal ?? Infinity),
      percentUsed: this.totalTokens / (this.config.maxTokensTotal ?? Infinity) * 100,
    }
  }
}
```

### 2.3 实时监控

```typescript
// 预算监控装饰器
function withBudgetCheck<T extends (...args: any[]) => any>(
  fn: T,
  budgetManager: BudgetManager
): T {
  return (async (...args: Parameters<T>) => {
    const check = budgetManager.checkBudget({ total_tokens: 0 })
    if (!check.allowed) {
      throw new BudgetExceededError(check.reason)
    }
    if (check.warning) {
      console.warn(check.warning)
    }

    const result = await fn(...args)

    // 记录使用量
    if (result.usage) {
      budgetManager.recordUsage(result.usage)
    }

    return result
  }) as T
}
```

---

## 三、实时使用量追踪（10分钟）

### 3.1 使用量采集

```typescript
// 使用量追踪
export interface UsageTracker {
  track(usage: Usage): void
  getTotal(): Usage
  getCost(): number
  getHistory(): UsageEvent[]
  reset(): void
}

export class UsageTrackerImpl implements UsageTracker {
  private history: UsageEvent[] = []

  track(usage: Usage) {
    this.history.push({
      timestamp: Date.now(),
      usage,
      cost: this.calculateCost(usage),
    })
  }

  getTotal(): Usage {
    return this.history.reduce(
      (acc, event) => ({
        input_tokens: acc.input_tokens + event.usage.input_tokens,
        output_tokens: acc.output_tokens + event.usage.output_tokens,
        total_tokens: acc.total_tokens + event.usage.total_tokens,
      }),
      { input_tokens: 0, output_tokens: 0, total_tokens: 0 }
    )
  }

  getCost(): number {
    return this.history.reduce((acc, event) => acc + event.cost, 0)
  }
}
```

### 3.2 报告生成

```typescript
// 生成使用报告
export function generateUsageReport(tracker: UsageTracker): string {
  const total = tracker.getTotal()
  const cost = tracker.getCost()

  return `
╔══════════════════════════════════════════════════════╗
║               会话使用报告                           ║
╠══════════════════════════════════════════════════════╣
║  输入 Token:    ${total.input_tokens.toLocaleString().padStart(15)}              ║
║  输出 Token:    ${total.output_tokens.toLocaleString().padStart(15)}              ║
║  总计 Token:    ${total.total_tokens.toLocaleString().padStart(15)}              ║
╠══════════════════════════════════════════════════════╣
║  估计费用:      $${cost.toFixed(4).padStart(14)}              ║
╚══════════════════════════════════════════════════════╝
  `
}
```

---

## 四、成本优化策略（5分钟）

```
┌─────────────────────────────────────────────────────┐
│                成本优化策略                          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 模型选择                                        │
│     • 简单任务用便宜模型（Haiku）                    │
│     • 复杂任务用强大模型（Sonnet/Opus）              │
│                                                     │
│  2. 上下文优化                                      │
│     • 及时压缩历史                                  │
│     • 避免重复传递相同内容                           │
│                                                     │
│  3. 缓存利用                                        │
│     • API 缓存相同请求                              │
│     • 工具结果缓存                                  │
│                                                     │
│  4. 参数调优                                        │
│     • 合理设置 maxTokens                            │
│     • 适当使用 temperature                          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 五、本课小结

```
┌─────────────────────────────────────┐
│           第10课 关键概念            │
├─────────────────────────────────────┤
│ ✅ Token 计算模型                    │
│ ✅ 预算配置与检查                    │
│ ✅ 实时监控与警告                    │
│ ✅ 使用量追踪                        │
│ ✅ 成本优化策略                      │
└─────────────────────────────────────┘
```

---
