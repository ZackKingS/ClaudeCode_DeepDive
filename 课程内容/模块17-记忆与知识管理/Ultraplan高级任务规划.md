# 第71课：Ultraplan 高级任务规划

**课时长度**：约50分钟

---

## 一、Ultraplan 概述（10分钟）

### 1.1 什么是 Ultraplan？

**Ultraplan 是 Claude Code 的高级任务规划模式**，支持三种不同的规划策略，从简单的单 Agent 规划到复杂的多 Agent 协作评估。

```
┌─────────────────────────────────────────────────────┐
│          Ultraplan 三种规划模式                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. Simple Plan（简单规划）                        │
│     └─→ 单 Agent 生成完整计划                       │
│                                                     │
│  2. Visual Plan（可视化规划）                       │
│     └─→ 单 Agent + Web 界面交互                    │
│                                                     │
│  3. Multi-Agent（三 Agent + 评审）                  │
│     ├─→ Agent A: 生成计划                          │
│     ├─→ Agent B: 评审计划                          │
│     └─→ Agent A: 根据评审修订                      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Ultraplan 与普通规划的区别

| 维度 | 普通规划 | Ultraplan |
|------|---------|-----------|
| **复杂度** | 简单任务 | 复杂任务 |
| **交互性** | 无 | Web 界面交互 |
| **评审机制** | 无 | Agent 评审 |
| **执行流程** | 直接执行 | Plan → Edit → Execute |
| **适用场景** | 快速任务 | 大型重构、多模块变更 |

### 1.3 规划流程对比

```
普通规划流程:
┌─────────────────────────────────────────────────────┐
│                                                     │
│  用户输入 → 生成计划 → 直接执行                      │
│                                                     │
└─────────────────────────────────────────────────────┘

Ultraplan 流程:
┌─────────────────────────────────────────────────────┐
│                                                     │
│  用户输入                                            │
│     │                                               │
│     ▼                                               │
│  ┌─────────────────┐                               │
│  │ Ultraplan 服务   │                               │
│  └────────┬────────┘                               │
│           │                                          │
│           ▼                                          │
│  ┌─────────────────┐                               │
│  │ Web 界面展示    │                               │
│  │ Plan → Edit     │                               │
│  └────────┬────────┘                               │
│           │                                          │
│           ▼                                          │
│  用户确认 → 执行                                    │
│                                                     │
└─────────────────────────────────────────────────────┘

Multi-Agent 流程:
┌─────────────────────────────────────────────────────┐
│                                                     │
│  用户输入                                            │
│     │                                               │
│     ▼                                               │
│  ┌─────────────────┐                               │
│  │ Planner Agent    │  ← 生成初始计划               │
│  └────────┬────────┘                               │
│           │                                          │
│           ▼                                          │
│  ┌─────────────────┐                               │
│  │ Critique Agent  │  ← 评审计划                    │
│  └────────┬────────┘                               │
│           │                                          │
│           ▼                                          │
│  ┌─────────────────┐                               │
│  │ Planner Agent   │  ← 修订计划                   │
│  └────────┬────────┘                               │
│           │                                          │
│           ▼                                          │
│  用户确认 → 执行                                    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 二、规划 Prompt 管理（10分钟）

### 2.1 Prompt 模板定义

**【关键】ultraplan 模块管理三种规划模式的 Prompt 模板**

```typescript
// src/utils/ultraplan/prompt.ts

import simple_plan from './prompts/simple_plan.txt'
import visual_plan from './prompts/visual_plan.txt'
import three_subagents_with_critique from './prompts/three_subagents_with_critique.txt'

export type PromptIdentifier = keyof typeof PROMPTS

const DEFAULT_PROMPT_IDENTIFIER = 'simple_plan'

// 三种规划模式的 Prompt
const PROMPTS = {
  simple_plan,      // 简单规划
  visual_plan,      // 可视化规划
  three_subagents_with_critique,  // 多 Agent + 评审
}

/**
 * 获取 Prompt 标识符
 */
export function getPromptIdentifier(): PromptIdentifier {
  // 从 Feature Flag 获取配置
  const promptIdentifier = getFeatureValue_CACHED_MAY_BE_STALE(
    'tengu_ultraplan_prompt_identifier',
    DEFAULT_PROMPT_IDENTIFIER
  )

  return isValidPromptIdentifier(promptIdentifier)
    ? promptIdentifier
    : DEFAULT_PROMPT_IDENTIFIER
}

/**
 * 获取 Prompt 文本
 */
export function getPromptText(id: PromptIdentifier): string {
  return PROMPTS[id].trimEnd()
}

/**
 * 获取对话配置
 */
export function getDialogConfig(id?: PromptIdentifier) {
  return DIALOG_CONFIG[id ?? getPromptIdentifier()]
}
```

### 2.2 三种模式的对话配置

```typescript
// src/utils/ultraplan/prompt.ts

const DEFAULT_DIALOG = {
  timeEstimate: 'a few minutes',
  dialogBody: 'Interactive planning on the web where you can edit and leave targeted comments on Claude\'s plan.',
  dialogPipeline: 'Plan → Edit → Execute',
  usageBlurb: [
    'Remote plan mode with rich web editing experience.',
    'Runs in Claude Code on the web. When the plan is ready,',
    'you can execute it in the web session or send it back here.',
    'You can continue to work while the plan is generated remotely.',
  ],
}

export const DIALOG_CONFIG = {
  // 简单规划和可视化规划使用相同的配置
  simple_plan: DEFAULT_DIALOG,
  visual_plan: DEFAULT_DIALOG,

  // 多 Agent + 评审模式需要更长时间
  three_subagents_with_critique: {
    timeEstimate: '~10–30 min',  // 显著更长的预估时间
    dialogBody: 'Interactive planning on the web where you can edit and leave targeted comments on Claude\'s plan.',
    dialogPipeline: 'Scope → Critique → Edit → Execute',  // 不同的流程
    usageBlurb: [
      'Advanced multi-agent plan mode.',
      'Runs in Claude Code on the web. When the plan is ready,',
      'you can execute it in the web session or send it back here.',
      'You can continue to work while the plan is generated remotely.',
    ],
  },
}
```

### 2.3 Feature Flag 配置

```typescript
// 通过 GrowthBook Feature Flag 控制

const ULTRAPLAN_FLAGS = {
  // 启用 Ultraplan 功能
  tengu_ultraplan_enabled: {
    defaultValue: false,
    description: '启用 Ultraplan 高级规划',
  },

  // 选择使用的 Prompt 模式
  tengu_ultraplan_prompt_identifier: {
    defaultValue: 'simple_plan',
    description: 'Ultraplan Prompt 模式选择',
    variations: ['simple_plan', 'visual_plan', 'three_subagents_with_critique'],
  },

  // 多 Agent 模式开关
  tengu_ultraplan_multi_agent: {
    defaultValue: false,
    description: '启用多 Agent 评审模式',
  },
}
```

---

## 三、CCR Session 管理（10分钟）

### 3.1 CCR Session 概述

**CCR（Cross-Cloud Reinforcement）Session 用于管理规划会话的状态**

```typescript
// src/utils/ultraplan/ccrSession.ts

/**
 * CCR Session 管理
 */

export interface CCRSession {
  id: string
  mode: PromptIdentifier
  status: 'pending' | 'planning' | 'reviewing' | 'approved' | 'executing' | 'completed'
  createdAt: number
  updatedAt: number
  planContent?: string
  revisions: PlanRevision[]
  metadata: SessionMetadata
}

export interface PlanRevision {
  version: number
  content: string
  createdAt: number
  author: 'planner' | 'critic' | 'user'
  comments?: ReviewComment[]
}

export interface ReviewComment {
  id: string
  position: { start: number; end: number }
  content: string
  author: string
  resolved: boolean
}

/**
 * 创建新的规划会话
 */
export async function createCCRSession(
  mode: PromptIdentifier,
  task: string
): Promise<CCRSession> {
  const session: CCRSession = {
    id: generateSessionId(),
    mode,
    status: 'pending',
    createdAt: Date.now(),
    updatedAt: Date.now(),
    revisions: [],
    metadata: {
      task,
      estimatedDuration: getEstimatedDuration(mode),
      agentCount: getAgentCount(mode),
    },
  }

  await saveSession(session)
  return session
}

/**
 * 更新会话状态
 */
export async function updateSessionStatus(
  sessionId: string,
  status: CCRSession['status']
): Promise<void> {
  const session = await loadSession(sessionId)
  session.status = status
  session.updatedAt = Date.now()
  await saveSession(session)
}
```

### 3.2 会话持久化

```typescript
// 会话存储管理

const SESSION_STORAGE = {
  // 本地存储
  local: {
    path: '.claude/sessions/',
    format: 'json',
  },

  // 远程存储（用于 Web 界面）
  remote: {
    endpoint: '/api/sessions',
    sync: true,
  },
}

/**
 * 保存会话到存储
 */
async function saveSession(session: CCRSession): Promise<void> {
  const path = getSessionPath(session.id)

  // 本地保存
  await writeFile(path, JSON.stringify(session))

  // 同步到远程（如果配置了）
  if (SESSION_STORAGE.remote.sync) {
    await syncToRemote(session)
  }
}

/**
 * 加载会话
 */
async function loadSession(sessionId: string): Promise<CCRSession> {
  const path = getSessionPath(sessionId)
  const content = await readFile(path)
  return JSON.parse(content)
}
```

### 3.3 关键词提取

```typescript
// src/utils/ultraplan/keyword.ts

/**
 * 从用户输入中提取关键词
 */

export interface ExtractedKeywords {
  action: string[]      // 动作：create, update, delete, refactor...
  target: string[]       // 目标：file, function, module, api...
  scope: string[]       // 范围：backend, frontend, database...
  tech: string[]        // 技术栈：typescript, react, postgres...
}

/**
 * 提取关键词
 */
export function extractKeywords(input: string): ExtractedKeywords {
  const normalized = input.toLowerCase()

  return {
    action: extractActions(normalized),
    target: extractTargets(normalized),
    scope: extractScopes(normalized),
    tech: extractTechStack(normalized),
  }
}

// 预定义的关键词列表
const KEYWORD_PATTERNS = {
  action: ['create', 'update', 'delete', 'refactor', 'fix', 'optimize', 'migrate', 'implement'],
  target: ['file', 'function', 'class', 'module', 'api', 'component', 'service', 'database'],
  scope: ['backend', 'frontend', 'fullstack', 'infrastructure', 'security', 'performance'],
  tech: ['typescript', 'javascript', 'react', 'node', 'python', 'postgres', 'mongodb', 'docker'],
}
```

---

## 四、Web 端交互式规划（10分钟）

### 4.1 Web 规划界面架构

```
┌─────────────────────────────────────────────────────┐
│          Ultraplan Web 交互架构                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌──────────────┐    WebSocket    ┌──────────────┐ │
│  │ Claude Code  │◄──────────────►│ Web Interface │ │
│  │  (CLI)       │                │              │ │
│  └──────┬───────┘                └──────┬───────┘ │
│         │                               │          │
│         │  ┌─────────────────────────┐   │          │
│         │  │    CCR Session        │   │          │
│         │  │  (规划会话管理)        │   │          │
│         │  └─────────────────────────┘   │          │
│         │                               │          │
│         │  ┌─────────────────────────┐   │          │
│         │  │    Plan Storage        │   │          │
│         │  │  (计划存储与同步)       │   │          │
│         │  └─────────────────────────┘   │          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 4.2 规划命令处理

```typescript
// src/commands/ultraplan.tsx

/**
 * Ultraplan 命令入口
 */

export const ultraplanCommand = {
  name: 'plan',
  aliases: ['p'],
  description: '启动高级任务规划模式',

  async execute(args: string[], context: CommandContext) {
    // 1. 解析参数
    const options = parsePlanOptions(args)

    // 2. 确定规划模式
    const mode = options.mode ?? getPromptIdentifier()

    // 3. 创建规划会话
    const session = await createCCRSession(mode, context.task)

    // 4. 启动规划流程
    if (options.web) {
      // 启动 Web 界面交互
      await startWebPlanning(session, options)
    } else {
      // 终端内规划
      await startTerminalPlanning(session, options)
    }
  },
}

/**
 * 启动 Web 规划
 */
async function startWebPlanning(
  session: CCRSession,
  options: PlanOptions
): Promise<void> {
  // 1. 打开 Web 界面
  const webUrl = await openPlanningWebUI(session)

  // 2. 在 CLI 中等待结果
  console.log(`Planning session opened at: ${webUrl}`)
  console.log('You can continue working here while the plan is generated.')

  // 3. 监听会话状态变化
  session.on('statusChange', async (status) => {
    if (status === 'approved') {
      // 用户批准了计划，开始执行
      await executeApprovedPlan(session)
    }
  })
}
```

### 4.3 实时更新机制

```typescript
// Web 界面实时更新

export function usePlanningSession(sessionId: string) {
  const [session, setSession] = useState<CCRSession | null>(null)
  const [plan, setPlan] = useState<string>('')
  const [comments, setComments] = useState<ReviewComment[]>([])

  // WebSocket 连接
  useEffect(() => {
    const ws = new WebSocket(`wss://api.claude.ai/sessions/${sessionId}`)

    ws.onmessage = (event) => {
      const update = JSON.parse(event.data)

      switch (update.type) {
        case 'plan_progress':
          setPlan(prev => prev + update.content)
          break
        case 'plan_complete':
          setSession(prev => ({ ...prev, status: 'reviewing' }))
          break
        case 'comment_added':
          setComments(prev => [...prev, update.comment])
          break
      }
    }

    return () => ws.close()
  }, [sessionId])

  // 用户操作
  const addComment = async (comment: ReviewComment) => {
    await api.post(`/sessions/${sessionId}/comments`, comment)
  }

  const approvePlan = async () => {
    await api.post(`/sessions/${sessionId}/approve`)
  }

  return { session, plan, comments, addComment, approvePlan }
}
```

---

## 五、规划结果的执行（10分钟）

### 5.1 执行流程

```
┌─────────────────────────────────────────────────────┐
│          Ultraplan 执行流程                          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 计划批准                                        │
│     └─→ 用户点击 "Execute" 或发送回 CLI             │
│                                                     │
│  2. 计划解析                                        │
│     └─→ 将计划转换为可执行步骤                      │
│                                                     │
│  3. 步骤确认                                        │
│     └─→ 逐步骤确认执行                              │
│                                                     │
│  4. 执行监控                                        │
│     └─→ 监控执行进度，处理异常                       │
│                                                     │
│  5. 结果汇总                                        │
│     └─→ 报告执行结果                                │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 5.2 计划解析

```typescript
// 解析计划为可执行步骤

interface PlanStep {
  id: string
  description: string
  type: 'create' | 'update' | 'delete' | 'command' | 'review'
  target?: string
  command?: string
  order: number
  dependencies: string[]  // 依赖的其他步骤
  status: 'pending' | 'in_progress' | 'completed' | 'failed'
}

/**
 * 解析计划文本
 */
export function parsePlan(planText: string): PlanStep[] {
  const steps: PlanStep[] = []

  // 1. 按行解析
  const lines = planText.split('\n')

  for (const line of lines) {
    const parsed = parseStepLine(line)
    if (parsed) {
      steps.push(parsed)
    }
  }

  // 2. 分析依赖关系
  const withDeps = analyzeDependencies(steps)

  // 3. 拓扑排序
  return topologicalSort(withDeps)
}

/**
 * 解析单个步骤行
 */
function parseStepLine(line: string): PlanStep | null {
  // 支持的格式:
  // 1. [x] Create file.ts
  // 2. **Update** `src/api.ts`
  // 3. Run: `npm install`

  const patterns = [
    {
      regex: /^\s*\[.\]\s*Create\s+(.+)/i,
      type: 'create',
    },
    {
      regex: /^\s*\[.\]\s*Update\s+(.+)/i,
      type: 'update',
    },
    {
      regex: /^\s*\[.\]\s*Delete\s+(.+)/i,
      type: 'delete',
    },
    {
      regex: /^\s*Run:\s*`(.+)`/i,
      type: 'command',
    },
  ]

  for (const { regex, type } of patterns) {
    const match = line.match(regex)
    if (match) {
      return {
        id: generateStepId(),
        description: line.trim(),
        type,
        target: match[1],
        command: type === 'command' ? match[1] : undefined,
        order: 0,
        dependencies: [],
        status: 'pending',
      }
    }
  }

  return null
}
```

### 5.3 执行与回滚

```typescript
// 执行计划步骤

export class PlanExecutor {
  private completedSteps: PlanStep[] = []
  private backups: Map<string, string> = new Map()

  /**
   * 执行单个步骤
   */
  async executeStep(step: PlanStep): Promise<void> {
    try {
      // 1. 创建备份（如果是修改操作）
      if (step.type === 'update' && step.target) {
        await this.createBackup(step.target)
      }

      // 2. 执行操作
      switch (step.type) {
        case 'create':
          await this.executeCreate(step)
          break
        case 'update':
          await this.executeUpdate(step)
          break
        case 'delete':
          await this.executeDelete(step)
          break
        case 'command':
          await this.executeCommand(step)
          break
      }

      // 3. 标记完成
      step.status = 'completed'
      this.completedSteps.push(step)

    } catch (error) {
      step.status = 'failed'
      throw error
    }
  }

  /**
   * 回滚计划
   */
  async rollback(): Promise<void> {
    console.log('Starting rollback...')

    // 逆序回滚已完成的步骤
    for (const step of this.completedSteps.reverse()) {
      try {
        if (step.type === 'create') {
          // 删除创建的内容
          if (step.target) {
            await fs.remove(step.target)
          }
        } else if (step.type === 'update') {
          // 恢复备份
          if (step.target) {
            const backup = this.backups.get(step.target)
            if (backup) {
              await fs.writeFile(step.target, backup)
            }
          }
        }
        console.log(`Rolled back: ${step.description}`)
      } catch (error) {
        console.error(`Failed to rollback step: ${step.description}`, error)
      }
    }

    this.completedSteps = []
    this.backups.clear()
  }
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────────────────────┐
│            第71课 关键概念                           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ✅ Ultraplan 三种模式                              │
│     - simple_plan: 单 Agent 简单规划                 │
│     - visual_plan: Web 界面交互规划                 │
│     - three_subagents_with_critique: 多 Agent 评审  │
│                                                     │
│  ✅ Prompt 管理                                     │
│     - getPromptIdentifier()                        │
│     - DIALOG_CONFIG 配置                           │
│     - Feature Flag: tengu_ultraplan_*              │
│                                                     │
│  ✅ CCR Session 管理                                │
│     - createCCRSession()                          │
│     - 会话状态流转                                  │
│     - 修订历史追踪                                 │
│                                                     │
│  ✅ Web 交互                                       │
│     - WebSocket 实时更新                           │
│     - 评论和标注功能                               │
│     - 计划审批流程                                 │
│                                                     │
│  ✅ 执行与回滚                                     │
│     - 计划解析为可执行步骤                        │
│     - 依赖分析和拓扑排序                          │
│     - 备份和回滚机制                              │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 参考资源

- **源码文件**: `src/utils/ultraplan/`, `src/commands/ultraplan.tsx`
- **相关课时**: 第69课 MEMORY.md 与长期记忆系统、第70课 团队记忆同步
