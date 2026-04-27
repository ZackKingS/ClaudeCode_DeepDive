# 第X课：CCB Prompt 构建流程详解

**课时长度**：约55分钟

---

## 一、Prompt 构建概述（10分钟）

### 1.1 CCB Prompt 体系

**CCB 有一套完整的 Prompt 构建体系。**

```
┌─────────────────────────────────────────────────────┐
│  CCB Prompt 组成                                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. System Prompt（系统级指令）                       │
│     • Base Instructions                              │
│     • Tool Definitions                               │
│     • MCP Tool Definitions                          │
│     • Agent Definitions                             │
│                                                     │
│  2. Custom System Prompt（用户自定义）               │
│     • 替换默认 System Prompt                         │
│                                                     │
│  3. Memory Mechanics Prompt（记忆机制）              │
│     • Agent 模式下的记忆说明                        │
│                                                     │
│  4. Append System Prompt（追加指令）               │
│     • 追加到 Prompt 末尾                            │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Prompt 构建入口

```typescript
// Prompt 构建入口

export async function fetchSystemPromptParts({
  tools,
  mainLoopModel,
  additionalWorkingDirectories,
  mcpClients,
  customSystemPrompt,
}: FetchSystemPromptParams): Promise<{
  defaultSystemPrompt: string[]
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
}> {
  // 并行获取三部分
  const [defaultSystemPrompt, userContext, systemContext] = await Promise.all([
    // 如果有 customSystemPrompt，返回空数组
    customSystemPrompt !== undefined
      ? Promise.resolve([])
      : getSystemPrompt(tools, mainLoopModel, additionalWorkingDirectories, mcpClients),

    getUserContext(),
    customSystemPrompt !== undefined ? Promise.resolve({}) : getSystemContext(),
  ])

  return { defaultSystemPrompt, userContext, systemContext }
}
```

---

## 二、System Prompt 详解（15分钟）

### 2.1 System Prompt 组成

```typescript
// System Prompt 组成

interface SystemPromptParts {
  // 1. 基础指令
  baseInstructions: string

  // 2. 工具定义
  toolDefinitions: string

  // 3. MCP 工具定义
  mcpToolDefinitions: string

  // 4. Agent 定义
  agentDefinitions: string
}

// 获取完整 System Prompt
async function getSystemPrompt(
  tools: Tools,
  mainLoopModel: string,
  additionalWorkingDirectories: string[],
  mcpClients: MCPServerConnection[],
): Promise<string[]> {
  const parts: string[] = []

  // 1. 基础指令
  parts.push(await getBaseInstructions())

  // 2. 工具定义
  parts.push(...formatToolsForPrompt(tools))

  // 3. MCP 工具定义
  if (mcpClients.length > 0) {
    parts.push(await getMCPToolDefinitions(mcpClients))
  }

  // 4. Agent 定义
  parts.push(await getAgentDefinitions())

  return parts
}
```

### 2.2 工具定义格式

```typescript
// 工具定义格式

function formatToolsForPrompt(tools: Tools): string[] {
  return tools.map(tool => {
    // 工具名称
    const name = tool.name

    // 工具描述
    const description = tool.description

    // 输入模式
    const inputSchema = tool.inputSchema

    // 格式化为 prompt
    return formatToolDefinition({
      name,
      description,
      inputSchema,
    })
  })
}

// 工具定义模板
const TOOL_DEFINITION_TEMPLATE = `
## Tool: {name}

{description}

### Input Schema
\`\`\`json
{inputSchema}
\`\`\`
`.trim()
```

### 2.3 Agent 定义

```typescript
// Agent 定义

interface AgentDefinition {
  id: string
  name: string
  description: string
  systemPrompt: string
  tools: string[]
}

// 获取 Agent 定义
async function getAgentDefinitions(): Promise<string> {
  const agents = loadAgentsDir()

  return agents.map(agent => `
## Agent: ${agent.name}

${agent.description}

### System Prompt
${agent.systemPrompt}

### Available Tools
${agent.tools.join(', ')}
  `.trim()).join('\n\n')
}
```

---

## 三、Custom System Prompt（10分钟）

### 3.1 优先级处理

```typescript
// Custom System Prompt 优先级

class SystemPromptComposer {
  compose(options: {
    customSystemPrompt?: string
    defaultSystemPrompt?: string[]
    memoryMechanicsPrompt?: string
    appendSystemPrompt?: string
  }): SystemPrompt {
    const parts: string[] = []

    // 1. Custom System Prompt（最高优先级）
    if (options.customSystemPrompt !== undefined) {
      parts.push(options.customSystemPrompt)
    } else {
      // 2. Default System Prompt
      parts.push(...(options.defaultSystemPrompt || []))
    }

    // 3. Memory Mechanics Prompt（仅 Agent 模式）
    if (options.memoryMechanicsPrompt) {
      parts.push(options.memoryMechanicsPrompt)
    }

    // 4. Append System Prompt（追加到末尾）
    if (options.appendSystemPrompt) {
      parts.push(options.appendSystemPrompt)
    }

    return asSystemPrompt(parts)
  }
}
```

### 3.2 Memory Mechanics Prompt

```typescript
// Memory Mechanics Prompt 条件

function shouldLoadMemoryPrompt(
  customSystemPrompt: string | undefined,
): boolean {
  // 条件：customSystemPrompt 存在 + CLAUDE_COWWORK_MEMORY_PATH_OVERRIDE 设置
  return (
    customSystemPrompt !== undefined &&
    hasAutoMemPathOverride()
  )
}

// 加载 Memory Mechanics Prompt
async function loadMemoryPromptIfNeeded(
  customSystemPrompt: string | undefined,
): Promise<string | null> {
  if (!shouldLoadMemoryPrompt(customSystemPrompt)) {
    return null
  }

  return await loadMemoryPrompt()
}
```

---

## 四、Coordinator Mode 特殊处理（10分钟）

### 4.1 Coordinator Mode 简介

```typescript
// Coordinator Mode

const COORDINATOR_MODE = {
  feature: 'COORDINATOR_MODE',
  // 获取额外上下文
  getContext: 'getCoordinatorUserContext()',
}
```

### 4.2 Coordinator User Context

```typescript
// Coordinator User Context

function getCoordinatorUserContext(
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
): { [k: string]: string } {
  const context: { [k: string]: string } = {}

  // 1. Coworker Info
  context.coworker_info = getCoworkerInfo()

  // 2. Task Context
  context.task_context = getCurrentTaskContext()

  // 3. Permission Sync
  context.permission_sync = getPermissionSync()

  // 4. Scratchpad（如果启用）
  if (scratchpadDir) {
    context.scratchpad = readScratchpad(scratchpadDir)
  }

  return context
}
```

### 4.3 条件编译

```typescript
// 条件编译实现

// 使用 feature() 函数实现条件编译
const getCoordinatorUserContext: (
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
) => { [k: string]: string } = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js').getCoordinatorUserContext
  : () => ({})
```

---

## 五、Structured Output Enforcement（10分钟）

### 5.1 Structured Output 简介

```typescript
// Structured Output

interface StructuredOutputConfig {
  jsonSchema?: Record<string, unknown>
}

// 注册强制执行
function registerStructuredOutputEnforcement(
  setAppState: (f: (prev: AppState) => AppState) => void,
  sessionId: string,
): void {
  // 注册钩子函数
  registerHook({
    name: 'structured_output_enforcement',
    hook: (message) => {
      // 检查是否需要强制执行
      if (needsStructuredOutput(message, sessionId)) {
        return applyStructuredOutputConstraint(message)
      }
      return message
    },
  })
}
```

### 5.2 验证逻辑

```typescript
// Structured Output 验证

function validateStructuredOutput(
  output: unknown,
  schema: Record<string, unknown>,
): ValidationResult {
  try {
    const result = zodSchema.parse(output)
    return { valid: true, data: result }
  } catch (error) {
    return {
      valid: false,
      errors: extractZodErrors(error),
    }
  }
}

// 重试逻辑
const MAX_STRUCTURED_OUTPUT_RETRIES = 5

async function handleStructuredOutputRetry(
  attemptCount: number,
  validationResult: ValidationResult,
): Promise<void> {
  if (attemptCount >= MAX_STRUCTURED_OUTPUT_RETRIES) {
    // 返回错误
    yield {
      type: 'result',
      subtype: 'error_max_structured_output_retries',
      errors: ['Failed to provide valid structured output'],
    }
    return
  }

  // 注入修正提示
  const correctionMessage = `
    The previous response was not valid JSON matching the expected schema.
    Errors: ${validationResult.errors.join(', ')}

    Please provide a valid response in the correct format.
  `

  yield createUserMessage({ content: correctionMessage })
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Prompt 构建体系             │
│ ✅ System Prompt 组成           │
│ ✅ Custom Prompt 优先级        │
│ ✅ Coordinator Mode           │
│ ✅ Structured Output         │
└─────────────────────────────────────┘

Prompt 构建顺序：
┌─────────────────────────────────────┐
│  1. Custom → 替换默认           │
│  2. Memory Mechanics → Agent 模式 │
│  3. Append → 追加末尾          │
└─────────────────────────────────────┘
```

---

*第X课完成*
