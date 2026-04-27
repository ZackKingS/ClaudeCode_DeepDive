# 第30课：Tool 描述优化

**课时长度**：约55分钟

---

## 一、Tool 描述的重要性（10分钟）

### 1.1 为什么 Tool 描述如此关键？

**Tool 描述是 AI 理解"能做什么"的核心依据。**

```
┌─────────────────────────────────────────────────────┐
│  Tool 描述决定 AI 行为                              │
├─────────────────────────────────────────────────────┤
│                                                     │
│  好的描述 → AI 准确选择工具 → 任务完成              │
│                                                     │
│  差的描述 → AI 误用工具 → 错误结果                  │
│                                                     │
│  无描述 → AI 不知道工具存在 → 能力浪费              │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB 中的 Tool 描述体系

```typescript
// CCB Tool 描述结构

interface ToolDescription {
  // 核心信息
  name: string           // 工具名称
  description: string    // 工具描述

  // 参数信息
  inputSchema: {
    type: 'object'
    properties: Record<string, ParameterSchema>
    required?: string[]
  }

  // 元信息
  examples?: Example[]           // 使用示例
  tags?: string[]                 // 标签分类
  deprecation?: DeprecationInfo   // 废弃信息
}
```

---

## 二、输入参数的描述艺术（15分钟）

### 2.1 参数描述的核心要素

**【关键】每个参数都需要清晰的描述。**

```typescript
// CCB FileEditTool 的参数描述

const FILE_EDIT_SCHEMA = {
  type: 'object',
  properties: {
    file_path: {
      type: 'string',
      description: `Absolute path to the file to edit.

        Must be an absolute path, not relative.
        Example: /home/user/project/src/index.ts`,
      pattern: '^/',
    },

    old_string: {
      type: 'string',
      description: `The string to replace.

        Must match the content in the file exactly, including all whitespace.
        The first match will be used.
        For multi-line edits, include the surrounding context.`,
    },

    new_string: {
      type: 'string',
      description: `The replacement content.

        Can span multiple lines.
        Keep indentation consistent with surrounding code.
        Empty string will delete the old_string.`,
    },

    view_range: {
      type: '[number, number]',
      description: `Optional line range to search within.
        Format: [startLine, endLine]
        If not specified, searches the entire file.
        Useful for files with multiple similar occurrences.`,
    },
  },
  required: ['file_path', 'old_string', 'new_string'],
}
```

### 2.2 参数描述的层次化

```typescript
// 参数描述的三个层次

interface ParameterDescriptionLevels {
  // 基础层：类型和名称
  basic: {
    name: string
    type: string
  }

  // 标准层：添加语义说明
  standard: {
    name: string
    type: string
    description: string  // 简洁的说明
  }

  // 完整层：包含示例和边界
  complete: {
    name: string
    type: string
    description: string      // 详细说明
    examples: string[]       // 使用示例
    constraints: string[]    // 约束条件
    relatedParams?: string[] // 相关参数
  }
}
```

### 2.3 常见参数描述错误

```typescript
// ❌ 错误示例

const BAD_EXAMPLES = [
  {
    param: 'command',
    description: 'command to run',  // 太模糊
  },
  {
    param: 'path',
    description: 'file path',  // 缺少格式说明
  },
  {
    param: 'timeout',
    description: 'timeout',  // 缺少单位和范围
  },
]

// ✅ 正确示例

const GOOD_EXAMPLES = [
  {
    param: 'command',
    description: `Shell command to execute.
        - Can be any valid shell command
        - Output is captured and returned
        - stderr is included in the response`,
  },
  {
    param: 'path',
    description: `File or directory path.
        - Use absolute paths for files outside the project
        - Relative paths are resolved from the current working directory
        - Supports glob patterns for directories (e.g., "src/**/*.ts")`,
  },
  {
    param: 'timeout',
    description: `Timeout in milliseconds.
        - Default: 60000 (1 minute)
        - Maximum: 300000 (5 minutes)
        - 0 means no timeout`,
  },
]
```

---

## 三、示例与边界情况说明（15分钟）

### 3.1 示例的重要性

**好的示例胜过千言万语。**

```typescript
// CCB Tool 示例结构

interface ToolExample {
  // 输入示例
  input: {
    [param: string]: unknown
  }

  // 期望输出
  output?: unknown

  // 示例说明
  description: string

  // 使用场景
  scenario?: string
}

// 示例集合

const TOOL_EXAMPLES = [
  {
    input: { command: 'ls -la' },
    output: { stdout: '...', stderr: '', exitCode: 0 },
    description: 'List all files with details',
    scenario: 'View project structure',
  },
  {
    input: { command: 'npm install', cwd: '/project' },
    description: 'Install dependencies',
    scenario: 'Setup project',
  },
  {
    input: { command: 'git status' },
    description: 'Check git status',
    scenario: 'Before making changes',
  },
]
```

### 3.2 边界情况说明

```typescript
// 边界情况说明

const BOUNDARY_CASES = `
## Boundary Cases

### File Operations
- Empty file: Returns empty string, not error
- Binary file: Returns "[binary content]"
- Very large file (>1MB): Only first 10000 chars returned

### Permissions
- No read permission: Returns error message
- No write permission: Returns error before attempting

### Path Handling
- Non-existent path: Returns error
- Relative path: Resolved from cwd
- Symbolic link: Follows to target

### Character Encoding
- UTF-8: Full support
- Other encodings: May show garbled text
`.trim()
```

### 3.3 错误提示设计

```typescript
// 错误提示设计

const ERROR_MESSAGES = {
  // 路径错误
  PATH_NOT_FOUND: `File not found: {path}
    - Check if the file exists
    - Use absolute paths for files outside the project`,

  PATH_INVALID: `Invalid path: {path}
    - Path must be absolute (start with /)
    - Avoid special characters`,

  // 权限错误
  PERMISSION_DENIED: `Permission denied: {path}
    - Check file permissions
    - Contact owner if needed`,

  // 执行错误
  COMMAND_FAILED: `Command failed with exit code {code}
    - Check the error message in stderr
    - Verify the command is installed`,

  // 超时错误
  TIMEOUT: `Command timed out after {timeout}ms
    - Try with longer timeout
    - Check if the command is hanging`,
}

// 错误提示模板
function formatError(template: string, params: Record<string, unknown>): string {
  let result = template
  for (const [key, value] of Object.entries(params)) {
    result = result.replace(`{${key}}`, String(value))
  }
  return result
}
```

---

## 四、错误提示的引导设计（10分钟）

### 4.1 引导性错误提示

**【关键】错误提示不仅是说明问题，还要引导解决。**

```typescript
// 引导性错误提示

const GUIDANCE_ERRORS = {
  // ❌ 只是说明问题
  bad: 'Error: File not found',

  // ✅ 说明问题 + 引导解决
  good: `Error: File not found: /path/to/file

  Possible causes:
  1. File doesn't exist - run 'ls' to check
  2. Typo in filename - verify the path
  3. Wrong directory - check current path with 'pwd'

  To create the file, use Write tool.`,
}

// 错误提示模板
const ERROR_TEMPLATE = `Error: {error_type}

What happened: {what_happened}

Possible causes:
{causes}

What to try:
{try_steps}

Need help? Run '/help' for general assistance.`
```

### 4.2 错误分类与处理

```typescript
// CCB 错误分类

enum ErrorCategory {
  VALIDATION = 'validation',      // 参数验证错误
  PERMISSION = 'permission',      // 权限错误
  EXECUTION = 'execution',        // 执行错误
  RESOURCE = 'resource',          // 资源错误
  NETWORK = 'network',           // 网络错误
  TIMEOUT = 'timeout',           // 超时错误
}

interface ClassifiedError {
  category: ErrorCategory
  message: string
  suggestion: string
  severity: 'error' | 'warning' | 'info'
}

// 错误处理
function classifyAndHandle(error: unknown): ClassifiedError {
  if (error instanceof ValidationError) {
    return {
      category: ErrorCategory.VALIDATION,
      message: `Invalid parameter: ${error.field}`,
      suggestion: `Check the parameter format. See tool description for valid formats.`,
      severity: 'error',
    }
  }

  if (error instanceof PermissionError) {
    return {
      category: ErrorCategory.PERMISSION,
      message: `Permission denied: ${error.path}`,
      suggestion: `Check file permissions or run with appropriate access.`,
      severity: 'error',
    }
  }

  // ... more cases
}
```

---

## 五、Tool 描述的 A/B 测试策略（5分钟）

### 5.1 为什么需要 A/B 测试？

```typescript
// A/B 测试场景

const AB_TEST_SCENARIOS = `
┌─────────────────────────────────────────────────────┐
│  Tool 描述 A/B 测试                                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  目标：找到让 AI 更好选择工具的描述方式              │
│                                                     │
│  变量：                                            │
│  • 描述长度（简短 vs 详细）                        │
│  • 示例数量（0 vs 3 vs 5）                        │
│  • 术语选择（专业 vs 通俗）                        │
│  • 结构顺序（功能 vs 示例 vs 限制）                 │
│                                                     │
│  指标：                                            │
│  • 工具选择准确率                                  │
│  • 参数填写正确率                                  │
│  • 任务完成率                                      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 5.2 测试实现

```typescript
// Tool 描述 A/B 测试

class ToolDescriptionABTest {
  private variants: Map<string, ToolDescriptionVariant>

  async runTest(
    testCases: TestCase[],
    metrics: Metrics[]
  ): Promise<TestResult> {
    const results: VariantResult[] = []

    for (const [variantId, variant] of this.variants) {
      const variantMetrics = await this.evaluateVariant(
        variant,
        testCases
      )

      results.push({
        variantId,
        metrics: variantMetrics,
        score: this.calculateScore(variantMetrics, metrics),
      })
    }

    return this.analyzeResults(results)
  }

  // 评估单个变体
  private async evaluateVariant(
    variant: ToolDescriptionVariant,
    testCases: TestCase[]
  ): Promise<Metrics> {
    let correctChoices = 0
    let correctParams = 0
    let completed = 0

    for (const testCase of testCases) {
      const result = await this.simulateToolUse(variant, testCase)

      if (result.toolSelected === testCase.expectedTool) {
        correctChoices++
      }

      if (result.paramsCorrect) {
        correctParams++
      }

      if (result.completed) {
        completed++
      }
    }

    return {
      toolAccuracy: correctChoices / testCases.length,
      paramAccuracy: correctParams / testCases.length,
      completionRate: completed / testCases.length,
    }
  }
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第30课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Tool 描述的核心要素              │
│ ✅ 参数描述的层次化设计            │
│ ✅ 示例与边界情况说明              │
│ ✅ 引导性错误提示设计             │
│ ✅ Tool 描述的 A/B 测试           │
└─────────────────────────────────────┘

Tool 描述优化原则：
┌─────────────────────────────────────┐
│  1. 具体 > 模糊                    │
│  2. 层次 > 平铺                    │
│  3. 示例 > 说明                    │
│  4. 引导 > 告知                   │
│  5. 测试 > 猜测                    │
└─────────────────────────────────────┘
```

---

*第30课完成*
