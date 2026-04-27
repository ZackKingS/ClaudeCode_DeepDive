# 第12课补充：Thinking 机制深度解析

**课时长度**：约40分钟

---

## 一、Thinking 机制概述（10分钟）

### 1.1 什么是 Thinking？

**【关键】Thinking 是 Claude Code 的深度思考机制，允许模型在生成最终响应前进行内部推理**

```
┌─────────────────────────────────────────────────────┐
│  Thinking vs 非 Thinking 对比                        │
├─────────────────────────────────────────────────────┤
│                                                     │
│  非 Thinking 模式：                                  │
│  ┌─────────────────────────────────────────────┐   │
│  │ 输入 → 快速响应 → 输出                      │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  Thinking 模式：                                    │
│  ┌─────────────────────────────────────────────┐   │
│  │ 输入 → [内部推理] → 深度思考 → 输出         │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  优势：                                            │
│  • 更复杂的推理能力                                │
│  • 更好的代码分析                                 │
│  • 更准确的规划                                   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Thinking 的三种模式

```typescript
// src/utils/thinking.ts

export type ThinkingConfig =
  | { type: 'adaptive' }        // 自适应思考（模型自动决定）
  | { type: 'enabled'; budgetTokens: number }  // 启用，指定预算
  | { type: 'disabled' }       // 禁用

// 使用示例
const config1: ThinkingConfig = { type: 'adaptive' }  // 自动
const config2: ThinkingConfig = { type: 'enabled', budgetTokens: 10000 }  // 10k tokens
const config3: ThinkingConfig = { type: 'disabled' }  // 禁用
```

---

## 二、Thinking 配置检测（10分钟）

### 2.1 模型支持检测

```typescript
// src/utils/thinking.ts

// Provider-aware thinking support detection
export function modelSupportsThinking(model: string): boolean {
  // 1. 检查 3P 模型覆盖
  const supported3P = get3PModelCapabilityOverride(model, 'thinking')
  if (supported3P !== undefined) {
    return supported3P
  }

  // 2. Ant 模型特殊处理
  if (process.env.USER_TYPE === 'ant') {
    if (resolveAntModel(model.toLowerCase())) {
      return true
    }
  }

  // 3. 1P 和 Foundry: Claude 4+ 支持
  const canonical = getCanonicalName(model)
  const provider = getAPIProvider()
  if (provider === 'foundry' || provider === 'firstParty') {
    return !canonical.includes('claude-3-')
  }

  // 4. 3P (Bedrock/Vertex): 只有 Opus 4+ 和 Sonnet 4+ 支持
  return canonical.includes('sonnet-4') || canonical.includes('opus-4')
}
```

### 2.2 Adaptive Thinking 支持

```typescript
// Adaptive Thinking 是 Claude 4.6+ 的特性
export function modelSupportsAdaptiveThinking(model: string): boolean {
  // 1. 检查 3P 模型覆盖
  const supported3P = get3PModelCapabilityOverride(model, 'adaptive_thinking')
  if (supported3P !== undefined) {
    return supported3P
  }

  const canonical = getCanonicalName(model)

  // 2. Opus 4.6+ 和 Sonnet 4.6+ 支持
  if (canonical.includes('opus-4-6') || canonical.includes('sonnet-4-6')) {
    return true
  }

  // 3. 排除旧模型
  if (canonical.includes('opus') || canonical.includes('sonnet') || canonical.includes('haiku')) {
    return false
  }

  // 4. 新模型默认启用
  const provider = getAPIProvider()
  return provider === 'firstParty' || provider === 'foundry'
}
```

### 2.3 默认启用检测

```typescript
export function shouldEnableThinkingByDefault(): boolean {
  // 1. 环境变量控制
  if (process.env.MAX_THINKING_TOKENS) {
    return parseInt(process.env.MAX_THINKING_TOKENS, 10) > 0
  }

  // 2. 其他检测逻辑...
}
```

---

## 三、Ultrathink 关键词机制（10分钟）

### 3.1 什么是 Ultrathink？

**Ultrathink** 是一个特殊关键词，用户可以在消息中包含它来触发深度思考模式。

```typescript
// 检测 ultrathink 关键词
export function hasUltrathinkKeyword(text: string): boolean {
  return /\bultrathink\b/i.test(text)
}

// 查找关键词位置（用于 UI 高亮）
export function findThinkingTriggerPositions(text: string): Array<{
  word: string
  start: number
  end: number
}> {
  const positions: Array<{ word: string; start: number; end: number }> = []

  // 使用 matchAll 避免 lastIndex 泄漏
  const matches = text.matchAll(/\bultrathink\b/gi)

  for (const match of matches) {
    if (match.index !== undefined) {
      positions.push({
        word: match[0],
        start: match.index,
        end: match.index + match[0].length,
      })
    }
  }

  return positions
}
```

### 3.2 Ultrathink 触发流程

```
┌─────────────────────────────────────────────────────┐
│  Ultrathink 触发流程                                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 用户输入包含 "ultrathink"                       │
│         ↓                                            │
│  2. hasUltrathinkKeyword() 检测                    │
│         ↓                                            │
│  3. isUltrathinkEnabled() 检查 Feature Flag        │
│         ↓                                            │
│  4. GrowthBook killswitch 检查                     │
│         ↓                                            │
│  5. 启用深度思考模式                                │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 3.3 Feature Flag 门控

```typescript
export function isUltrathinkEnabled(): boolean {
  // 1. Feature Flag 检查
  if (!feature('ULTRATHINK')) {
    return false
  }

  // 2. GrowthBook killswitch
  return getFeatureValue_CACHED_MAY_BE_STALE('tengu_turtle_carbon', true)
}
```

---

## 四、Thinking 彩虹主题（5分钟）

### 4.1 彩虹颜色系统

Claude Code 为 Thinking 输出提供了彩虹颜色主题，增强可读性：

```typescript
const RAINBOW_COLORS: Array<keyof Theme> = [
  'rainbow_red',
  'rainbow_orange',
  'rainbow_yellow',
  'rainbow_green',
  'rainbow_blue',
  'rainbow_indigo',
  'rainbow_violet',
]

const RAINBOW_SHIMMER_COLORS: Array<keyof Theme> = [
  'rainbow_red_shimmer',
  'rainbow_orange_shimmer',
  // ...
]

export function getRainbowColor(
  charIndex: number,
  shimmer: boolean = false,
): keyof Theme {
  const colors = shimmer ? RAINBOW_SHIMMER_COLORS : RAINBOW_COLORS
  return colors[charIndex % colors.length]!
}
```

### 4.2 主题应用场景

| 场景 | 颜色类型 | 说明 |
|------|----------|------|
| Thinking 文本 | 彩虹色 | 区分思考过程 |
| Shimmer 效果 | 渐变彩虹 | 动态视觉效果 |

---

## 五、Thinking 规则约束（5分钟）

### 5.1 Thinking 块的规则

**【关键】Thinking 块必须遵守以下规则**

```typescript
/**
 * The rules of thinking are lengthy and fortuitous. They require plenty of thinking
 * of most long duration and deep meditation for a wizard to wrap one's noggin around.
 *
 * The rules follow:
 * 1. A message that contains a thinking or redacted_thinking block must be part
 *    of a query whose max_thinking_length > 0
 * 2. A thinking block may not be the last message in a block
 * 3. Thinking blocks must be preserved for the duration of an assistant trajectory
 *    (a single turn, or if that turn includes a tool_use block then also its
 *    subsequent tool_result and the following assistant message)
 */
```

### 5.2 规则详解

| 规则 | 说明 | 违反后果 |
|------|------|----------|
| **规则1** | Thinking 块必须有 max_thinking_length > 0 | API 错误 |
| **规则2** | Thinking 块不能是消息列表的最后一条 | 输出不完整 |
| **规则3** | Thinking 必须在整个 assistant trajectory 中保留 | 推理中断 |

### 5.3 Trajectory 定义

```
┌─────────────────────────────────────────────────────┐
│  Assistant Trajectory（助手轨迹）                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│  简单轨迹：                                         │
│  user → assistant (thinking) → assistant (最终)    │
│                                                     │
│  复杂轨迹（含工具）：                                 │
│  user → assistant (thinking) →                     │
│         assistant (tool_use) →                      │
│         user (tool_result) →                        │
│         assistant (thinking + 最终)                 │
│                                                     │
│  Thinking 块必须在整个轨迹中保留                      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 六、Thinking 在 QueryEngine 中的集成（不完整）

### 6.1 Thinking 配置注入

```typescript
// 在 QueryEngine 中初始化 Thinking 配置
const initialThinkingConfig: ThinkingConfig = thinkingConfig
  ? thinkingConfig
  : shouldEnableThinkingByDefault() !== false
    ? { type: 'adaptive' }
    : { type: 'disabled' }
```

### 6.2 Thinking 状态追踪

```typescript
// Thinking 相关的 AppState 字段
interface ThinkingState {
  enabled: boolean
  type: 'adaptive' | 'enabled' | 'disabled'
  budgetTokens?: number
  currentUsage: number
}
```

---

## 本课小结

```
┌─────────────────────────────────────┐
│      Thinking 机制关键概念             │
├─────────────────────────────────────┤
│ ✅ Thinking 三种模式                 │
│ ✅ 模型支持检测                    │
│ ✅ Adaptive Thinking               │
│ ✅ Ultrathink 关键词触发           │
│ ✅ Feature Flag 门控             │
│ ✅ 彩虹主题系统                   │
│ ✅ Thinking 块规则约束             │
└─────────────────────────────────────┘
```

---

## 课后思考

1. **Adaptive vs Enabled**：什么时候应该使用自适应思考，什么时候应该指定预算？
2. **模型兼容性**：为什么不同模型对 Thinking 的支持不同？
3. **Token 预算**：如何确定合适的 Thinking Token 预算？
4. **规则约束**：为什么 Thinking 块必须保留在完整轨迹中？
