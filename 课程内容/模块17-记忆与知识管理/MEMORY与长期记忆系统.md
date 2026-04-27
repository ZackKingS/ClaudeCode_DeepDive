# 第69课：MEMORY.md 与长期记忆系统

**课时长度**：约50分钟

---

## 一、MEMORY.md 概述（10分钟）

### 1.1 什么是 MEMORY.md？

**MEMORY.md 是 Claude Code 的长期记忆文件**，用于存储项目的关键信息，让 AI 能够在后续会话中保持对项目的理解。

```
┌─────────────────────────────────────────────────────┐
│          MEMORY.md 在项目中的位置                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  project/                                           │
│  ├── .claude/                                      │
│  │   ├── commands/          ← 自定义命令            │
│  │   ├── settings.json      ← 项目设置              │
│  │   └── permissions.json   ← 权限规则              │
│  ├── MEMORY.md              ← 长期记忆文件 ★        │
│  ├── CLAUDE.md              ← 上下文指示            │
│  └── src/                                          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 MEMORY.md vs CLAUDE.md

| 维度 | MEMORY.md | CLAUDE.md |
|------|-----------|-----------|
| **用途** | 长期记忆，跨会话保留 | 上下文指示，当前会话使用 |
| **内容** | 项目知识、决策历史 | 编码规范、任务指引 |
| **更新** | AI 自动更新 | 用户手动维护 |
| **格式** | 结构化文档 | 自由格式 |

### 1.3 MEMORY.md 的设计理念

**【关键】MEMORY.md 体现了"渐进式学习"的设计哲学**

```
┌─────────────────────────────────────────────────────┐
│          MEMORY.md 渐进式学习流程                    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Session 1:                                          │
│  ┌─────────────────┐                               │
│  │ 理解项目结构    │ → 写入 MEMORY.md              │
│  └─────────────────┘                               │
│         │                                          │
│         ▼                                          │
│  Session 2:                                          │
│  ┌─────────────────┐                               │
│  │ 读取 MEMORY.md  │ → 快速理解项目                 │
│  └─────────────────┘                               │
│         │                                          │
│         ▼                                          │
│  ┌─────────────────┐                               │
│  │ 发现新知识      │ → 更新 MEMORY.md               │
│  └─────────────────┘                               │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 二、MEMORY.md 管理机制（15分钟）

### 2.1 核心文件结构

**【关键】memdir 模块负责 MEMORY.md 的管理**

```typescript
// src/memdir/memdir.ts

import { join } from 'path'
import { getAutoMemPath, isAutoMemoryEnabled } from './paths.js'

// 最大行数限制
export const MAX_ENTRYPOINT_LINES = 200
// 最大字节数（约25KB）
export const MAX_ENTRYPOINT_BYTES = 25_000

// 入口文件类型
export const ENTRYPOINT_NAME = 'MEMORY.md'

// 记忆类型定义
export interface MemoryEntry {
  type: 'decision' | 'knowledge' | 'context' | 'learning'
  content: string
  timestamp: number
  source?: string
}
```

### 2.2 记忆扫描机制

```typescript
// src/memdir/memoryScan.ts

/**
 * 扫描项目中的记忆相关内容
 * 返回需要添加到 MEMORY.md 的信息
 */
export async function scanForMemory(
  cwd: string
): Promise<MemoryContent[]> {
  const contents: MemoryContent[] = []

  // 1. 扫描 git 历史中的重要决策
  const gitHistory = await scanGitHistory(cwd)
  contents.push(...gitHistory)

  // 2. 扫描项目文档
  const docs = await scanDocumentation(cwd)
  contents.push(...docs)

  // 3. 扫描代码注释中的决策记录
  const decisions = await scanCodeDecisions(cwd)
  contents.push(...decisions)

  // 4. 扫描 README 和变更日志
  const changelog = await scanChangelog(cwd)
  contents.push(...changelog)

  return deduplicateAndPrioritize(contents)
}

/**
 * Git 历史扫描
 */
async function scanGitHistory(cwd: string): Promise<MemoryContent[]> {
  // 解析 git log 获取有意义的 commit
  // 提取: 功能决策、架构变更、重大重构
}

interface MemoryContent {
  type: 'architecture' | 'decision' | 'convention' | 'dependency' | 'warning'
  title: string
  content: string
  relevanceScore: number
}
```

### 2.3 记忆优先级与衰减

```typescript
// src/memdir/memoryAge.ts

/**
 * 记忆衰减机制
 * 根据访问频率和时间调整记忆的权重
 */

export interface MemoryWeight {
  base: number           // 基础权重
  accessCount: number    // 访问次数
  lastAccessed: number   // 最后访问时间
  createdAt: number      // 创建时间
}

/**
 * 计算记忆的有效权重
 */
export function calculateMemoryWeight(memory: MemoryWeight): number {
  const now = Date.now()

  // 时间衰减因子（越老越低）
  const ageDays = (now - memory.createdAt) / (1000 * 60 * 60 * 24)
  const ageFactor = Math.max(0.1, 1 - (ageDays / 365))

  // 访问频率因子（访问越多越稳定）
  const accessFactor = Math.min(2, 1 + Math.log10(memory.accessCount + 1))

  return memory.base * ageFactor * accessFactor
}

/**
 * 判断记忆是否应该被强化
 */
export function shouldReinforceMemory(
  memory: MemoryWeight,
  currentTask: TaskContext
): boolean {
  const weight = calculateMemoryWeight(memory)

  // 权重低于阈值且与当前任务相关时强化
  return weight < 0.5 && isRelevant(memory, currentTask)
}
```

### 2.4 路径管理

```typescript
// src/memdir/paths.ts

import { join } from 'path'
import { getProjectDir } from '../utils/sessionStorage.js'

/**
 * 获取 MEMORY.md 文件路径
 */
export function getMemoryPath(cwd?: string): string {
  const projectDir = cwd ?? getProjectDir()
  return join(projectDir, 'MEMORY.md')
}

/**
 * 获取 .claude 目录路径
 */
export function getClaudeDirPath(cwd?: string): string {
  const projectDir = cwd ?? getProjectDir()
  return join(projectDir, '.claude')
}

/**
 * 检查自动记忆是否启用
 */
export function isAutoMemoryEnabled(): boolean {
  // 读取配置判断是否启用
}
```

---

## 三、相关记忆查找（10分钟）

### 3.1 查找相关记忆

```typescript
// src/memdir/findRelevantMemories.ts

import { getMemoryPath, getClaudeDirPath } from './paths.js'
import { calculateRelevanceScore } from './memoryTypes.js'

/**
 * 根据当前任务查找相关记忆
 */
export async function findRelevantMemories(
  context: {
    currentFile?: string
    task?: string
    recentChanges?: string[]
  },
  options?: {
    maxResults?: number
    minRelevanceScore?: number
  }
): Promise<RelevantMemory[]> {
  const maxResults = options?.maxResults ?? 10
  const minScore = options?.minRelevanceScore ?? 0.3

  // 1. 读取 MEMORY.md 内容
  const memoryPath = getMemoryPath()
  const memoryContent = await readFile(memoryPath)

  // 2. 解析记忆条目
  const memories = parseMemoryEntries(memoryContent)

  // 3. 计算相关性分数
  const scoredMemories = memories.map(memory => ({
    memory,
    score: calculateRelevanceScore(memory, context)
  }))

  // 4. 过滤并排序
  return scoredMemories
    .filter(sm => sm.score >= minScore)
    .sort((a, b) => b.score - a.score)
    .slice(0, maxResults)
    .map(sm => ({
      content: sm.memory.content,
      relevance: sm.score,
      type: sm.memory.type
    }))
}

/**
 * 计算记忆与上下文的相关性
 */
function calculateRelevanceScore(
  memory: MemoryEntry,
  context: TaskContext
): number {
  let score = 0

  // 文件路径匹配
  if (memory.relatedFiles) {
    for (const file of memory.relatedFiles) {
      if (context.currentFile?.includes(file)) score += 0.3
      if (context.recentChanges?.some(c => c.includes(file))) score += 0.2
    }
  }

  // 关键词匹配
  const keywords = extractKeywords(context.task ?? '')
  for (const keyword of keywords) {
    if (memory.content.includes(keyword)) score += 0.1
  }

  // 类型权重
  if (memory.type === 'decision') score *= 1.2
  if (memory.type === 'warning') score *= 1.5

  return Math.min(1, score)
}
```

### 3.2 记忆类型定义

```typescript
// src/memdir/memoryTypes.ts

/**
 * 记忆条目的结构化定义
 */

export const MEMORY_FRONTMATTER_EXAMPLE = `
---
type: decision
created: 2024-01-15
tags: [architecture, database]
related_files: [src/db/, config/postgres.ts]
---

## 架构决策：使用 PostgreSQL 而非 MongoDB

**原因**:
- 数据一致性要求高
- 关系型查询更高效
- 团队 PostgreSQL 经验更丰富

**结论**: 采用 PostgreSQL + Prisma ORM
`.trim()

export const TRUSTING_RECALL_SECTION = `
## 信任的回忆

以下是关于这个项目的可靠事实，无需确认即可使用：

- 项目使用 TypeScript + React
- 使用 pnpm 作为包管理器
- 数据库使用 PostgreSQL
- 遵循 ESLint + Prettier 代码规范
`.trim()

export const WHAT_NOT_TO_SAVE_SECTION = `
## 不应保存的内容

以下类型的信息不应写入 MEMORY.md：

- 临时调试信息
- 敏感凭证或密钥
- 过时的实现细节
- 可以从代码直接推断的内容
`.trim()

export const WHEN_TO_ACCESS_SECTION = `
## 何时访问 MEMORY.md

MEMORY.md 应在以下场景被读取：

1. 会话开始时了解项目背景
2. 遇到架构相关决策时
3. 需要理解历史决策时
4. 新功能开发时
`.trim()

/**
 * 记忆条目类型
 */
export type MemoryEntryType =
  | 'decision'      // 架构决策
  | 'knowledge'     // 领域知识
  | 'convention'    // 代码规范
  | 'warning'       // 警告信息
  | 'dependency'    // 依赖关系
  | 'context'       // 上下文信息
```

### 3.3 记忆扫描结果

```typescript
// src/memdir/memoryShapeTelemetry.ts

/**
 * 记忆使用情况遥测
 */

// 记录记忆被访问的情况
export function trackMemoryAccess(
  memoryId: string,
  context: AccessContext
): void {
  logEvent('memory_accessed', {
    memoryId,
    accessType: context.type,  // 'read' | 'update' | 'query'
    relevanceScore: context.score,
    taskType: context.taskType,
  })
}

// 记录记忆被创建的情况
export function trackMemoryCreation(
  memory: MemoryEntry,
  trigger: CreationTrigger
): void {
  logEvent('memory_created', {
    memoryType: memory.type,
    triggerType: trigger.type,  // 'auto' | 'user' | 'inference'
    sourceFile: trigger.source,
    estimatedValue: trigger.value,
  })
}
```

---

## 四、.claude 目录完整组织（15分钟）

### 4.1 目录结构概览

```
┌─────────────────────────────────────────────────────┐
│              .claude 目录完整结构                    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  project/.claude/                                   │
│  ├── commands/                                      │
│  │   ├── custom-command-1.ts                        │
│  │   └── custom-command-2.ts                        │
│  ├── skills/                                        │
│  │   ├── my-skill/                                  │
│  │   │   ├── SKILL.md                               │
│  │  ...                                             │
│  │   └── installed/                                 │
│  ├── mcp-servers/                                   │
│  │   └── custom-mcp-server/                         │
│  ├── settings.json           ← 项目级设置           │
│  ├── permissions.json        ← 权限规则              │
│  ├── logs/                   ← 运行日志            │
│  └── cache/                   ← 缓存数据            │
│                                                     │
│  project/MEMORY.md           ← 长期记忆文件         │
│  project/CLAUDE.md            ← 上下文指示文件      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 4.2 设置文件格式

```typescript
// .claude/settings.json 示例

{
  "version": 2,
  "provider": "anthropic",
  "model": "claude-sonnet-4-20250514",
  "maxTokens": 8192,

  "ui": {
    "color": "auto",
    "compact": false,
    "stream": true
  },

  "permissions": {
    "allow": ["Read", "Edit", "Bash:allow"],
    "deny": ["Bash:rm -rf /"],
    "autoApprove": false
  },

  "tools": {
    "enabled": ["Bash", "Read", "Edit", "Glob", "Grep"],
    "disabled": []
  }
}
```

### 4.3 权限规则文件

```typescript
// .claude/permissions.json 示例

{
  "rules": [
    {
      "path": "src/**/*.ts",
      "action": "allow",
      "tools": ["Read", "Edit", "Grep"]
    },
    {
      "path": "node_modules/**",
      "action": "deny",
      "reason": "不应该修改依赖目录"
    },
    {
      "path": "*.config.js",
      "action": "ask",
      "tools": ["Edit"]
    }
  ],
  "patterns": {
    "deny": [
      "rm -rf",
      "DROP DATABASE",
      "git push --force"
    ]
  }
}
```

---

## 五、实践指南（10分钟）

### 5.1 如何编写有效的 MEMORY.md

```markdown
<!-- MEMORY.md 最佳实践 -->

## 项目概述
- 项目名称：xxx
- 核心功能：xxx
- 技术栈：TypeScript + React + Node.js

## 架构决策记录

### 2024-01-15: 选择状态管理方案
**决策**: 使用 Zustand 替代 Redux
**原因**: API 更简洁，TypeScript 支持更好
**结论**: 在新模块中使用 Zustand

### 2024-02-01: 数据库选型
**决策**: PostgreSQL + Prisma
**原因**: 数据一致性要求高
**结论**: 统一使用 Prisma ORM

## 团队规范

### 代码规范
- 遵循 ESLint + Prettier 配置
- 组件使用 PascalCase
- Hooks 使用 camelCase 并以 use 开头

### Git 规范
- feature/* 分支开发
- PR 需要至少 1 人 review
- squash merge 到 main

## 重要警告

⚠️ 不要直接修改 `node_modules/`
⚠️ 生产环境配置在 `.env.production`
⚠️ 敏感信息使用环境变量
```

### 5.2 记忆自动更新流程

```
┌─────────────────────────────────────────────────────┐
│          记忆自动更新流程                            │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 会话开始                                        │
│     └─→ 读取 MEMORY.md                              │
│                                                     │
│  2. 任务执行中                                       │
│     └─→ 检测到重要决策/知识                         │
│                                                     │
│  3. 决策触发                                        │
│     ├─→ 用户明确要求记录                            │
│     ├─→ AI 检测到架构决策                           │
│     └─→ 完成重要重构                                │
│                                                     │
│  4. 记忆写入                                        │
│     └─→ 更新 MEMORY.md                              │
│                                                     │
│  5. 记忆验证                                        │
│     └─→ 下次会话读取验证                            │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 5.3 团队共享记忆策略

```typescript
// teamMemPrompts.ts

/**
 * 团队记忆的 Prompt 模板
 */

// 团队记忆访问 Prompt
export const TEAM_MEMORY_ACCESS_PROMPT = `
## 团队共享记忆

项目团队维护以下共享知识：

{template}

**重要**: 这些信息由团队成员共同维护，可以信赖。
`

// 团队记忆更新 Prompt
export const TEAM_MEMORY_UPDATE_PROMPT = `
## 记忆更新建议

根据本次会话，建议更新 MEMORY.md：

**新发现**:
{findings}

**建议操作**:
- [ ] 添加到 MEMORY.md
- [ ] 忽略（已过时）
- [ ] 合并到现有条目

**更新内容**:
{update_content}
`

/**
 * 秘密扫描配置
 * 防止敏感信息被写入记忆
 */
export const SECRET_PATTERNS = [
  /api[_-]?key/i,
  /password/i,
  /secret/i,
  /token/i,
  /private[_-]?key/i,
  /-----BEGIN.*PRIVATE KEY-----/,
]
```

---

## 六、本课小结

```
┌─────────────────────────────────────────────────────┐
│            第69课 关键概念                           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ✅ MEMORY.md 设计理念                              │
│     - 长期记忆，跨会话保留                           │
│     - AI 自动更新                                   │
│     - 渐进式学习机制                                 │
│                                                     │
│  ✅ memdir 核心功能                                 │
│     - 记忆扫描 (memoryScan)                         │
│     - 相关查找 (findRelevantMemories)                │
│     - 权重管理 (memoryAge)                          │
│     - 遥测上报 (memoryShapeTelemetry)                │
│                                                     │
│  ✅ .claude 目录结构                                │
│     - commands/ - 自定义命令                         │
│     - skills/ - 自定义技能                          │
│     - settings.json - 项目设置                       │
│     - permissions.json - 权限规则                    │
│                                                     │
│  ✅ 记忆类型                                        │
│     - decision - 架构决策                           │
│     - knowledge - 领域知识                           │
│     - convention - 代码规范                         │
│     - warning - 警告信息                            │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 参考资源

- **源码文件**: `src/memdir/`
- **相关课时**: 第70课 团队记忆同步、第71课 Ultraplan 高级任务规划
