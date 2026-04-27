# 第X课：查询循环 Stream 处理

**课时长度**：约55分钟

---

## 一、Stream Event 概述（10分钟）

### 1.1 什么是 Stream Event？

**Stream Event 是 LLM API 流式响应的核心机制。**

```
┌─────────────────────────────────────────────────────┐
│  Stream Event 流程                                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  请求 ──► API ──► 逐块响应 ──► 组装完成              │
│                                                     │
│  事件序列：                                         │
│  1. message_start      ← 消息开始                   │
│  2. content_block_start ← 内容块开始                  │
│  3. content_block_delta ← 内容块增量                  │
│  4. content_block_delta ← 更多内容...                │
│  5. content_block_stop ← 内容块结束                  │
│  6. message_delta     ← 消息增量（usage/stop_reason）│
│  7. message_stop      ← 消息结束                    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB 中的 Stream Event 类型

```typescript
// CCB Stream Event 类型定义

type StreamEvent =
  | { type: 'message_start'; message: AssistantMessage }
  | { type: 'message_delta'; delta: MessageDelta; usage: MessageDeltaUsage }
  | { type: 'message_stop' }
  | { type: 'content_block_start'; index: number; content_block: ContentBlock }
  | { type: 'content_block_delta'; index: number; delta: ContentBlockDelta }
  | { type: 'content_block_stop'; index: number }
  | { type: 'ping' }

// CCB 中的具体事件
const CCB_STREAM_EVENTS = {
  // 1. message_start - 消息开始
  message_start: {
    handler: '重置消息使用统计',
    fields: ['id', 'type', 'role', 'content', 'model', 'stop_reason'],
  },

  // 2. message_delta - 消息增量（包含 usage 和 stop_reason）
  message_delta: {
    handler: '更新总使用量，捕获 stop_reason',
    fields: ['delta', 'usage'],
  },

  // 3. content_block_delta - 内容块增量
  content_block_delta: {
    handler: '追加内容到当前块',
    deltaTypes: [
      'text_delta',    // 文本增量
      'thinking_delta', // 思考增量（如果启用）
    ],
  },

  // 4. message_stop - 消息结束
  message_stop: {
    handler: '完成消息，触发后续处理',
  },
}
```

---

## 二、消息生命周期管理（15分钟）

### 2.1 消息状态机

```typescript
// CCB 消息状态机

class MessageStateMachine {
  // 消息状态
  type MessageState = 'idle' | 'streaming' | 'completed' | 'error'

  // 状态转换
  private transitions = {
    idle: {
      startStream: 'streaming',
    },
    streaming: {
      receiveDelta: 'streaming',    // 持续接收增量
      receiveStop: 'completed',     // 正常完成
      receiveError: 'error',        // 错误
      abort: 'error',              // 中断
    },
    completed: {
      // 终态
    },
    error: {
      retry: 'streaming',          // 重试
    },
  }
}
```

### 2.2 增量更新的处理

```typescript
// CCB 增量更新处理

class StreamHandler {
  // 当前累积的消息
  private currentMessage: Partial<AssistantMessage> = {}

  // 当前内容块
  private currentBlock: Partial<ContentBlock> | null = null
  private currentBlockIndex = 0

  // 处理流事件
  async handleEvent(event: StreamEvent): Promise<void> {
    switch (event.type) {
      case 'message_start':
        // 重置状态
        this.currentMessage = {
          id: event.message.id,
          type: 'assistant',
          message: {
            id: event.message.id,
            type: 'message',
            role: 'assistant',
            content: [],
            model: event.message.model,
            stop_reason: null,
            stop_sequence: null,
            usage: {
              input_tokens: 0,
              output_tokens: 0,
            },
          },
          timestamp: Date.now(),
        }
        break

      case 'content_block_start':
        // 开始新内容块
        this.currentBlock = this.createBlock(event.content_block)
        this.currentBlockIndex = event.index
        break

      case 'content_block_delta':
        // 增量更新内容块
        this.applyDelta(event)
        break

      case 'content_block_stop':
        // 结束内容块
        this.finalizeBlock()
        break

      case 'message_delta':
        // 更新元数据（usage 和 stop_reason）
        this.applyMessageDelta(event)
        break

      case 'message_stop':
        // 完成消息
        this.finalizeMessage()
        break
    }
  }
}
```

### 2.3 Usage 累积

```typescript
// Usage 累积处理

class UsageAccumulator {
  private currentMessageUsage: NonNullableUsage = EMPTY_USAGE
  private totalUsage: NonNullableUsage = EMPTY_USAGE

  // 在 message_start 时重置
  onMessageStart(): void {
    this.currentMessageUsage = EMPTY_USAGE
  }

  // 在 message_delta 时更新
  onMessageDelta(usage: MessageDeltaUsage): void {
    this.currentMessageUsage = updateUsage(
      this.currentMessageUsage,
      usage
    )
  }

  // 在 message_stop 时累积到总量
  onMessageStop(): void {
    this.totalUsage = accumulateUsage(
      this.totalUsage,
      this.currentMessageUsage
    )
  }

  // 获取当前消息的 usage
  getCurrentUsage(): NonNullableUsage {
    return this.currentMessageUsage
  }

  // 获取总 usage
  getTotalUsage(): NonNullableUsage {
    return this.totalUsage
  }
}
```

---

## 三、Stop Reason 处理（15分钟）

### 3.1 Stop Reason 类型

```typescript
// CCB Stop Reason 类型

type StopReason =
  | 'end_turn'      // 正常结束
  | 'max_tokens'    // 达到最大 Token 数
  | 'stop_sequence' // 遇到停止序列
  | 'tool_use'      // 需要调用工具
  | 'turn_limit'    // 达到轮次限制

// Stop Reason 处理策略
const STOP_REASON_STRATEGY = {
  end_turn: {
    action: '完成对话',
    isTerminal: true,
  },

  max_tokens: {
    action: '触发输出限制恢复',
    isTerminal: false,
  },

  stop_sequence: {
    action: '正常结束（检测到停止序列）',
    isTerminal: true,
  },

  tool_use: {
    action: '执行工具调用',
    isTerminal: false,
  },

  turn_limit: {
    action: '返回错误',
    isTerminal: true,
  },
}
```

### 3.2 Stop Reason 捕获时机

```typescript
// CCB Stop Reason 捕获

class StopReasonCapture {
  private lastStopReason: string | null = null

  // 问题：content_block_stop 时 stop_reason 可能还是 null
  // 解决：在 message_delta 时捕获真实的 stop_reason

  handleMessageDelta(delta: MessageDelta): void {
    // message_delta 中的 delta 包含 stop_reason
    // 这是真正的 stop_reason 值
    if (delta.stop_reason != null) {
      this.lastStopReason = delta.stop_reason
    }
  }

  // 在结果中返回
  getResult(): QueryResult {
    return {
      stop_reason: this.lastStopReason,
      // ...
    }
  }
}
```

### 3.3 Tool Use 检测

```typescript
// Tool Use 检测

class ToolUseDetector {
  // 注意：stop_reason === 'tool_use' 不总是可靠
  // CCB 使用内容块检测作为主要判断方式

  detectToolUse(assistantMessage: AssistantMessage): ToolUseBlock[] {
    const content = assistantMessage.message.content

    if (!Array.isArray(content)) {
      return []
    }

    return content.filter(
      (block): block is ToolUseBlock => block.type === 'tool_use'
    )
  }

  // 检测是否有工具调用
  hasToolUse(assistantMessage: AssistantMessage): boolean {
    return this.detectToolUse(assistantMessage).length > 0
  }
}
```

---

## 四、Streaming Tool Execution（10分钟）

### 4.1 流式工具执行的优势

```
┌─────────────────────────────────────────────────────┐
│  传统工具执行 vs 流式工具执行                            │
├─────────────────────────────────────────────────────┤
│                                                     │
│  传统执行：                                         │
│  等待完整响应 → 解析工具调用 → 批量执行 → 返回结果  │
│                                                     │
│  流式执行：                                         │
│  流式响应 → 边解析边执行 → 工具结果并行返回        │
│                                                     │
│  优势：                                            │
│  • 减少等待时间                                    │
│  • 工具执行与模型响应并行                          │
│  • 更快的用户体验                                   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 4.2 流式执行器实现

```typescript
// StreamingToolExecutor 实现

class StreamingToolExecutor {
  private tools: Tools
  private canUseTool: CanUseToolFn
  private toolUseContext: ToolUseContext

  // 待处理的工具调用
  private pendingTools: Map<string, ToolUseBlock> = new Map()
  // 正在执行的结果
  private completedResults: ToolResult[] = []

  constructor(
    tools: Tools,
    canUseTool: CanUseToolFn,
    toolUseContext: ToolUseContext
  ) {
    this.tools = tools
    this.canUseTool = canUseTool
    this.toolUseContext = toolUseContext
  }

  // 添加工具调用（边接收边执行）
  addTool(toolBlock: ToolUseBlock, assistantMessage: AssistantMessage): void {
    this.pendingTools.set(toolBlock.id, toolBlock)

    // 立即执行（不等待所有工具都收到）
    this.executeTool(toolBlock, assistantMessage)
  }

  // 获取已完成的结果
  getCompletedResults(): ToolResultWithMessage[] {
    return this.completedResults
  }

  // 丢弃所有结果（流式回退时调用）
  discard(): void {
    this.pendingTools.clear()
    this.completedResults = []
  }
}
```

---

## 五、异常处理与恢复（5分钟）

### 5.1 流式中断处理

```typescript
// 流式中断处理

class StreamInterruptionHandler {
  // 中断信号类型
  type AbortReason =
    | 'user_interrupt'  // 用户手动中断
    | 'timeout'         // 超时
    | 'error'          // 执行错误
    | 'submit_interrupt' // 提交中断

  // 中断处理流程
  async handleAbort(reason: AbortReason): Promise<void> {
    // 1. 停止模型调用
    abortController.abort()

    // 2. 处理进行中的工具
    if (streamingToolExecutor) {
      // 消耗剩余结果
      for await (const result of streamingToolExecutor.getRemainingResults()) {
        // 生成合成工具结果
        yield createSyntheticToolResult(result, 'Interrupted by user')
      }
    } else {
      // 传统模式：为空工具调用生成错误结果
      yield* yieldMissingToolResultBlocks(
        assistantMessages,
        'Interrupted by user'
      )
    }

    // 3. 生成中断消息
    yield createUserInterruptionMessage({
      toolUse: hasToolCalls,
    })
  }
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Stream Event 类型与处理          │
│ ✅ 消息生命周期管理              │
│ ✅ Stop Reason 捕获机制           │
│ ✅ 流式工具执行               │
│ ✅ 异常处理与恢复             │
└─────────────────────────────────────┘

Stream Event 处理流程：
┌─────────────────────────────────────┐
│  message_start → 重置状态        │
│  content_block_start → 新建块     │
│  content_block_delta → 增量追加   │
│  content_block_stop → 完成块      │
│  message_delta → 更新元数据       │
│  message_stop → 完成消息          │
└─────────────────────────────────────┘
```

---

*第X课完成*
