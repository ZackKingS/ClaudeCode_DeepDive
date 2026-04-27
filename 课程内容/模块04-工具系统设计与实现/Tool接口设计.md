# 第12课：Tool 接口设计

**课时长度**：约55分钟

## 一、Tool 接口概述（10分钟）

### 1.1 工具系统的设计目标

CCB 的工具系统是整个应用的核心能力之一。设计目标：

```
┌─────────────────────────────────────────────────────┐
│              工具系统设计目标                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 通用性：任何功能都可以封装为工具                 │
│  2. 类型安全：参数和返回值有完整类型检查              │
│  3. 可组合：工具可以组合使用                        │
│  4. 可扩展：支持内置工具和第三方工具                │
│  5. 可观测：工具执行有完整的日志和追踪              │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Tool 接口的核心地位

```
Tool 接口在架构中的位置：

┌─────────────────────────────────────────────────────┐
│                  QueryEngine                         │
│                      │                              │
│                      ▼                              │
│          ┌─────────────────────┐                   │
│          │   ToolOrchestration  │                   │
│          └──────────┬──────────┘                   │
│                     │                              │
│         ┌──────────┼──────────┐                   │
│         │          │          │                   │
│         ▼          ▼          ▼                   │
│    ┌────────┐ ┌────────┐ ┌────────┐             │
│    │BashTool│ │FileTool│ │MCPTool │             │
│    └────┬───┘ └────┬───┘ └────┬───┘             │
│         │          │          │                   │
│         └──────────┼──────────┘                   │
│                    ▼                               │
│              ┌─────────┐                           │
│              │Tool接口 │  ←── 核心抽象              │
│              └─────────┘                           │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 二、泛型 Tool 类型（15分钟）

### 2.1 Tool 接口定义

**【关键】CCB 使用泛型定义 Tool 接口**

```typescript
// src/tools/Tool.ts

import { z } from 'zod'

// 工具上下文
export interface ToolContext {
  cwd: string
  sessionId: string
  messages: Message[]
  env: Record<string, string>
}

// 工具进度回调
export type ProgressCallback<T> = (progress: T) => void

// 权限检查结果
export interface ToolPermission {
  granted: boolean
  reason?: string
  requiresUserConfirmation?: boolean
}

// 工具结果
export interface ToolResult<T = unknown> {
  success: boolean
  data?: T
  error?: string
}

// 工具接口定义
export interface Tool<Input = unknown, Output = unknown, Progress = unknown> {
  // ========== 标识信息 ==========
  readonly name: string
  readonly description: string

  // ========== Schema 定义 ==========
  readonly inputSchema: z.ZodType<Input>
  readonly outputSchema?: z.ZodType<Output>

  // ========== 核心执行 ==========
  call(
    args: Input,
    context: ToolContext,
    canUseTool: () => Promise<ToolPermission>,
    onProgress?: ProgressCallback<Progress>
  ): Promise<ToolResult<Output>>

  // ========== 能力声明 ==========
  isEnabled?(): boolean
  isConcurrencySafe?(input: Input): boolean
  isReadOnly?(input: Input): boolean

  // ========== 权限检查 ==========
  checkPermissions?(input: Input, context: ToolContext): Promise<ToolPermission>
  validateInput?(input: Input, context: ToolContext): Promise<ValidationResult>

  // ========== 渲染方法 ==========
  renderToolUseMessage?(input: Input, options: RenderOptions): React.ReactNode
  renderToolResultMessage?(content: Output, options: RenderOptions): React.ReactNode
}
```

### 2.2 泛型参数的意义

```typescript
// 泛型参数解释

// Input: 工具输入参数的类型
// Output: 工具输出结果的类型
// Progress: 进度回调的参数类型

// 示例：BashTool
interface BashTool extends Tool<BashInput, BashOutput, BashProgress> {
  name: 'Bash'
  description: 'Execute shell commands'

  inputSchema = z.object({
    command: z.string(),
    timeout: z.number().optional(),
    cwd: z.string().optional(),
  })

  // Input = { command: string; timeout?: number; cwd?: string }
  // Output = { stdout: string; stderr: string; exitCode: number }
  // Progress = { output: string; timestamp: number }
}

// 示例：ReadTool
interface ReadTool extends Tool<ReadInput, ReadOutput, never> {
  name: 'Read'
  description: 'Read file contents'

  inputSchema = z.object({
    path: z.string(),
    offset: z.number().optional(),
    limit: z.number().optional(),
  })

  // Progress 类型为 never，表示不支持进度回调
}
```

### 2.3 工具能力声明

```typescript
// 工具能力接口

// 1. 是否启用
isEnabled?(): boolean
// 示例：某些工具在特定环境下禁用
const bashTool = {
  isEnabled() {
    return process.platform !== 'browser'
  }
}

// 2. 是否并发安全
isConcurrencySafe?(input: Input): boolean
// 示例：读取文件是并发安全的
const readTool = {
  isConcurrencySafe() { return true }
}

// 示例：写入文件不是并发安全的
const writeTool = {
  isConcurrencySafe() { return false }
}

// 3. 是否只读
isReadOnly?(input: Input): boolean
// 示例：Read 是只读的
const readTool = {
  isReadOnly() { return true }
}
```

---

## 三、输入验证与 Schema（15分钟）

### 3.1 Zod Schema 的应用

**【关键】CCB 使用 Zod 进行类型安全的验证**

```typescript
import { z } from 'zod'

// 定义工具输入 Schema
const BashInputSchema = z.object({
  command: z.string()
    .min(1, 'Command cannot be empty')
    .describe('Shell command to execute'),

  timeout: z.number()
    .positive()
    .max(300000)  // 最大 5 分钟
    .optional()
    .describe('Timeout in milliseconds'),

  cwd: z.string()
    .optional()
    .describe('Working directory'),
})

// 从 Schema 提取类型
type BashInput = z.infer<typeof BashInputSchema>

// 使用
function validateInput(input: unknown): BashInput {
  return BashInputSchema.parse(input)
}

// 验证失败时
try {
  const validated = BashInputSchema.parse({ command: '' })
} catch (error) {
  if (error instanceof z.ZodError) {
    console.log(error.errors)
    // [{ path: ['command'], message: 'Command cannot be empty' }]
  }
}
```

### 3.2 自定义验证器

```typescript
// 自定义验证函数
const GrepInputSchema = z.object({
  pattern: z.string()
    .min(1)
    .refine(
      (val) => {
        // 验证是否为有效的正则表达式
        try {
          new RegExp(val)
          return true
        } catch {
          return false
        }
      },
      { message: 'Invalid regular expression' }
    ),

  path: z.string()
    .refine(
      (val) => !val.includes('..'),  // 禁止路径遍历
      { message: 'Path traversal not allowed' }
    ),

  caseSensitive: z.boolean().default(true),
  recursive: z.boolean().default(false),
})

// 异步验证
const WebFetchInputSchema = z.object({
  url: z.string()
    .url()
    .refine(async (url) => {
      // 验证 URL 可访问
      const response = await fetch(url, { method: 'HEAD' })
      return response.ok
    }, { message: 'URL is not accessible' }),
})
```

### 3.3 Schema 版本管理

```typescript
// Schema 版本管理
const ToolSchemas = {
  BashTool: {
    v1: z.object({ command: z.string() }),
    v2: z.object({
      command: z.string(),
      timeout: z.number().optional(),
    }),
    v3: z.object({
      command: z.string(),
      timeout: z.number().optional(),
      cwd: z.string().optional(),
    }),
  }
}

// 版本兼容性检查
function validateWithVersion(schema: z.ZodType, version: string) {
  const schemaVersion = getSchemaVersion(schema)
  if (version < schemaVersion) {
    throw new Error(`Schema version mismatch: expected ${schemaVersion}, got ${version}`)
  }
}
```

---

## 四、工具元数据体系（15分钟）

### 4.1 工具描述文档

```typescript
// 工具描述生成
export interface ToolMetadata {
  name: string
  description: string
  category: ToolCategory
  tags: string[]
  examples: ToolExample[]
  deprecation?: {
    deprecated: boolean
    alternative?: string
    version?: string
  }
}

interface ToolExample {
  input: unknown
  output: unknown
  description: string
}

// 示例
const bashToolMetadata: ToolMetadata = {
  name: 'Bash',
  description: 'Execute shell commands in the terminal. Use this for tasks like installing packages, running build commands, or interacting with the file system.',
  category: 'system',
  tags: ['shell', 'terminal', 'command', 'build'],

  examples: [
    {
      input: { command: 'ls -la' },
      output: { stdout: 'total 32\ndrwxr-xr-x  5 user staff  160 Jan 15 10:30 .', stderr: '', exitCode: 0 },
      description: 'List directory contents with details'
    },
    {
      input: { command: 'npm install', timeout: 120000 },
      output: { stdout: 'added 245 packages', stderr: '', exitCode: 0 },
      description: 'Install npm dependencies'
    }
  ],

  deprecation: undefined
}
```

### 4.2 工具分类

```typescript
// 工具分类体系
export type ToolCategory =
  | 'file'      // 文件操作
  | 'search'    // 搜索
  | 'git'       // Git 操作
  | 'system'    // 系统命令
  | 'network'   // 网络请求
  | 'agent'     // Agent 创建
  | 'custom'    // 自定义

// 分类展示
const TOOL_CATEGORIES: Record<ToolCategory, { label: string; icon: string }> = {
  file: { label: '文件', icon: '📄' },
  search: { label: '搜索', icon: '🔍' },
  git: { label: 'Git', icon: '🌿' },
  system: { label: '系统', icon: '⚙️' },
  network: { label: '网络', icon: '🌐' },
  agent: { label: 'Agent', icon: '🤖' },
  custom: { label: '自定义', icon: '🔧' },
}
```

### 4.3 性能指标

```typescript
// 工具性能指标
export interface ToolMetrics {
  name: string
  callCount: number
  successCount: number
  failureCount: number
  avgDuration: number
  lastCalled: number
}

// 指标收集
class ToolMetricsCollector {
  private metrics: Map<string, ToolMetrics> = new Map()

  recordCall(toolName: string, duration: number, success: boolean) {
    const existing = this.metrics.get(toolName) ?? {
      name: toolName,
      callCount: 0,
      successCount: 0,
      failureCount: 0,
      avgDuration: 0,
      lastCalled: 0,
    }

    existing.callCount++
    if (success) existing.successCount++
    else existing.failureCount++
    existing.avgDuration = (existing.avgDuration * (existing.callCount - 1) + duration) / existing.callCount
    existing.lastCalled = Date.now()

    this.metrics.set(toolName, existing)
  }

  getMetrics(toolName: string): ToolMetrics | undefined {
    return this.metrics.get(toolName)
  }
}
```

---

## 五、本课小结

```
┌─────────────────────────────────────┐
│           第12课 关键概念            │
├─────────────────────────────────────┤
│ ✅ Tool 接口设计理念                 │
│ ✅ 泛型 Tool<Input, Output, Progress>│
│ ✅ 工具能力声明                     │
│ ✅ Zod Schema 验证                  │
│ ✅ 工具元数据体系                   │
└─────────────────────────────────────┘

Tool 接口核心：
┌─────────────────────────────────────┐
│  name: string                       │
│  description: string                │
│  inputSchema: ZodType<Input>        │
│  call(): Promise<ToolResult>        │
│  isConcurrencySafe(): boolean       │
│  isReadOnly(): boolean              │
└─────────────────────────────────────┘
```
