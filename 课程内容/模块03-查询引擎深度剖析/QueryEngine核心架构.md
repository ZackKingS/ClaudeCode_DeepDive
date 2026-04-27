# 第7课：QueryEngine 核心架构

**课时长度**：约55分钟

## 一、QueryEngine 角色定位（10分钟）

### 1.1 什么是 QueryEngine？

**QueryEngine 是 CCB 的大脑**，它负责：

1. **接收用户输入**：解析和理解用户查询
2. **构建请求上下文**：组织发送给 LLM 的消息
3. **执行查询循环**：多轮对话的协调
4. **处理工具调用**：工具执行与结果处理
5. **管理对话状态**：消息历史维护

```
QueryEngine 在架构中的位置：

┌─────────────────────────────────────────────────────┐
│                    main.tsx                         │
│                                                     │
│  ┌───────────────────────────────────────────────┐ │
│  │              QueryEngine                      │  ◄── 核心
│  │                                               │ │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐     │ │
│  │  │ query() │  │ compact │  │  hooks  │     │ │
│  │  └─────────┘  └─────────┘  └─────────┘     │ │
│  └───────────────────────────────────────────────┘ │
│                        │                             │
└────────────────────────┼────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│    Tools     │  │   Context    │  │   LLM API    │
└──────────────┘  └──────────────┘  └──────────────┘
```

### 1.2 QueryEngine 的核心职责

**【关键】QueryEngine 的五大职责**

| 职责 | 说明 | 关键代码 |
|-----|------|---------|
| **查询编排** | 协调整个查询流程 | `query()` 方法 |
| **消息管理** | 构建和管理消息 | `buildMessages()` |
| **工具协调** | 执行和管理工具 | `executeTools()` |
| **状态同步** | 与 AppState 同步 | `updateState()` |
| **错误处理** | 错误恢复与重试 | `retryOnError()` |

### 1.3 QueryEngine 的设计原则

**原则一：单一职责**
```
QueryEngine 只负责查询编排
不直接处理工具执行（委托给 ToolOrchestration）
不直接管理状态（通过 AppState）
```

**原则二：可测试性**
```
QueryEngine 是纯函数式的
通过依赖注入获得外部能力
易于 Mock 和测试
```

**原则三：可观测性**
```
所有关键操作都有日志
支持 Langfuse 追踪
错误信息完整
```

---

## 二、SDK 模式 vs Headless 模式（15分钟）

### 2.1 两种模式概述

CCB 支持两种使用模式：

```
┌─────────────────────────────────────────────────────┐
│                   SDK 模式                          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐       │
│  │ Your    │───►│ Claude  │───►│  Your   │       │
│  │ App     │    │  Code   │    │  App    │       │
│  └─────────┘    │  SDK    │    └─────────┘       │
│                  └─────────┘                       │
│                       │                             │
│                       ▼                             │
│                  Claude API                         │
│                                                     │
│  特点：深度集成，完全控制                            │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│                  Headless 模式                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Claude Code ──► REPL ──► CLI                      │
│                                                     │
│  特点：独立运行，零集成成本                          │
└─────────────────────────────────────────────────────┘
```

### 2.2 SDK 模式

**SDK 模式适合**：
- IDE 插件
- 桌面应用
- 自动化脚本
- 需要深度定制的场景

```typescript
// SDK 模式示例
import { ClaudeCode } from '@anthropic-ai/claude-code-sdk'

const claude = new ClaudeCode({
  apiKey: process.env.ANTHROPIC_API_KEY,
  model: 'claude-3-5-sonnet-20241022',
})

// 在你的应用中嵌入 Claude Code
const result = await claude.query({
  message: '分析这个代码库的架构',
  tools: [...defaultTools, customTools],
  onMessage: (msg) => {
    // 处理实时消息
    console.log(msg.type, msg.content)
  }
})
```

### 2.3 Headless 模式

**Headless 模式适合**：
- 独立使用
- CI/CD 集成
- 简单自动化
- 快速原型

```typescript
// Headless 模式示例
import { ClaudeCode } from '@anthropic-ai/claude-code'

const claude = new ClaudeCode({
  apiKey: process.env.ANTHROPIC_API_KEY,
})

// 直接运行查询
const result = await claude.query('分析项目架构')
console.log(result.output)
```

### 2.4 CCB 的模式实现

**【关键】CCB 通过配置选择模式**

```typescript
// src/QueryEngine.ts

export class QueryEngine {
  private mode: 'sdk' | 'headless'

  constructor(options: {
    mode?: 'sdk' | 'headless'
    // 其他配置...
  }) {
    this.mode = options.mode ?? 'headless'
  }

  async query(params: QueryParams): Promise<QueryResult> {
    if (this.mode === 'sdk') {
      return this.querySDK(params)
    } else {
      return this.queryHeadless(params)
    }
  }

  // SDK 模式的实现
  private async querySDK(params: QueryParams): Promise<QueryResult> {
    // SDK 模式：支持回调、事件等
    const callbacks = params.callbacks ?? {}
    // ...
  }

  // Headless 模式的实现
  private async queryHeadless(params: QueryParams): Promise<QueryResult> {
    // Headless 模式：简单输出
    // ...
  }
}
```

---

## 三、参数封装设计（15分钟）

### 3.1 QueryParams 定义

**【关键】CCB 使用强类型参数封装**

```typescript
// src/types/query.ts

export interface QueryParams {
  // 必需参数
  message: string
  systemPrompt?: string

  // 模型配置
  model?: Model
  maxTokens?: number
  temperature?: number
  topP?: number
  stopSequences?: string[]

  // 上下文配置
  contextFiles?: string[]
  maxTokensToConsume?: number

  // 工具配置
  tools?: Tool[]
  toolChoice?: ToolChoice

  // 回调配置
  onMessage?: (msg: Message) => void
  onToolCall?: (tool: ToolUse) => void
  onToken?: (token: string) => void

  // 高级配置
  precomputedInternetSearchResults?: SearchResult[]
  extraSqlContexts?: SqlContext[]
}

export interface QueryResult {
  // 输出
  output: string
  messages: Message[]
  toolResults: ToolResult[]

  // 统计
  usage: Usage
  latencyMs: number

  // 错误信息
  error?: Error
}
```

### 3.2 类型安全的好处

**类型检查**：

```typescript
// TypeScript 会在编译时检查
const params: QueryParams = {
  message: '分析项目',
  temperature: 0.7,     // ✓ 类型正确
  maxTokens: 1000,      // ✓
  invalidField: true,   // ✗ 编译错误
}
```

**IDE 自动补全**：

```typescript
// IDE 会提供完整的属性提示
const params: QueryParams = {
  message: '分析项目',
  model: 'claude-3-5-sonnet',  // 自动提示可选模型
  tools: [                      // 自动提示工具配置
    {
      name: 'Bash',
      description: 'Execute shell commands',
    }
  ]
}
```

### 3.3 参数验证

**使用 Zod 进行运行时验证**：

```typescript
import { z } from 'zod'

export const QueryParamsSchema = z.object({
  message: z.string().min(1),

  systemPrompt: z.string().optional(),

  model: z.enum([
    'claude-3-5-sonnet-20241022',
    'claude-3-opus-20240229',
    'claude-3-haiku-20240307',
  ]).optional(),

  maxTokens: z.number().min(1).max(8192).optional(),

  temperature: z.number().min(0).max(2).optional(),

  tools: z.array(ToolSchema).optional(),

  onMessage: z.function().optional(),
  onToolCall: z.function().optional(),
})

export function validateQueryParams(params: unknown): QueryParams {
  return QueryParamsSchema.parse(params)
}
```

### 3.4 默认值处理

```typescript
const DEFAULT_PARAMS: Partial<QueryParams> = {
  model: 'claude-3-5-sonnet-20241022',
  maxTokens: 4096,
  temperature: 1.0,
  toolChoice: 'auto',
  maxTokensToConsume: 100000,
}

export function mergeWithDefaults(
  params: QueryParams
): Required<QueryParams> {
  return {
    ...DEFAULT_PARAMS,
    ...params,
  }
}
```

---

## 四、多 Provider 支持（15分钟）

### 4.1 为什么需要多 Provider？

```
Provider 支持的场景：

┌─────────────────────────────────────────────────────┐
│  场景 1: 成本优化                                    │
│  • 简单任务用便宜模型                                │
│  • 复杂任务用强大模型                                │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│  场景 2: 延迟优化                                    │
│  • 本地部署模型减少延迟                              │
│  • 云端模型提供更强能力                              │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│  场景 3: 合规要求                                    │
│  • 某些数据必须使用本地部署                          │
│  • 某些场景可以使用云端                              │
└─────────────────────────────────────────────────────┘
```

### 4.2 CCB 的 Provider 抽象

**【关键】CCB 使用适配器模式支持多 Provider**

```typescript
// src/adapters/base.ts

export interface LLMAdapter {
  // 模型信息
  readonly name: string
  readonly supportedModels: Model[]

  // 流式调用
  stream(params: StreamParams): AsyncIterable<StreamEvent>

  // 非流式调用
  generate(params: GenerateParams): Promise<GenerateResult>

  // 健康检查
  healthCheck(): Promise<boolean>
}

// src/adapters/
export class AnthropicAdapter implements LLMAdapter {
  readonly name = 'anthropic'
  readonly supportedModels = ['claude-3-5-sonnet-20241022', ...]

  stream(params: StreamParams): AsyncIterable<StreamEvent> {
    // 调用 Anthropic API
  }
}

export class BedrockAdapter implements LLMAdapter {
  readonly name = 'aws-bedrock'
  readonly supportedModels = ['anthropic.claude-3-5-sonnet-20241022-v1:0', ...]

  stream(params: StreamParams): AsyncIterable<StreamEvent> {
    // 调用 AWS Bedrock
  }
}

export class VertexAdapter implements LLMAdapter {
  readonly name = 'google-vertex'
  readonly supportedModels = ['claude-3-5-sonnet@20241022', ...]

  stream(params: StreamParams): AsyncIterable<StreamEvent> {
    // 调用 Google Vertex AI
  }
}
```

### 4.3 Provider 选择逻辑

```typescript
// src/adapters/registry.ts

export class AdapterRegistry {
  private adapters: Map<string, LLMAdapter> = new Map()

  register(name: string, adapter: LLMAdapter) {
    this.adapters.set(name, adapter)
  }

  get(name: string): LLMAdapter {
    const adapter = this.adapters.get(name)
    if (!adapter) {
      throw new Error(`Unknown adapter: ${name}`)
    }
    return adapter
  }

  selectForModel(model: Model): LLMAdapter {
    for (const adapter of this.adapters.values()) {
      if (adapter.supportedModels.includes(model)) {
        return adapter
      }
    }
    throw new Error(`No adapter found for model: ${model}`)
  }
}

// 使用
const registry = new AdapterRegistry()
registry.register('anthropic', new AnthropicAdapter())
registry.register('bedrock', new BedrockAdapter())

// 自动选择合适的 adapter
const adapter = registry.selectForModel('claude-3-5-sonnet-20241022')
```

### 4.4 配置注入与测试（QueryDeps）

**【关键】CCB 使用依赖注入提高可测试性**

```typescript
// src/query/deps.ts

// I/O 依赖注入接口
export type QueryDeps = {
  // 模型调用
  callModel: typeof queryModelWithStreaming

  // 压缩
  microcompact: typeof microcompactMessages
  autocompact: typeof autoCompactIfNeeded

  // 平台
  uuid: () => string
}

// 生产环境依赖
export function productionDeps(): QueryDeps {
  return {
    callModel: queryModelWithStreaming,
    microcompact: microcompactMessages,
    autocompact: autoCompactIfNeeded,
    uuid: randomUUID,
  }
}

// 测试中的 mock
const mockDeps: QueryDeps = {
  callModel: mockCallModel,
  microcompact: mockMicrocompact,
  autocompact: mockAutocompact,
  uuid: () => 'mock-uuid'
}
```

### 4.5 查询配置（QueryConfig）

```typescript
// src/query/config.ts

// 不可变配置（每个 query() 调用时快照一次）
export type QueryConfig = {
  sessionId: SessionId

  // 运行时门控（环境变量/Statsig）
  gates: {
    streamingToolExecution: boolean  // 流式工具执行
    emitToolUseSummaries: boolean   // 工具摘要
    isAnt: boolean
    fastModeEnabled: boolean
  }
}

// 构建查询配置
export function buildQueryConfig(): QueryConfig {
  return {
    sessionId: getSessionId(),
    gates: {
      streamingToolExecution: checkStatsigFeatureGate_CACHED_MAY_BE_STALE(
        'tengu_streaming_tool_execution2',
      ),
      emitToolUseSummaries: isEnvTruthy(
        process.env.CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES,
      ),
      isAnt: process.env.USER_TYPE === 'ant',
      fastModeEnabled: !isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_FAST_MODE),
    },
  }
}
```

### 4.6 循环状态管理（State）

```typescript
// src/query.ts

// 循环迭代间传递的可变状态
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined
  maxOutputTokensRecoveryCount: number
  hasAttemptedReactiveCompact: boolean
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<ToolUseSummaryMessage | null> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  // 上一次迭代继续的原因
  transition: Continue | undefined
}
```

---

## 六、Thinking 配置集成

### 6.1 Thinking 配置注入

```typescript
// QueryEngine 中初始化 Thinking 配置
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

## 七、本课小结

### 7.1 关键概念

```
┌─────────────────────────────────────┐
│           第7课 关键概念              │
├─────────────────────────────────────┤
│ ✅ QueryEngine 核心职责               │
│ ✅ SDK 模式 vs Headless 模式         │
│ ✅ 参数封装与类型安全                 │
│ ✅ 多 Provider 支持架构               │
│ ✅ 适配器模式的应用                  │
│ ✅ QueryDeps 依赖注入                │
│ ✅ QueryConfig 配置快照             │
└─────────────────────────────────────┘
```

### 7.2 架构图

```
┌─────────────────────────────────────┐
│          QueryEngine                 │
├─────────────────────────────────────┤
│                                     │
│  职责: 查询编排 + 消息管理            │
│        + 工具协调 + 状态同步           │
│                                     │
│  模式: SDK / Headless               │
│                                     │
│  参数: 强类型 + Zod 验证             │
│                                     │
│  Provider: 适配器模式               │
│                                     │
│  测试: QueryDeps 依赖注入            │
│                                     │
└─────────────────────────────────────┘
```

### 7.3 下节预告

**第8课：查询循环实现原理**
- 查询循环的核心流程
- 消息构建与上下文注入
- 错误恢复机制

---

## 八、工具结果缺失恢复机制

### 8.1 yieldMissingToolResultBlocks

当工具执行中断或失败时，系统会为缺失的工具结果生成占位符：

```typescript
// src/query.ts

function* yieldMissingToolResultBlocks(
  assistantMessages: AssistantMessage[],
  errorMessage: string,
) {
  for (const assistantMessage of assistantMessages) {
    // 提取所有 tool_use 块
    const toolUseBlocks = (Array.isArray(assistantMessage.message?.content)
      ? assistantMessage.message.content
      : []
    ).filter((content: { type: string }) => content.type === 'tool_use') as ToolUseBlock[]

    // 为每个工具调用生成错误消息
    for (const toolUse of toolUseBlocks) {
      yield createUserMessage({
        content: [{
          type: 'tool_result',
          content: errorMessage,
          is_error: true,
          tool_use_id: toolUse.id,
        }],
        toolUseResult: errorMessage,
        sourceToolAssistantUUID: assistantMessage.uuid,
      })
    }
  }
}
```

### 8.2 Max Output Tokens 恢复限制

```typescript
// 最大输出恢复尝试次数
const MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3

// 检测是否应 withheld max_output_tokens 错误
function isWithheldMaxOutputTokens(
  msg: Message | StreamEvent | undefined,
): msg is AssistantMessage {
  return msg?.type === 'assistant' && msg.apiError === 'max_output_tokens'
}
```

---

## 九、本课完整小结

### 9.1 关键概念

```
┌─────────────────────────────────────┐
│           第7课 完整关键概念           │
├─────────────────────────────────────┤
│ ✅ QueryEngine 核心职责               │
│ ✅ SDK 模式 vs Headless 模式         │
│ ✅ 参数封装与类型安全                 │
│ ✅ 多 Provider 支持架构               │
│ ✅ 适配器模式的应用                  │
│ ✅ QueryDeps 依赖注入                │
│ ✅ QueryConfig 配置快照             │
│ ✅ Thinking 配置集成                │
│ ✅ 工具结果缺失恢复                  │
└─────────────────────────────────────┘
```

---

