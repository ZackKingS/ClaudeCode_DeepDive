# 第47课：Teammate 实现详解

**课时长度**：约55分钟

## 一、Teammate 生命周期（15分钟）

### 1.1 Teammate 概述

**【关键】Teammate 是 Swarm 系统中的 Worker Agent，有完整的生命周期管理**

```
┌─────────────────────────────────────────────────────┐
│  Teammate 生命周期                                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─────────┐                                        │
│  │ Spawn   │ ← 创建 Teammate 实例                    │
│  └────┬────┘                                        │
│       │                                              │
│       ▼                                              │
│  ┌─────────┐                                        │
│  │  Init   │ ← 初始化 Hooks，注册状态                │
│  └────┬────┘                                        │
│       │                                              │
│       ▼                                              │
│  ┌─────────┐                                        │
│  │ Running │ ← Agent 执行循环                        │
│  └────┬────┘                                        │
│       │                                              │
│       ├──► Idle ──► 接收新消息 ──► Running          │
│       │                                              │
│       ▼                                              │
│  ┌─────────┐                                        │
│  │Shutdown │ ← 清理资源，通知 Leader                  │
│  └─────────┘                                        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 初始化流程

```typescript
// src/utils/swarm/teammateInit.ts

/**
 * Initializes hooks for a teammate running in a swarm.
 * Should be called early in session startup after AppState is available.
 *
 * Registers a Stop hook that sends an idle notification to the team leader
 * when this teammate's session stops.
 */
export function initializeTeammateHooks(
  setAppState: (updater: (prev: AppState) => AppState) => void,
  sessionId: string,
  teamInfo: { teamName: string; agentId: string; agentName: string },
): void {
  const { teamName, agentId, agentName } = teamInfo

  // 1. 读取团队配置文件
  const teamFile = readTeamFile(teamName)
  if (!teamFile) {
    logForDebugging(`[TeammateInit] Team file not found for team: ${teamName}`)
    return
  }

  // 2. 应用团队级别的权限规则
  if (teamFile.teamAllowedPaths && teamFile.teamAllowedPaths.length > 0) {
    for (const allowedPath of teamFile.teamAllowedPaths) {
      setAppState(prev => ({
        ...prev,
        toolPermissionContext: applyPermissionUpdate(
          prev.toolPermissionContext,
          {
            type: 'addRules',
            rules: [{
              toolName: allowedPath.toolName,
              ruleContent: allowedPath.path.startsWith('/')
                ? `/${allowedPath.path}/**`
                : `${allowedPath.path}/**`,
            }],
            behavior: 'allow',
            destination: 'session',
          },
        ),
      }))
    }
  }

  // 3. 注册 Stop Hook，通知 Leader
  if (agentId !== leadAgentId) {
    addFunctionHook(
      setAppState,
      sessionId,
      'Stop',
      '',
      async (messages, _signal) => {
        // 标记为 idle
        void setMemberActive(teamName, agentName, false)
        
        // 发送空闲通知给 Leader
        const notification = createIdleNotification(agentName, {
          idleReason: 'available',
          summary: getLastPeerDmSummary(messages),
        })
        await writeToMailbox(leadAgentName, {
          from: agentName,
          text: jsonStringify(notification),
          timestamp: new Date().toISOString(),
          color: getTeammateColor(),
        })
        return true
      },
      'Failed to send idle notification to team leader',
      { timeout: 10000 },
    )
  }
}
```

---

## 二、后端类型系统（10分钟）

### 2.1 Backend 类型定义

```typescript
// src/utils/swarm/backends/types.ts

/**
 * Types of backends available for teammate execution.
 * - 'tmux': Uses tmux for pane management (works in tmux or standalone)
 * - 'iterm2': Uses iTerm2 native split panes via the it2 CLI
 * - 'in-process': Runs teammate in the same Node.js process with isolated context
 */
export type BackendType = 'tmux' | 'iterm2' | 'in-process'

/**
 * Opaque identifier for a pane managed by a backend.
 * For tmux, this is the tmux pane ID (e.g., "%1").
 * For iTerm2, this is the session ID returned by it2.
 */
export type PaneId = string

/**
 * Result of creating a new teammate pane.
 */
export type CreatePaneResult = {
  /** The pane ID for the newly created pane */
  paneId: PaneId
  /** Whether this is the first teammate pane (affects layout strategy) */
  isFirstTeammate: boolean
}
```

### 2.2 后端对比

| 后端类型 | 适用场景 | 优势 | 劣势 |
|---------|---------|------|------|
| **tmux** | Linux/macOS | 通用性强，零依赖 | 配置复杂 |
| **iTerm2** | macOS 专用 | 原生体验，功能丰富 | 仅限 macOS |
| **in-process** | 快速测试 | 低开销，共享资源 | 隔离性弱 |

### 2.3 PaneBackend 接口

```typescript
export type PaneBackend = {
  readonly type: BackendType
  readonly displayName: string
  readonly supportsHideShow: boolean

  /** 检查后端是否可用 */
  isAvailable(): Promise<boolean>

  /** 检查当前是否运行在此后端环境中 */
  isRunningInside(): Promise<boolean>

  /** 创建 Teammate 面板 */
  createTeammatePaneInSwarmView(
    name: string,
    color: AgentColorName,
  ): Promise<CreatePaneResult>

  /** 发送命令到面板 */
  sendCommandToPane(
    paneId: PaneId,
    command: string,
    useExternalSession?: boolean,
  ): Promise<void>

  /** 设置面板边框颜色 */
  setPaneBorderColor(
    paneId: PaneId,
    color: AgentColorName,
    useExternalSession?: boolean,
  ): Promise<void>

  /** 重新平衡面板布局 */
  rebalancePanes(windowTarget: string, hasLeader: boolean): Promise<void>

  /** 关闭面板 */
  killPane(paneId: PaneId, useExternalSession?: boolean): Promise<boolean>

  /** 隐藏面板 */
  hidePane(paneId: PaneId, useExternalSession?: boolean): Promise<void>

  /** 显示面板 */
  showPane(paneId: PaneId, useExternalSession?: boolean): Promise<void>
}
```

---

## 三、In-Process 后端实现（15分钟）

### 3.1 InProcessBackend 概述

**【关键】In-Process 后端在同一 Node.js 进程中运行 Teammate，使用 AsyncLocalStorage 进行上下文隔离**

```typescript
// src/utils/swarm/backends/InProcessBackend.ts

/**
 * InProcessBackend implements TeammateExecutor for in-process teammates.
 *
 * Unlike pane-based backends (tmux/iTerm2), in-process teammates run in the
 * same Node.js process with isolated context via AsyncLocalStorage. They:
 * - Share resources (API client, MCP connections) with the leader
 * - Communicate via file-based mailbox (same as pane-based teammates)
 * - Are terminated via AbortController (not kill-pane)
 */
export class InProcessBackend implements TeammateExecutor {
  readonly type = 'in-process' as const

  /**
   * Tool use context for AppState access.
   * Must be set via setContext() before spawn() is called.
   */
  private context: ToolUseContext | null = null

  setContext(context: ToolUseContext): void {
    this.context = context
  }

  async isAvailable(): Promise<boolean> {
    return true  // 始终可用
  }

  async spawn(config: TeammateSpawnConfig): Promise<TeammateSpawnResult> {
    if (!this.context) {
      return {
        success: false,
        error: 'InProcessBackend not initialized. Call setContext() before spawn().',
      }
    }

    // 使用 spawnInProcessTeammate 创建
    const result = await spawnInProcessTeammate(
      {
        name: config.name,
        teamName: config.teamName,
        prompt: config.prompt,
        color: config.color,
        planModeRequired: config.planModeRequired ?? false,
      },
      this.context,
    )

    // 如果成功，启动 Agent 执行循环
    if (result.success && result.taskId) {
      startInProcessTeammate({
        identity: {
          agentId: result.agentId,
          agentName: config.name,
          teamName: config.teamName,
          color: config.color,
          planModeRequired: config.planModeRequired ?? false,
          parentSessionId: result.teammateContext.parentSessionId,
        },
        taskId: result.taskId,
        prompt: config.prompt,
        teammateContext: result.teammateContext,
        toolUseContext: { ...this.context, messages: [] },  // 隔离消息
        abortController: result.abortController,
        model: config.model,
        systemPrompt: config.systemPrompt,
        systemPromptMode: config.systemPromptMode,
        allowedTools: config.permissions,
        allowPermissionPrompts: config.allowPermissionPrompts,
      })
    }

    return {
      success: result.success,
      agentId: result.agentId,
      taskId: result.taskId,
      abortController: result.abortController,
      error: result.error,
    }
  }
}
```

### 3.2 In-Process 启动流程

```typescript
// src/utils/swarm/spawnInProcess.ts

/**
 * Spawns an in-process teammate.
 *
 * @param config - Spawn configuration
 * @param context - Context with setAppState for registering task
 */
export async function spawnInProcessTeammate(
  config: InProcessSpawnConfig,
  context: SpawnContext,
): Promise<InProcessSpawnOutput> {
  const { name, teamName, prompt, color, planModeRequired, model } = config
  const { setAppState } = context

  // 1. 生成确定性 Agent ID
  const agentId = formatAgentId(name, teamName)
  const taskId = generateTaskId('in_process_teammate')

  // 2. 创建独立的 AbortController
  // Teammate 不应随 Leader 的查询中断而被终止
  const abortController = createAbortController()

  // 3. 获取父会话 ID 用于 transcript 关联
  const parentSessionId = getSessionId()

  // 4. 创建 Teammate 身份信息
  const identity: TeammateIdentity = {
    agentId,
    agentName: name,
    teamName,
    color,
    planModeRequired,
    parentSessionId,
  }

  // 5. 创建 Teammate 上下文用于 AsyncLocalStorage
  const teammateContext = createTeammateContext({
    agentId,
    agentName: name,
    teamName,
    color,
    planModeRequired,
    parentSessionId,
    abortController,
  })

  // 6. 在 Perfetto 追踪中注册 Agent
  if (isPerfettoTracingEnabled()) {
    registerPerfettoAgent(agentId, identity)
  }

  // 7. 注册清理函数
  registerCleanup(`in-process-teammate-${agentId}`, () => {
    unregisterPerfettoAgent(agentId)
    removeMemberByAgentId(teamName, agentId)
  })

  // 8. 注册任务到 AppState
  const teammateTaskState: InProcessTeammateTaskState = {
    ...createTaskStateBase(),
    identity,
    status: 'running',
  }

  setAppState(prev => ({
    ...prev,
    tasks: registerTask(prev.tasks, taskId, teammateTaskState),
  }))

  return {
    success: true,
    agentId,
    taskId,
    abortController,
    teammateContext,
  }
}
```

---

## 四、任务竞争认领机制（10分钟）

### 4.1 竞争认领概述

**【关键】Teammate 可以竞争认领任务，避免重复工作**

```
┌─────────────────────────────────────────────────────┐
│  任务竞争认领流程                                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. Leader 发布任务                                  │
│     ┌─────────────────────────────────────────┐    │
│     │ "需要完成模块 A 的单元测试"              │    │
│     │ "工作目录: /src/module-a"               │    │
│     └─────────────────┬───────────────────────┘    │
│                       │                              │
│  2. 所有 Teammate 接收广播                           │
│                       │                              │
│     ┌─────────────────┼─────────────────┐           │
│     │                 │                 │           │
│     ▼                 ▼                 ▼           │
│  ┌────────┐      ┌────────┐      ┌────────┐        │
│  │ Agent A │      │ Agent B │      │ Agent C │        │
│  │评估:我可│      │评估:我已│      │评估:我擅│        │
│  │以做     │      │在做     │      │长这个   │        │
│  └────┬────┘      └────┬────┘      └────┬────┘    │
│       │                 │                 │          │
│       ▼                 │                 ▼          │
│  ┌────────┐             │            ┌────────┐     │
│  │ 认领   │             │            │ 认领   │     │
│  │ 任务   │             │            │ 任务   │     │
│  └────────┘             │            └────────┘     │
│                         │                              │
│  3. 任务被 Agent A 认领，其他 Agent 停止               │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 4.2 团队文件结构

```typescript
// src/utils/swarm/teamHelpers.ts

export type TeamFile = {
  name: string
  description?: string
  createdAt: number
  leadAgentId: string
  leadSessionId?: string  // Leader 的实际会话 UUID
  hiddenPaneIds?: string[]  // 当前从 UI 隐藏的面板 ID
  teamAllowedPaths?: TeamAllowedPath[]  // 所有 Teammate 都可以编辑的路径
  members: Array<{
    agentId: string
    name: string
    agentType?: string
    model?: string
    prompt?: string
    color?: string
    planModeRequired?: boolean
    joinedAt: number
    tmuxPaneId: string
    cwd: string
    worktreePath?: string
    sessionId?: string
    subscriptions: string[]  // 订阅的任务类型
    backendType?: BackendType
    isActive?: boolean  // false 表示 idle
    mode?: PermissionMode  // 当前权限模式
  }>
}
```

---

## 五、CLI 参数传递（5分钟）

```typescript
// src/utils/swarm/spawnUtils.ts

/**
 * 构建要传递给 Teammate 的 CLI 参数
 */
export function buildInheritedCliFlags(options?: {
  planModeRequired?: boolean
  permissionMode?: PermissionMode
}): string {
  const flags: string[] = []

  // 1. 传递权限模式
  if (planModeRequired) {
    // Plan 模式优先于 bypass 权限
  } else if (
    permissionMode === 'bypassPermissions' ||
    getSessionBypassPermissionsMode()
  ) {
    flags.push('--dangerously-skip-permissions')
  } else if (permissionMode === 'acceptEdits') {
    flags.push('--permission-mode acceptEdits')
  }

  // 2. 传递模型选择
  const modelOverride = getMainLoopModelOverride()
  if (modelOverride) {
    flags.push(`--model ${quote([modelOverride])}`)
  }

  // 3. 传递设置路径
  const settingsPath = getFlagSettingsPath()
  if (settingsPath) {
    flags.push(`--settings ${quote([settingsPath])}`)
  }

  // 4. 传递内联插件
  const inlinePlugins = getInlinePlugins()
  for (const pluginDir of inlinePlugins) {
    flags.push(`--plugin-dir ${quote([pluginDir])}`)
  }

  // 5. 传递 Teammate 模式
  const sessionMode = getTeammateModeFromSnapshot()
  flags.push(`--teammate-mode ${sessionMode}`)

  return flags.join(' ')
}
```

---

## 本课小结

```
┌─────────────────────────────────────┐
│      第47课 关键概念                 │
├─────────────────────────────────────┤
│ ✅ Teammate 生命周期管理            │
│ ✅ 三种后端类型对比                 │
│ ✅ In-Process 后端实现原理         │
│ ✅ AsyncLocalStorage 上下文隔离     │
│ ✅ 任务竞争认领机制                 │
│ ✅ CLI 参数传递策略                 │
└─────────────────────────────────────┘
```

---

## 课后思考

1. **后端选择**：在什么场景下应该选择 In-Process 而非 Tmux？
2. **隔离性**：In-Process 模式下如何保证 Teammate 之间的隔离？
3. **资源共享**：In-Process 模式下 API client 和 MCP 连接是否共享？
4. **生命周期**：Teammate 的 Idle 状态和 Shutdown 流程是如何设计的？
