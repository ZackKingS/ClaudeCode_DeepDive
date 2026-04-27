# 第32-33课：从零构建 AI 编程助手

**课时长度**：约140分钟

### 一、项目规划（20分钟）

#### 1.1 功能范围定义

```
MVP 功能（必须实现）：
├── 基础 CLI 界面
├── 简单的查询循环
├── 3-5 个内置工具
├── 基本权限控制
└── 会话管理

扩展功能（按需实现）：
├── MCP 协议支持
├── 上下文压缩
├── 插件系统
└── 企业级功能
```

#### 1.2 技术选型

```typescript
// 技术栈选择

// 核心语言
TypeScript 5.x

// 运行时
Bun 1.x  // 推荐，快速启动

// 类型验证
Zod 3.x

// CLI 框架
commander.js 或 Bun 原生

// 测试
Vitest + Playwright

// LLM API
Anthropic SDK
```

---

### 二、项目结构设计（20分钟）

```typescript
// 项目结构
my-code-assistant/
├── src/
│   ├── cli.ts              # CLI 入口
│   ├── main.ts             # 主程序
│   ├── engine/             # 查询引擎
│   │   ├── QueryEngine.ts
│   │   └── context.ts
│   ├── tools/              # 工具系统
│   │   ├── Tool.ts         # Tool 接口
│   │   ├── registry.ts     # 工具注册
│   │   └── builtin/        # 内置工具
│   │       ├── BashTool.ts
│   │       ├── ReadTool.ts
│   │       └── WriteTool.ts
│   ├── ui/                 # 用户界面
│   │   └── repl.ts
│   └── types/              # 类型定义
├── tests/
├── package.json
└── tsconfig.json
```

---

### 三、核心模块实现（50分钟）

#### 3.1 Tool 接口

```typescript
// types/Tool.ts

import { z } from 'zod'

export interface ToolContext {
  cwd: string
  sessionId: string
}

export interface ToolResult<T = unknown> {
  success: boolean
  data?: T
  error?: string
}

export interface Tool<Input = unknown, Output = unknown> {
  name: string
  description: string
  inputSchema: z.ZodType<Input>

  call(
    args: Input,
    context: ToolContext
  ): Promise<ToolResult<Output>>

  isReadOnly?(): boolean
}

// 工具注册表
export class ToolRegistry {
  private tools = new Map<string, Tool>()

  register(tool: Tool): void {
    this.tools.set(tool.name, tool)
  }

  get(name: string): Tool | undefined {
    return this.tools.get(name)
  }

  list(): Tool[] {
    return Array.from(this.tools.values())
  }
}
```

#### 3.2 查询引擎

```typescript
// engine/QueryEngine.ts

export class QueryEngine {
  private tools: ToolRegistry
  private adapter: LLMAdapter

  constructor(tools: ToolRegistry, adapter: LLMAdapter) {
    this.tools = tools
    this.adapter = adapter
  }

  async query(message: string, context: ToolContext): Promise<QueryResult> {
    const messages: Message[] = [
      { type: 'user', content: message }
    ]

    // 调用模型
    const response = await this.adapter.generate({
      messages,
    })

    const assistantMessage = response.message
    messages.push(assistantMessage)

    // 处理工具调用
    if (hasToolCalls(assistantMessage)) {
      const toolResults = await this.executeTools(
        assistantMessage.toolCalls,
        context
      )
      messages.push(...toolResults)

      // 继续循环
      return this.query('', context, { messages })
    }

    return { messages }
  }

  private async executeTools(
    toolCalls: ToolCall[],
    context: ToolContext
  ): Promise<Message[]> {
    const results: Message[] = []

    for (const toolCall of toolCalls) {
      const tool = this.tools.get(toolCall.name)
      if (!tool) {
        results.push(createToolError(toolCall, `Unknown tool: ${toolCall.name}`))
        continue
      }

      const result = await tool.call(toolCall.args, context)
      results.push(createToolResult(toolCall, result))
    }

    return results
  }
}
```

---

### 四、快速原型（30分钟）

```typescript
// cli.ts - 快速原型

import { Command } from 'commander'
import { QueryEngine } from './engine/QueryEngine'
import { ToolRegistry } from './tools/registry'
import { BashTool } from './tools/builtin/BashTool'
import { ReadTool } from './tools/builtin/ReadTool'
import { AnthropicAdapter } from './adapters/AnthropicAdapter'

const program = new Command()

program
  .name('my-code-assistant')
  .description('A simple AI coding assistant')
  .version('1.0.0')

program
  .command('ask')
  .argument('<question>', 'The question to ask')
  .action(async (question) => {
    // 初始化
    const tools = new ToolRegistry()
    tools.register(new ReadTool())
    tools.register(new BashTool())

    const adapter = new AnthropicAdapter(process.env.ANTHROPIC_API_KEY!)
    const engine = new QueryEngine(tools, adapter)

    // 执行查询
    console.log('Thinking...')
    const result = await engine.query(question, {
      cwd: process.cwd(),
      sessionId: generateId(),
    })

    // 输出结果
    console.log('\n--- Response ---')
    console.log(result.messages.at(-1)?.content)
  })

program.parse()
```

---

### 五、交互体验优化（20分钟）

```typescript
// REPL 实现

import * as readline from 'readline'

export class REPL {
  private engine: QueryEngine
  private history: string[] = []

  constructor(engine: QueryEngine) {
    this.engine = engine
  }

  async start(): Promise<void> {
    const rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout,
      prompt: '> ',
    })

    rl.on('line', async (input) => {
      const trimmed = input.trim()
      if (!trimmed) {
        rl.prompt()
        return
      }

      this.history.push(trimmed)

      if (trimmed === 'exit') {
        rl.close()
        return
      }

      rl.prompt()
      process.stdout.write('Thinking...\n')

      try {
        const result = await this.engine.query(trimmed, this.getContext())
        this.printResult(result)
      } catch (error) {
        console.error('Error:', error)
      }

      rl.prompt()
    })
  }

  private printResult(result: QueryResult): void {
    const lastMessage = result.messages.at(-1)
    if (lastMessage?.type === 'assistant') {
      console.log('\n' + lastMessage.content + '\n')
    }
  }
}
```

---

### 六、本课小结

```
┌─────────────────────────────────────┐
│         第32-33课 关键概念            │
├─────────────────────────────────────┤
│ ✅ 项目规划与功能范围定义            │
│ ✅ 技术选型                        │
│ ✅ 项目结构设计                     │
│ ✅ Tool 接口与工具注册表            │
│ ✅ 查询引擎核心实现                 │
│ ✅ 快速原型开发                     │
│ ✅ REPL 交互体验优化                │
└─────────────────────────────────────┘
```
