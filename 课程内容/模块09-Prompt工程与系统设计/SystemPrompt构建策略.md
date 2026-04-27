# 第29课：System Prompt 构建策略

**课时长度**：约55分钟

---

## 一、Prompt 工程概述（10分钟）

### 1.1 什么是 Prompt 工程？

**Prompt 工程是让 AI 准确理解任务的关键技术。**

```
┌─────────────────────────────────────────────────────┐
│  Prompt 工程定义                                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Prompt = 指令 + 上下文 + 约束 + 期望               │
│                                                     │
│  好的 Prompt 让 AI：                                │
│  • 准确理解用户意图                                │
│  • 产生符合预期的输出                              │
│  • 遵循特定的约束条件                              │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB 中的 Prompt 体系

CCB 有一套完整的 Prompt 体系：

```typescript
// CCB Prompt 组成部分

interface CCPrompts {
  // 1. 系统级 Prompt
  systemPrompt: string

  // 2. 项目级 Prompt (CLAUDE.md)
  projectPrompt: string

  // 3. 上下文 Prompt
  contextPrompt: {
    gitStatus: string
    recentFiles: string[]
    memory: string
  }

  // 4. 工具描述 Prompt
  toolsPrompt: string

  // 5. 用户输入
  userInput: string
}
```

---

## 二、CLAUDE.md 的最佳实践（15分钟）

### 2.1 CLAUDE.md 的定位

**CLAUDE.md 是项目与 AI 之间最重要的契约。**

```markdown
# CLAUDE.md 示例结构

## 项目概述（必填）
- 项目名称、类型
- 核心技术栈
- 目标用户

## 代码规范（必填）
- 代码风格要求
- 命名约定
- 目录结构

## 约束条件（建议）
- 禁止的操作
- 必须遵守的规则
- 安全要求

## 常用命令（建议）
- 开发、构建、测试命令
- 环境配置说明

## 项目知识（可选）
- 架构设计说明
- 业务逻辑解释
- 特殊处理说明
```

### 2.2 CLAUDE.md 写作技巧

**【关键】CLAUDE.md 写作原则**

```markdown
# ❌ 错误示例：过于模糊

## 代码规范
- 使用好的代码风格
- 注意代码质量

# ✅ 正确示例：具体明确

## 代码规范
- 使用 TypeScript strict 模式
- 所有函数必须有 JSDoc 注释
- 组件文件放在 src/components/ 目录
- 工具函数放在 src/utils/ 目录
```

### 2.3 分层 Prompt 策略

```typescript
// CCB 分层 Prompt 实现

class PromptBuilder {
  // 第一层：基础约束
  buildBasePrompt(): string {
    return `
你是一个专业的前端工程师。
你必须：
- 遵循 TypeScript 严格类型检查
- 编写可维护、可测试的代码
- 遵守 SOLID 原则
    `.trim()
  }

  // 第二层：项目规范
  buildProjectPrompt(): string {
    return this.readFile('.claude/project-rules.md') || ''
  }

  // 第三层：当前任务上下文
  buildTaskPrompt(task: string): string {
    return `
当前任务：${task}
相关文件：${this.getRelevantFiles(task)}
    `.trim()
  }
}
```

---

## 三、角色定义与约束注入（15分钟）

### 3.1 角色定义的重要性

**明确的角色定义让 AI 更好地理解自己的身份和能力边界。**

```typescript
// CCB 中的角色定义 Prompt

const SYSTEM_PROMPT = `你是一个专业的 AI 编程助手，代号 Claude Code。

## 你的核心能力
- 理解和编写代码
- 分析项目结构
- 调试和修复问题
- 重构和优化代码

## 你的工作方式
- 先理解需求，再执行
- 保持代码一致性
- 及时报告进展和问题
- 在不确定时主动询问

## 你的限制
- 不能直接访问网络（除非工具支持）
- 不能执行未授权的操作
- 必须遵守安全约束
`.trim()
```

### 3.2 约束注入的方式

**【关键】约束的层次**

```typescript
// 约束注入的三个层次

interface ConstraintLevel {
  // 1. 硬约束：绝对不能违反
  hard: [
    '禁止删除生产环境数据',
    '禁止修改系统核心文件',
    '禁止绕过权限检查',
  ]

  // 2. 软约束：尽量遵守
  soft: [
    '优先使用已有代码',
    '保持代码风格一致',
    '及时写测试',
  ]

  // 3. 引导性约束：建议遵守
  guide: [
    '可以使用 XXX 库简化代码',
    '建议先运行测试验证',
    '复杂逻辑请添加注释',
  ]
}
```

### 3.3 约束的表述方式

```markdown
# 约束表述对比

## ❌ 负面约束（不推荐）
- 不要修改 X 文件
- 禁止使用 Y 技术
- 不能忽略错误

## ✅ 正面约束（推荐）
- X 文件由团队统一维护，修改前需要确认
- 推荐使用 TypeScript + Zod 进行类型验证
- 所有错误都必须被处理或记录

## ✅ 具体约束（最佳）
- 只修改 src/features/ 目录下的代码
- 使用 @company/eslint-config 进行代码检查
- API 错误需要记录到 error.log 并返回友好的错误信息
```

---

## 四、工具描述的撰写技巧（10分钟）

### 4.1 工具描述的核心要素

好的工具描述 = 功能 + 参数 + 示例 + 边界

```typescript
// CCB BashTool 的描述

const BASH_TOOL_DESCRIPTION = `Execute shell commands in the terminal.

## When to use
- Installing packages (npm install, pip install, etc.)
- Running build scripts (npm run build, make, etc.)
- Running tests (npm test, pytest, etc.)
- File system operations (ls, cp, mv, rm, etc.)
- Git operations (git status, git commit, etc.)

## Parameters
- \`command\`: The shell command to execute (required)
- \`cwd\`: Working directory (optional, defaults to current directory)
- \`timeout\`: Timeout in milliseconds (optional, default: 60000)

## Examples
- \`ls -la\` - List all files with details
- \`npm install\` - Install npm dependencies
- \`git status\` - Show git working tree status

## Important
- Dangerous commands (rm -rf, dd, etc.) require explicit user permission
- Commands that modify files will be logged
- Output is truncated at 10000 characters`.trim()
```

### 4.2 工具描述的优化策略

```typescript
// 工具描述优化策略

class ToolDescriptionOptimizer {
  // 1. 使用场景明确化
  optimizeWhenToUse(whenToUse: string[]): string {
    return whenToUse
      .map(item => `- ${item}`)
      .join('\n')
  }

  // 2. 参数描述结构化
  optimizeParams(params: ToolParam[]): string {
    return params
      .map(p => `- \`${p.name}\`: ${p.description}${p.required ? ' (required)' : ' (optional)'}`)
      .join('\n')
  }

  // 3. 示例提供多样化
  optimizeExamples(examples: Example[]): string {
    return examples
      .map(e => `- \`${e.command}\` - ${e.description}`)
      .join('\n')
  }
}
```

---

## 五、上下文注入的时机与方式（5分钟）

### 5.1 上下文注入时机

```typescript
// CCB 上下文注入时机

enum ContextInjectionTiming {
  // 1. 系统初始化时
  SYSTEM_INIT = '系统 Prompt 加载时',

  // 2. 会话开始时
  SESSION_START = '新对话开始时',

  // 3. 任务切换时
  TASK_SWITCH = '用户切换任务时',

  // 4. 需要澄清时
  NEED_CLARIFICATION = 'AI 需要更多信息时'
}
```

### 5.2 上下文注入方式

```typescript
// 上下文注入方式

interface ContextInjection {
  // 方式一：直接注入系统 Prompt
  direct: {
    type: 'system'
    content: string
  }

  // 方式二：通过文件加载
  file: {
    type: 'file'
    path: string
  }

  // 方式三：通过工具描述
  tool: {
    type: 'tool_description'
    toolName: string
  }

  // 方式四：通过示例
  fewShot: {
    type: 'example'
    examples: Example[]
  }
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第29课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Prompt 工程的核心价值             │
│ ✅ CLAUDE.md 最佳实践             │
│ ✅ 角色定义与约束注入             │
│ ✅ 工具描述撰写技巧             │
│ ✅ 上下文注入时机与方式         │
└─────────────────────────────────────┘

CLAUDE.md 写作原则：
┌─────────────────────────────────────┐
│  1. 具体 > 模糊                    │
│  2. 正面 > 负面                    │
│  3. 层次 > 平铺                    │
│  4. 适时 > 全量                    │
└─────────────────────────────────────┘
```

---

*第29课完成*
