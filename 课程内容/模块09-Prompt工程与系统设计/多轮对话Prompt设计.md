# 第31课：多轮对话的 Prompt 设计

**课时长度**：约50分钟

---

## 一、多轮对话的挑战（10分钟）

### 1.1 多轮对话 vs 单轮对话

```
┌─────────────────────────────────────────────────────┐
│  单轮对话 vs 多轮对话                                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  单轮对话：                                         │
│  输入 → 输出（一次性交互）                           │
│                                                     │
│  多轮对话：                                         │
│  输入1 → 输出1 → 输入2 → 输出2 → ... → 最终结果    │
│                                                     │
│  挑战：                                            │
│  • 上下文积累导致 Token 爆炸                       │
│  • 历史信息干扰当前任务                            │
│  • 状态一致性难以维护                            │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB 多轮对话的核心问题

```typescript
// CCB 多轮对话的核心问题

interface MultiTurnChallenges {
  // 问题1：上下文膨胀
  contextBloat: {
    symptom: 'Token 数量快速增长',
    cause: '每轮对话都携带完整历史',
    impact: '达到上下文窗口限制，性能下降',
  }

  // 问题2：历史干扰
  historyInterference: {
    symptom: 'AI 混淆不同任务',
    cause: '历史消息包含不相关信息',
    impact: '输出偏离当前任务',
  }

  // 问题3：状态丢失
  stateLoss: {
    symptom: '需要重新说明背景',
    cause: '关键信息在压缩中丢失',
    impact: '效率降低，体验变差',
  }
}
```

---

## 二、对话状态的保持与传递（15分钟）

### 2.1 状态类型分类

```typescript
// CCB 对话状态分类

interface ConversationState {
  // 1. 持久状态（整个会话有效）
  persistent: {
    projectContext: ProjectContext      // 项目信息
    userPreferences: UserPreferences  // 用户偏好
    permissionLevel: PermissionLevel    // 权限级别
  }

  // 2. 任务状态（当前任务有效）
  task: {
    currentTask: Task | null          // 当前任务
    taskHistory: Task[]               // 任务历史
    taskResults: Map<string, Result>   // 任务结果
  }

  // 3. 临时状态（单轮有效）
  ephemeral: {
    lastToolCalls: ToolCall[]         // 最近工具调用
    lastError: Error | null          // 最近错误
    userClarification: string | null    // 用户澄清
  }
}
```

### 2.2 状态传递策略

**【关键】不是所有状态都需要传递，要按需传递。**

```typescript
// CCB 状态传递策略

class StatePropagationManager {
  // 状态传递规则
  private propagationRules: PropagationRule[] = [
    {
      stateType: 'persistent',
      always: true,  // 始终传递
    },
    {
      stateType: 'task.currentTask',
      condition: (ctx) => ctx.hasActiveTask,  // 有任务时传递
    },
    {
      stateType: 'ephemeral',
      always: false,  // 不自动传递
    },
  ]

  // 获取需要传递的状态
  getStateForPropagation(context: Context): PropagatedState {
    const result: PropagatedState = {
      persistent: this.getPersistentState(),
    }

    // 任务状态按需传递
    if (context.hasActiveTask) {
      result.task = this.getTaskState()
    }

    // 临时状态需要显式请求
    if (context.requestsEphemeral) {
      result.ephemeral = this.getEphemeralState(context.ephemeralKeys)
    }

    return result
  }
}
```

### 2.3 状态压缩策略

```typescript
// 状态压缩示例

class StateCompressor {
  // 压缩历史消息
  compressHistory(messages: Message[], maxTokens: number): CompressedHistory {
    const originalTokens = this.countTokens(messages)

    // 1. 识别关键信息
    const keyInfo = this.extractKeyInfo(messages)

    // 2. 移除冗余信息
    const compressed = this.removeRedundant(messages)

    // 3. 生成摘要
    if (this.countTokens(compressed) > maxTokens) {
      return this.generateSummary(messages, keyInfo, maxTokens)
    }

    return {
      messages: compressed,
      summary: null,
      originalTokens,
      compressedTokens: this.countTokens(compressed),
    }
  }

  // 提取关键信息
  private extractKeyInfo(messages: Message[]): KeyInfo {
    return {
      decisions: messages
        .filter(m => m.type === 'decision')
        .map(m => m.content),

      fileChanges: messages
        .filter(m => m.type === 'tool_result' && m.toolName === 'Edit')
        .map(m => m.file),

      completedTasks: messages
        .filter(m => m.type === 'task_completed')
        .map(m => m.task),
    }
  }
}
```

---

## 三、思维链（Chain of Thought）应用（10分钟）

### 3.1 什么是思维链？

**思维链（CoT）让 AI 在回答前展示推理过程。**

```typescript
// 思维链示例

// ❌ 没有 CoT
User: 修复这个 bug
AI: 好的，我修复了这个 bug。  // 没有展示推理

// ✅ 有 CoT
User: 修复这个 bug
AI: 让我分析一下这个问题：

1. 首先，我需要理解这个 bug 的表现...
2. 然后，我查看相关代码...
3. 接着，我定位到问题原因...
4. 最后，我应用修复...

让我查看代码...
```

### 3.2 CCB 中的思维链策略

```typescript
// CCB 思维链 Prompt

const COT_PROMPT = `在执行复杂任务时，请遵循以下思维链：

## 分析阶段
1. 理解任务目标
2. 识别关键约束
3. 确定所需工具

## 计划阶段
1. 分解任务为步骤
2. 确定执行顺序
3. 预判可能问题

## 执行阶段
1. 按计划执行
2. 记录中间结果
3. 根据反馈调整

## 验证阶段
1. 检查结果正确性
2. 确保符合约束
3. 如有问题则回溯

请在回复中用 "让我思考一下..." 或 "First, I'll..." 等方式展示你的推理过程。`
```

### 3.3 思维链的触发条件

```typescript
// 思维链触发条件

class COTTrigger {
  private triggers = [
    {
      pattern: /修复.*bug/i,
      threshold: 0.9,
      example: '思考：定位 → 分析 → 修复 → 验证',
    },
    {
      pattern: /重构/i,
      threshold: 0.8,
      example: '思考：理解结构 → 制定计划 → 逐步重构 → 验证等价性',
    },
    {
      pattern: /分析.*架构/i,
      threshold: 0.85,
      example: '思考：识别组件 → 分析关系 → 评估设计 → 提出建议',
    },
  ]

  shouldTrigger(task: string): TriggerDecision {
    for (const trigger of this.triggers) {
      if (trigger.pattern.test(task)) {
        return {
          triggered: true,
          example: trigger.example,
          prompt: COT_PROMPT,
        }
      }
    }
    return { triggered: false }
  }
}
```

---

## 四、Few-shot 示例的选择策略（10分钟）

### 4.1 什么是 Few-shot？

**Few-shot 通过示例让 AI 理解期望的输出格式和行为。**

```typescript
// Few-shot 示例

const FEW_SHOT_EXAMPLE = {
  system: '你是一个代码审查助手。',

  examples: [
    {
      input: '审查这段代码：\n function add(a, b) { return a + b }',
      output: `代码审查：

## 问题
- 缺少参数类型注解
- 缺少返回类型注解

## 建议
- 添加 TypeScript 类型以提高可读性
- 考虑边界情况处理

## 代码质量
- 逻辑正确 ✓
- 可读性一般
`,
    },
  ],

  actualInput: '审查这段代码：\n function multiply(a, b) { return a * b }',
}
```

### 4.2 示例选择原则

**【关键】示例要具有代表性、差异性和简洁性。**

```typescript
// 示例选择策略

class ExampleSelector {
  // 1. 代表性：覆盖典型场景
  selectRepresentative(
    allExamples: Example[],
    count: number
  ): Example[] {
    const clusters = this.clusterByType(allExamples)
    const selected: Example[] = []

    for (const cluster of clusters) {
      if (selected.length >= count) break
      // 从每个簇中选择最中心的示例
      const center = this.findClusterCenter(cluster)
      selected.push(center)
    }

    return selected
  }

  // 2. 差异性：选择不同类型的示例
  selectDiverse(examples: Example[], count: number): Example[] {
    const selected: Example[] = []
    const remaining = [...examples]

    while (selected.length < count && remaining.length > 0) {
      // 选择与已选示例差异最大的
      const best = this.findMostDifferent(remaining, selected)
      selected.push(best)
      remaining.splice(remaining.indexOf(best), 1)
    }

    return selected
  }

  // 3. 简洁性：示例不要太长
  compressExamples(examples: Example[]): Example[] {
    return examples.map(ex => ({
      ...ex,
      // 截断长输出
      output: ex.output.length > 500
        ? ex.output.slice(0, 500) + '...'
        : ex.output,
    }))
  }
}
```

### 4.3 示例的动态注入

```typescript
// 动态示例注入

class DynamicExampleInjector {
  async injectExamples(
    task: string,
    context: Context
  ): Promise<Example[]> {
    // 1. 分析任务类型
    const taskType = this.classifyTask(task)

    // 2. 从历史中找相似任务
    const similarHistory = await this.findSimilarHistory(
      task,
      context.conversationHistory
    )

    // 3. 选择最佳示例
    const examples: Example[] = []

    // 优先使用历史示例
    if (similarHistory.length > 0) {
      examples.push(...similarHistory.slice(0, 2))
    }

    // 补充标准示例
    const standardExamples = this.getStandardExamples(taskType)
    examples.push(...standardExamples.slice(0, 3 - examples.length))

    return examples
  }
}
```

---

## 五、Prompt 模板的设计与复用（5分钟）

### 5.1 模板结构设计

```typescript
// CCB Prompt 模板结构

interface PromptTemplate {
  // 模板标识
  id: string
  name: string
  version: string

  // 模板内容
  template: string

  // 参数定义
  parameters: {
    name: string
    type: 'string' | 'number' | 'boolean' | 'object'
    required: boolean
    default?: unknown
  }[]

  // 元信息
  metadata: {
    author: string
    created: Date
    updated: Date
    tags: string[]
  }
}

// 模板示例
const TASK_DECOMPOSE_TEMPLATE: PromptTemplate = {
  id: 'task-decompose',
  name: '任务分解模板',
  version: '1.0.0',

  template: `请将以下任务分解为可执行的步骤：

任务：{{task}}

约束：
- 每个步骤必须是原子操作
- 步骤之间有明确的依赖关系
- 考虑错误处理和回滚方案

请按以下格式输出：

## 步骤列表
1. [步骤名称]: [具体操作]
2. ...

## 依赖关系
...

## 风险评估
...`,

  parameters: [
    { name: 'task', type: 'string', required: true },
  ],
}
```

### 5.2 模板组合策略

```typescript
// 模板组合

class TemplateComposer {
  // 基础模板
  private baseTemplate = '你是一个专业的编程助手。'

  // 角色扩展
  composeWithRole(role: string): string {
    return `${this.baseTemplate}

## 角色定义
${role}`
  }

  // 约束扩展
  composeWithConstraints(constraints: string[]): string {
    return `

## 约束条件
${constraints.map(c => `- ${c}`).join('\n')}`
  }

  // 上下文扩展
  composeWithContext(context: ContextInfo): string {
    return `

## 当前上下文
- 项目：${context.projectName}
- 语言：${context.language}
- 框架：${context.framework || '无'}`
  }

  // 组合使用
  compose(options: ComposeOptions): string {
    let prompt = this.baseTemplate

    if (options.role) {
      prompt += this.composeWithRole(options.role)
    }

    if (options.constraints) {
      prompt += this.composeWithConstraints(options.constraints)
    }

    if (options.context) {
      prompt += this.composeWithContext(options.context)
    }

    return prompt
  }
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第31课 关键概念               │
├─────────────────────────────────────┤
│ ✅ 多轮对话的核心挑战                │
│ ✅ 对话状态的分类与传递            │
│ ✅ 状态压缩策略                    │
│ ✅ 思维链（CoT）应用            │
│ ✅ Few-shot 示例选择策略         │
│ ✅ Prompt 模板设计与复用         │
└─────────────────────────────────────┘

多轮对话设计原则：
┌─────────────────────────────────────┐
│  1. 按需传递 > 全量传递           │
│  2. 状态压缩 > 状态累积          │
│  3. 思维链 > 直接回答            │
│  4. 精选示例 > 堆砌示例          │
│  5. 模板复用 > 重复编写          │
└─────────────────────────────────────┘
```

---

*第31课完成*

---

## 模块九总结

```
┌─────────────────────────────────────┐
│    模块九：Prompt 工程与系统设计      │
├─────────────────────────────────────┤
│                                     │
│  第29课：System Prompt 构建策略      │
│  ├── CLAUDE.md 最佳实践            │
│  ├── 角色定义与约束注入            │
│  └── 工具描述撰写技巧              │
│                                     │
│  第30课：Tool 描述优化             │
│  ├── 参数描述的层次化设计          │
│  ├── 示例与边界情况说明            │
│  └── Tool 描述的 A/B 测试         │
│                                     │
│  第31课：多轮对话的 Prompt 设计    │
│  ├── 对话状态保持与传递           │
│  ├── 思维链（CoT）应用           │
│  └── Few-shot 示例选择策略         │
│                                     │
└─────────────────────────────────────┘
```

*模块九完成*
