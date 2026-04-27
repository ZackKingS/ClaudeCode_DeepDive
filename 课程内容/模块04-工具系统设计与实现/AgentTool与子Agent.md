# 第16课：AgentTool 与子 Agent

**课时长度**：约55分钟

## 一、Agent 的概念（10分钟）

```
┌─────────────────────────────────────────────────────┐
│  Tool vs Agent                                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Tool:                                             │
│  • 执行单一操作                                     │
│  • 同步返回结果                                     │
│  • 无自主决策能力                                   │
│                                                     │
│  Agent:                                            │
│  • 可以执行多个操作                                 │
│  • 可以做决策                                       │
│  • 有自己的上下文                                   │
│  • 循环执行直到完成                                │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 二、AgentTool 实现（15分钟）

```typescript
// packages/agent-tools/src/AgentTool.ts

export interface AgentToolInput {
  task: string
  maxIterations?: number
  tools?: Tool[]
  context?: Record<string, unknown>
}

export class AgentTool implements Tool<AgentToolInput, AgentOutput, AgentProgress> {
  name = 'Agent'
  description = 'Create a sub-agent to handle a specific task'

  readonly inputSchema = z.object({
    task: z.string().describe('Task description for the sub-agent'),
    maxIterations: z.number().min(1).max(100).default(10),
    tools: z.array(z.string()).optional().describe('Tools the agent can use'),
  })

  async call(
    args: AgentToolInput,
    context: ToolContext,
    canUseTool: () => Promise<ToolPermission>
  ): Promise<ToolResult<AgentOutput>> {

    // 创建子 Agent
    const agent = new Agent({
      task: args.task,
      maxIterations: args.maxIterations,
      availableTools: args.tools ?? getDefaultTools(),
      parentContext: context,
    })

    // 执行 Agent
    const result = await agent.run()

    return {
      success: true,
      data: {
        output: result.output,
        iterations: result.iterations,
        toolsUsed: result.toolsUsed,
      }
    }
  }
}
```

---

## 三、父子 Agent 通信（15分钟）

### 3.1 上下文共享策略

```typescript
// 父子 Agent 上下文管理

interface AgentContext {
  // 共享的信息
  shared: {
    projectRoot: string
    userInfo: UserInfo
    permissions: Permission[]
  }

  // 隔离的信息
  private: {
    localVariables: Map<string, unknown>
    conversationHistory: Message[]
  }
}

// 子 Agent 的上下文
function createSubAgentContext(
  parentContext: ToolContext,
  taskContext: TaskContext
): AgentContext {
  return {
    shared: {
      projectRoot: parentContext.cwd,
      userInfo: parentContext.userInfo,
      // 只继承部分权限
      permissions: filterPermissions(parentContext.permissions, 'read'),
    },
    private: {
      localVariables: new Map(),
      conversationHistory: [],
    }
  }
}
```

---

## 四、Fork 子 Agent（15分钟）

```
┌─────────────────────────────────────────────────────┐
│  Fork Agent 模式                                    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  主 Agent                                           │
│  ┌─────────────────────────────────────────────┐   │
│  │                                             │   │
│  │  Task A ──────┬──────► Agent A (fork)      │   │
│  │               │                             │   │
│  │               └──────► Agent B (fork)      │   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  特点：                                             │
│  • 多个 Agent 并行执行                              │
│  • 结果合并                                         │
│  • 用于探索不同方案                                 │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 五、本课小结

```
┌─────────────────────────────────────┐
│           第16课 关键概念            │
├─────────────────────────────────────┤
│ ✅ Tool vs Agent 区别               │
│ ✅ AgentTool 实现                   │
│ ✅ 父子 Agent 上下文通信           │
│ ✅ Fork Agent 模式                 │
└─────────────────────────────────────┘
```
