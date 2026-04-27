# 第46课：Swarm 多 Agent 系统架构（一）

**课时长度**：约55分钟

## 一、Swarm 系统概述（10分钟）

### 1.1 什么是 Agent Swarms？

**【关键】Swarm 是 Claude Code 的多 Agent 协作框架**

```
┌─────────────────────────────────────────────────────┐
│  Agent Swarms 核心理念                                │
├─────────────────────────────────────────────────────┤
│                                                     │
│  单 Agent 模式：                                      │
│  ┌─────────┐                                        │
│  │  User   │                                        │
│  └────┬────┘                                        │
│       │                                             │
│  ┌────▼────┐                                        │
│  │ Claude  │  ← 单一 Agent，能力有限                  │
│  └─────────┘                                        │
│                                                     │
│  Swarm 模式：                                        │
│  ┌─────────────────────────────────────┐            │
│  │           Coordinator               │            │
│  │              (Leader)               │            │
│  └──────────────┬──────────────────────┘            │
│                  │                                   │
│     ┌────────────┼────────────┐                    │
│     │            │            │                    │
│     ▼            ▼            ▼                    │
│  ┌──────┐      ┌──────┐        ┌──────┐             │
│  │ Teammate │  │ Teammate │    │ Teammate │           │
│  │   A    │    │   B    │      │   C    │              │
│  └────────┘    └────────┘      └────────┘              │
│                                                     │
│  优势：并行处理、专业分工、协同作战                   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Swarm 的两种模式


| 模式                   | 说明                  | 适用场景   |
| -------------------- | ------------------- | ------ |
| **Coordinator Mode** | 星型架构，Leader 居中协调    | 复杂任务分解 |
| **Agent Swarms**     | 蜂群协作，Teammate 间直接通信 | 分布式任务  |


### 1.3 功能开关

```typescript
// src/utils/agentSwarmsEnabled.ts

/**
 * Centralized runtime check for agent teams/teammate features.
 * This is the single gate that should be checked everywhere teammates
 * are referenced (prompts, code, tools isEnabled, UI, etc.).
 *
 * Ant builds: always enabled.
 * External builds require both:
 * 1. Opt-in via CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS env var OR --agent-teams flag
 * 2. GrowthBook gate 'tengu_amber_flint' enabled (killswitch)
 */
export function isAgentSwarmsEnabled(): boolean {
  // Ant: always on
  if (process.env.USER_TYPE === 'ant') {
    return true
  }

  // External: require opt-in via env var or --agent-teams flag
  if (
    !isEnvTruthy(process.env.CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS) &&
    !isAgentTeamsFlagSet()
  ) {
    return false
  }

  // Killswitch — always respected for external users
  if (!getFeatureValue_CACHED_MAY_BE_STALE('tengu_amber_flint', true)) {
    return false
  }

  return true
}
```

---

## 二、Swarm 架构设计（15分钟）

### 2.1 核心常量定义

```typescript
// src/utils/swarm/constants.ts

export const TEAM_LEAD_NAME = 'team-lead'
export const SWARM_SESSION_NAME = 'claude-swarm'
export const SWARM_VIEW_WINDOW_NAME = 'swarm-view'
export const TMUX_COMMAND = 'tmux'
export const HIDDEN_SESSION_NAME = 'claude-hidden'

/**
 * Gets the socket name for external swarm sessions (when user is not in tmux).
 * Uses a separate socket to isolate swarm operations from user's tmux sessions.
 * Includes PID to ensure multiple Claude instances don't conflict.
 */
export function getSwarmSocketName(): string {
  return `claude-swarm-${process.pid}`
}

/**
 * Environment variable to override the command used to spawn teammate instances.
 * If not set, defaults to process.execPath (the current Claude binary).
 */
export const TEAMMATE_COMMAND_ENV_VAR = 'CLAUDE_CODE_TEAMMATE_COMMAND'

/**
 * Environment variable set on spawned teammates to indicate their assigned color.
 */
export const TEAMMATE_COLOR_ENV_VAR = 'CLAUDE_CODE_AGENT_COLOR'

/**
 * Environment variable set on spawned teammates to require plan mode.
 */
export const PLAN_MODE_REQUIRED_ENV_VAR = 'CLAUDE_CODE_PLAN_MODE_REQUIRED'
```

### 2.2 系统架构图

```
┌────────────────────────────────────────────────────────────────┐
│                         Swarm System                            │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                     Team Lead (Coordinator)               │  │
│  │                    src/coordinator/                       │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │  │
│  │  │ Task Split  │  │  Progress  │  │ Permission  │      │  │
│  │  │   Logic     │  │   Track     │  │   Bridge    │      │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘      │  │
│  └─────────────────────────┬────────────────────────────────┘  │
│                            │                                   │
│           ┌────────────────┼────────────────┐                 │
│           │                │                │                 │
│           ▼                ▼                ▼                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │
│  │  Teammate A │    │  Teammate B │    │  Teammate C │        │
│  │  (Worker)   │    │  (Worker)   │    │  (Worker)   │        │
│  └─────────────┘    └─────────────┘    └─────────────┘        │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Mailbox System                        │  │
│  │           src/utils/teammateMailbox.ts                   │  │
│  │                                                           │  │
│  │  ~/.claude/teams/{team_name}/inboxes/{agent_name}.json │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Backend Layer                          │  │
│  │              src/utils/swarm/backends/                   │  │
│  │   ┌──────────┐  ┌──────────┐  ┌──────────┐            │  │
│  │   │  Tmux    │  │  iTerm2  │  │ In-Process│            │  │
│  │   │ Backend  │  │  Backend │  │  Backend  │            │  │
│  │   └──────────┘  └──────────┘  └──────────┘            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## 三、Mailbox 消息系统（15分钟）

### 3.1 Mailbox 设计理念

**【关键】Mailbox 是 Teammate 间通信的文件系统实现**

```
┌─────────────────────────────────────────────────────┐
│  Mailbox 消息系统                                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  每个 Teammate 都有一个邮箱文件：                     │
│                                                     │
│  ~/.claude/teams/{team_name}/                       │
│                      └── inboxes/                    │
│                          ├── leader.json            │
│                          ├── agent-a.json            │
│                          └── agent-b.json            │
│                                                     │
│  消息结构：                                          │
│  {                                                   │
│    "from": "agent-a",                               │
│    "text": "任务已完成，详情如下...",                │
│    "timestamp": "2024-01-15T10:30:00Z",            │
│    "read": false,                                   │
│    "color": "blue",                                  │
│    "summary": "5-10词摘要"                          │
│  }                                                   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 3.2 Mailbox 核心实现

```typescript
// src/utils/teammateMailbox.ts

export type TeammateMessage = {
  from: string
  text: string
  timestamp: string
  read: boolean
  color?: string  // 发送者颜色标识
  summary?: string  // 5-10词摘要
}

/**
 * 获取 teammate 的邮箱文件路径
 * Structure: ~/.claude/teams/{team_name}/inboxes/{agent_name}.json
 */
export function getInboxPath(agentName: string, teamName?: string): string {
  const team = teamName || getTeamName() || 'default'
  const safeTeam = sanitizePathComponent(team)
  const safeAgentName = sanitizePathComponent(agentName)
  const inboxDir = join(getTeamsDir(), safeTeam, 'inboxes')
  return join(inboxDir, `${safeAgentName}.json`)
}

/**
 * 读取 teammate 的所有消息
 */
export async function readMailbox(
  agentName: string,
  teamName?: string,
): Promise<TeammateMessage[]> {
  const inboxPath = getInboxPath(agentName, teamName)
  try {
    const content = await readFile(inboxPath, 'utf-8')
    return jsonParse(content) as TeammateMessage[]
  } catch (error) {
    if (code === 'ENOENT') {
      return []  // 文件不存在，返回空数组
    }
    return []
  }
}

/**
 * 向 teammate 邮箱写入消息
 * 使用文件锁防止并发写入冲突
 */
export async function writeToMailbox(
  recipientName: string,
  message: Omit<TeammateMessage, 'read'>,
  teamName?: string,
): Promise<void> {
  await ensureInboxDir(teamName)
  const inboxPath = getInboxPath(recipientName, teamName)
  
  // 使用 proper-lockfile 进行文件锁
  await lockfile.lock(inboxPath + '.lock', LOCK_OPTIONS, async () => {
    const existingMessages = await readMailbox(recipientName, teamName)
    const updatedMessages = [
      ...existingMessages,
      { ...message, read: false }
    ]
    await writeFile(inboxPath, jsonStringify(updatedMessages))
  })
}

/**
 * 标记消息为已读
 */
export async function markMessagesAsRead(
  agentName: string,
  messageIds: string[],
  teamName?: string,
): Promise<void> {
  // 实现标记已读逻辑
}
```

### 3.3 文件锁机制

```typescript
// 锁选项：使用退避重试，避免阻塞事件循环
const LOCK_OPTIONS = {
  retries: {
    retries: 10,
    minTimeout: 5,
    maxTimeout: 100,
  },
}
```

---

## 四、权限桥接机制（15分钟）

### 4.1 Leader Permission Bridge 概述

**【关键】Leader Permission Bridge 允许 In-Process Teammate 使用 Leader 的权限队列**

```typescript
// src/utils/swarm/leaderPermissionBridge.ts

/**
 * Leader Permission Bridge
 *
 * Module-level bridge that allows the REPL to register its setToolUseConfirmQueue
 * and setToolPermissionContext functions for in-process teammates to use.
 *
 * When an in-process teammate requests permissions, it uses the standard
 * ToolUseConfirm dialog rather than the worker permission badge.
 */
export type SetToolUseConfirmQueueFn = (
  updater: (prev: ToolUseConfirm[]) => ToolUseConfirm[],
) => void

export type SetToolPermissionContextFn = (
  context: ToolPermissionContext,
  options?: { preserveMode?: boolean },
) => void

let registeredSetter: SetToolUseConfirmQueueFn | null = null
let registeredPermissionContextSetter: SetToolPermissionContextFn | null = null

// 注册 Leader 的权限队列设置函数
export function registerLeaderToolUseConfirmQueue(
  setter: SetToolUseConfirmQueueFn,
): void {
  registeredSetter = setter
}

// 获取 Leader 的权限队列设置函数
export function getLeaderToolUseConfirmQueue(): SetToolUseConfirmQueueFn | null {
  return registeredSetter
}

// 注册 Leader 的权限上下文设置函数
export function registerLeaderSetToolPermissionContext(
  setter: SetToolPermissionContextFn,
): void {
  registeredPermissionContextSetter = setter
}
```

### 4.2 权限同步流程

```
┌─────────────────────────────────────────────────────┐
│  权限桥接流程                                        │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. Leader 注册权限队列设置函数                      │
│     registerLeaderToolUseConfirmQueue(setter)       │
│                                                     │
│  2. In-Process Teammate 请求权限                     │
│     ┌─────────────────────────────────────────┐    │
│     │ Teammate: "需要执行 Bash rm -rf"        │    │
│     └─────────────────┬───────────────────────┘    │
│                       │                              │
│  3. Leader Permission Bridge 转发                    │
│     getLeaderToolUseConfirmQueue()(updater)         │
│                       │                              │
│  4. Leader 显示权限对话框                           │
│     ┌─────────────────────────────────────────┐    │
│     │ ❓ 确认执行: rm -rf /tmp/test ?         │    │
│     │      [允许] [拒绝] [仅此次]             │    │
│     └─────────────────┬───────────────────────┘    │
│                       │                              │
│  5. 权限结果同步回 Teammate                         │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 本课小结

```
┌─────────────────────────────────────┐
│      第46课 关键概念                 │
├─────────────────────────────────────┤
│ ✅ Swarm 系统概述与两种模式          │
│ ✅ 功能开关与启用条件               │
│ ✅ Swarm 架构设计                  │
│ ✅ Mailbox 消息系统实现             │
│ ✅ Leader Permission Bridge          │
│ ✅ 文件锁与并发控制                 │
└─────────────────────────────────────┘
```

---

## 课后思考

1. **Swarm vs 单 Agent**：在什么场景下 Swarm 模式更有优势？
2. **Mailbox 设计**：为什么选择文件系统而非消息队列？
3. **权限桥接**：In-Process 模式下的权限同步有哪些挑战？
4. **并发安全**：多个 Teammate 同时写入同一个邮箱如何保证一致性？

