# 第73课：Direct Connect 与 Server 模式

**课时长度**：约50分钟

---

## 一、Server 模式概述（10分钟）

### 1.1 什么是 Server 模式？

**Server 模式是 Claude Code 的本地服务模式**，允许 Claude Code 作为长时间运行的服务进程，支持直接连接和远程调用。

```
┌─────────────────────────────────────────────────────┐
│          Claude Code 运行模式对比                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  CLI 模式:                                          │
│  ┌──────────────────────────────────────────┐     │
│  │ 用户 → CLI → 执行 → 退出                  │     │
│  └──────────────────────────────────────────┘     │
│                                                     │
│  Server 模式:                                      │
│  ┌──────────────────────────────────────────┐     │
│  │                                    ┌──────────┐ │
│  │  客户端 → 服务器 → 执行 → 保持运行  │ Daemon   │ │
│  │                                    └──────────┘ │
│  └──────────────────────────────────────────┘     │
│                                                     │
│  Bridge 模式:                                       │
│  ┌──────────────────────────────────────────┐     │
│  │  Web → Cloud → Bridge → CLI              │     │
│  └──────────────────────────────────────────┘     │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Server 模式的使用场景

| 场景 | 适用性 | 说明 |
|------|--------|------|
| **IDE 集成** | ⭐⭐⭐⭐⭐ | 作为后端服务为 IDE 插件提供能力 |
| **API 网关** | ⭐⭐⭐⭐ | 提供 HTTP API 供其他服务调用 |
| **自动化脚本** | ⭐⭐⭐ | 长时间运行的自动化任务 |
| **测试环境** | ⭐⭐⭐ | 提供可控的测试接口 |
| **远程开发** | ⭐⭐⭐ | 远程机器上运行，本地调用 |

### 1.3 Server 模块结构

```typescript
// src/server/ 目录结构

export const SERVER_FILES = {
  // 核心文件
  'server.ts',              // 服务器主入口
  'sessionManager.ts',       // 会话管理器

  // 连接管理
  'connectHeadless.ts',      // 无头连接
  'directConnectManager.ts', // 直接连接管理器
  'parseConnectUrl.ts',      // URL 解析

  // 工具函数
  'lockfile.ts',            // 锁文件管理
  'serverBanner.ts',        // 启动横幅
  'serverLog.ts',           // 日志工具

  // 类型定义
  'types.ts',               // 类型定义
}
```

---

## 二、服务器核心实现（15分钟）

### 2.1 Server 主入口

**【关键】server.ts 实现了 Claude Code 的服务化**

```typescript
// src/server/server.ts

import { createServer, IncomingMessage, ServerResponse } from 'http'
import { parseConnectUrl } from './parseConnectUrl.js'
import { createSessionManager } from './sessionManager.js'
import { logForServer } from './serverLog.js'

/**
 * Server 配置
 */
export interface ServerConfig {
  port: number
  host: string
  authToken?: string
  workspaceDir?: string
  maxSessions?: number
}

/**
 * 启动 Claude Code Server
 */
export async function startServer(config: ServerConfig): Promise<Server> {
  const sessionManager = await createSessionManager({
    maxSessions: config.maxSessions ?? 10,
    workspaceDir: config.workspaceDir ?? process.cwd(),
  })

  const server = createServer(async (req, res) => {
    // 处理 CORS
    setCorsHeaders(res)

    // 认证检查
    if (!checkAuth(req, config.authToken)) {
      res.statusCode = 401
      res.end(JSON.stringify({ error: 'Unauthorized' }))
      return
    }

    // 路由处理
    await handleRequest(req, res, sessionManager)
  })

  // 启动监听
  return new Promise((resolve) => {
    server.listen(config.port, config.host, () => {
      logForServer(`Claude Code Server started on ${config.host}:${config.port}`)
      resolve(server)
    })
  })
}

/**
 * 处理 HTTP 请求
 */
async function handleRequest(
  req: IncomingMessage,
  res: ServerResponse,
  sessionManager: SessionManager
): Promise<void> {
  const url = new URL(req.url!, `http://${req.headers.host}`)
  const pathname = url.pathname

  // 路由匹配
  if (pathname === '/api/sessions' && req.method === 'POST') {
    await createSession(req, res, sessionManager)
  } else if (pathname.startsWith('/api/sessions/')) {
    const sessionId = pathname.split('/')[3]
    await handleSession(req, res, sessionManager, sessionId)
  } else if (pathname === '/api/health') {
    res.end(JSON.stringify({ status: 'ok' }))
  } else {
    res.statusCode = 404
    res.end(JSON.stringify({ error: 'Not found' }))
  }
}
```

### 2.2 会话管理器

```typescript
// src/server/sessionManager.ts

import { EventEmitter } from 'events'
import { v4 as uuidv4 } from 'uuid'

/**
 * Server Session
 */
export interface ServerSession {
  id: string
  workspaceDir: string
  createdAt: number
  lastActive: number
  status: 'idle' | 'running' | 'paused' | 'completed'
  process?: ChildProcess
}

/**
 * Session 管理器
 */
export class SessionManager extends EventEmitter {
  private sessions: Map<string, ServerSession> = new Map()
  private sessionLocks: Map<string, boolean> = new Map()

  constructor(private config: SessionManagerConfig) {
    super()
  }

  /**
   * 创建新会话
   */
  async createSession(workspaceDir: string): Promise<ServerSession> {
    const id = uuidv4()

    const session: ServerSession = {
      id,
      workspaceDir,
      createdAt: Date.now(),
      lastActive: Date.now(),
      status: 'idle',
    }

    this.sessions.set(id, session)
    this.emit('session.created', session)

    return session
  }

  /**
   * 获取会话
   */
  getSession(id: string): ServerSession | undefined {
    return this.sessions.get(id)
  }

  /**
   * 执行命令
   */
  async executeCommand(
    sessionId: string,
    command: string
  ): Promise<CommandResult> {
    const session = this.sessions.get(sessionId)
    if (!session) {
      throw new Error(`Session not found: ${sessionId}`)
    }

    // 获取会话锁
    if (this.sessionLocks.get(sessionId)) {
      throw new Error('Session is busy')
    }

    this.sessionLocks.set(sessionId, true)
    session.status = 'running'
    session.lastActive = Date.now()

    try {
      // 在会话的工作目录中执行命令
      const result = await executeInSession(session, command)
      session.status = 'idle'
      return result
    } finally {
      this.sessionLocks.set(sessionId, false)
    }
  }

  /**
   * 销毁会话
   */
  async destroySession(id: string): Promise<void> {
    const session = this.sessions.get(id)
    if (!session) return

    // 终止进程
    if (session.process) {
      session.process.kill()
    }

    this.sessions.delete(id)
    this.sessionLocks.delete(id)
    this.emit('session.destroyed', id)
  }

  /**
   * 列出所有会话
   */
  listSessions(): ServerSession[] {
    return Array.from(this.sessions.values())
  }
}
```

### 2.3 直接连接管理

```typescript
// src/server/directConnectManager.ts

import { spawn, type ChildProcess } from 'child_process'

/**
 * 直接连接配置
 */
export interface DirectConnectConfig {
  serverUrl: string
  sessionId: string
  apiKey?: string
  workspaceDir?: string
}

/**
 * 直接连接管理器
 */
export class DirectConnectManager {
  private process: ChildProcess | null = null
  private connected = false

  /**
   * 连接到 Server
   */
  async connect(config: DirectConnectConfig): Promise<void> {
    // 构建连接 URL
    const url = buildConnectUrl(config)

    // 启动 Claude Code 进程
    this.process = spawn('claude', [
      'connect',
      url,
      '--workspace-dir', config.workspaceDir ?? process.cwd(),
    ], {
      stdio: ['pipe', 'pipe', 'pipe'],
      env: {
        ...process.env,
        ANTHROPIC_API_KEY: config.apiKey ?? process.env.ANTHROPIC_API_KEY,
      },
    })

    // 监听进程事件
    this.process.stdout?.on('data', (data) => {
      this.handleOutput(data.toString())
    })

    this.process.stderr?.on('data', (data) => {
      this.handleError(data.toString())
    })

    this.process.on('exit', (code) => {
      this.handleExit(code)
    })

    this.connected = true
  }

  /**
   * 发送命令
   */
  async sendCommand(command: string): Promise<void> {
    if (!this.process) {
      throw new Error('Not connected')
    }

    this.process.stdin?.write(command + '\n')
  }

  /**
   * 断开连接
   */
  disconnect(): void {
    if (this.process) {
      this.process.kill()
      this.process = null
    }
    this.connected = false
  }
}
```

---

## 三、锁文件机制（10分钟）

### 3.1 锁文件的作用

**【关键】锁文件防止多个 Claude Code 实例同时运行**

```
┌─────────────────────────────────────────────────────┐
│          锁文件机制                                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Claude Code 启动:                                  │
│  1. 检查锁文件是否存在                              │
│  2. 如果存在，检查进程是否存活                      │
│  3. 如果进程存活，拒绝启动                          │
│  4. 如果进程不存在，创建锁文件                      │
│  5. 启动完成                                       │
│                                                     │
│  Claude Code 退出:                                  │
│  1. 删除锁文件                                      │
│  2. 清理资源                                       │
│  3. 退出                                           │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 3.2 锁文件实现

```typescript
// src/server/lockfile.ts

import { readFileSync, writeFileSync, existsSync, unlinkSync } from 'fs'
import { join } from 'path'
import { platform } from 'os'

/**
 * 锁文件内容
 */
export interface LockfileContent {
  pid: number
  port?: number
  startedAt: number
  version: string
}

/**
 * 锁文件管理器
 */
export class Lockfile {
  private path: string
  private content: LockfileContent

  constructor(
    private name: string = 'claude-code',
    private dir?: string
  ) {
    this.path = join(
      dir ?? getDefaultLockDir(),
      `${name}.lock`
    )
  }

  /**
   * 尝试获取锁
   */
  tryAcquire(): boolean {
    // 检查锁文件是否存在
    if (existsSync(this.path)) {
      // 读取现有锁
      const existing = this.readLockfile()

      // 检查进程是否存活
      if (existing && isProcessRunning(existing.pid)) {
        // 进程存活，获取锁失败
        return false
      }

      // 进程不存在，清理旧锁
      this.cleanup()
    }

    // 创建新锁
    this.content = {
      pid: process.pid,
      port: getServerPort(),
      startedAt: Date.now(),
      version: VERSION,
    }

    this.writeLockfile()
    return true
  }

  /**
   * 释放锁
   */
  release(): void {
    if (existsSync(this.path)) {
      try {
        unlinkSync(this.path)
      } catch (error) {
        console.error('Failed to release lockfile:', error)
      }
    }
  }

  /**
   * 读取锁文件
   */
  private readLockfile(): LockfileContent | null {
    try {
      const content = readFileSync(this.path, 'utf-8')
      return JSON.parse(content)
    } catch {
      return null
    }
  }

  /**
   * 写入锁文件
   */
  private writeLockfile(): void {
    writeFileSync(this.path, JSON.stringify(this.content))
  }

  /**
   * 清理锁文件
   */
  private cleanup(): void {
    try {
      unlinkSync(this.path)
    } catch {
      // Ignore cleanup errors
    }
  }
}

/**
 * 获取默认锁目录
 */
function getDefaultLockDir(): string {
  if (platform() === 'win32') {
    return join(process.env.LOCALAPPDATA ?? '', 'Claude', 'run')
  }
  return join(process.env.HOME ?? '', '.claude', 'run')
}

/**
 * 检查进程是否存活
 */
function isProcessRunning(pid: number): boolean {
  try {
    process.kill(pid, 0)  // Signal 0 用于检查进程是否存在
    return true
  } catch {
    return false
  }
}
```

### 3.3 使用锁文件

```typescript
// 在 server.ts 中使用锁文件

async function main() {
  const lockfile = new Lockfile('claude-code-server')

  // 尝试获取锁
  if (!lockfile.tryAcquire()) {
    console.error('Another Claude Code Server is already running.')
    console.error('Use `claude server stop` to stop it first.')
    process.exit(1)
  }

  // 确保退出时释放锁
  process.on('exit', () => lockfile.release())
  process.on('SIGINT', () => {
    lockfile.release()
    process.exit(0)
  })

  // 启动服务器
  await startServer(config)
}
```

---

## 四、Daemon 守护进程（15分钟）

### 4.1 Daemon 架构

**Daemon 模式用于管理长时间运行的后台服务**

```
┌─────────────────────────────────────────────────────┐
│          Daemon 架构                                │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Supervisor (daemon):                              │
│  ┌──────────────────────────────────────────┐     │
│  │  - 启动/停止 Workers                     │     │
│  │  - 监控 Worker 状态                      │     │
│  │  - 自动重启崩溃的 Worker                 │     │
│  │  - 管理 Worker 生命周期                  │     │
│  └──────────────────────────────────────────┘     │
│         │                                            │
│         ▼                                            │
│  Workers:                                           │
│  ┌──────────────────────────────────────────┐     │
│  │  ┌────────┐ ┌────────┐ ┌────────┐       │     │
│  │  │Remote  │ │Remote  │ │Remote  │ ...   │     │
│  │  │Worker 1│ │Worker 2│ │Worker 3│       │     │
│  │  └────────┘ └────────┘ └────────┘       │     │
│  └──────────────────────────────────────────┘     │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 4.2 Daemon 主入口

```typescript
// src/daemon/main.ts

/**
 * Daemon 主入口
 * 启动和管理后台 Workers
 */

const EXIT_CODE_PERMANENT = 78  // 永久失败退出码

const BACKOFF_INITIAL_MS = 2_000
const BACKOFF_CAP_MS = 120_000
const BACKOFF_MULTIPLIER = 2
const MAX_RAPID_FAILURES = 5

interface WorkerState {
  kind: string
  process: ChildProcess | null
  backoffMs: number
  failureCount: number
  parked: boolean
  lastStartTime: number
}

/**
 * Daemon 主函数
 */
export async function daemonMain(args: string[]): Promise<void> {
  const subcommand = args[0] || 'start'

  switch (subcommand) {
    case 'start':
      await runSupervisor(args.slice(1))
      break
    case 'status':
      printStatus()
      break
    case 'stop':
      await stopDaemon()
      break
    case '--help':
    case '-h':
      printHelp()
      break
    default:
      console.error(`Unknown daemon subcommand: ${subcommand}`)
      printHelp()
      process.exit(1)
  }
}

/**
 * 运行 Supervisor
 */
async function runSupervisor(args: string[]): Promise<void> {
  const config = parseArgs(args)

  // 初始化 Worker 状态
  const workers: Map<string, WorkerState> = new Map()

  // 启动所有 Workers
  for (const workerKind of config.workers) {
    await startWorker(workers, workerKind, config)
  }

  // 主循环：监控 Worker 状态
  while (true) {
    for (const [name, state] of workers) {
      if (state.process?.exitCode !== null && !state.parked) {
        // Worker 退出
        await handleWorkerExit(workers, name, state, config)
      }
    }

    await sleep(1000)  // 每秒检查一次
  }
}
```

### 4.3 Worker 管理

```typescript
// Worker 启动和管理

/**
 * 启动 Worker
 */
async function startWorker(
  workers: Map<string, WorkerState>,
  kind: string,
  config: DaemonConfig
): Promise<void> {
  const workerState: WorkerState = {
    kind,
    process: null,
    backoffMs: BACKOFF_INITIAL_MS,
    failureCount: 0,
    parked: false,
    lastStartTime: Date.now(),
  }

  workers.set(kind, workerState)

  // 启动进程
  const process = spawn('claude', [
    'worker',
    kind,
    '--spawn-mode', config.spawnMode,
    '--capacity', String(config.capacity),
  ], {
    stdio: 'pipe',
    env: process.env,
  })

  workerState.process = process

  // 监听进程事件
  process.on('exit', (code) => {
    handleWorkerExit(kind, code)
  })

  process.stdout?.on('data', (data) => {
    logWorkerOutput(kind, data.toString())
  })
}

/**
 * 处理 Worker 退出
 */
async function handleWorkerExit(
  workers: Map<string, WorkerState>,
  name: string,
  state: WorkerState,
  config: DaemonConfig
): Promise<void> {
  const now = Date.now()
  const uptime = now - state.lastStartTime

  // 判断是否为快速失败
  if (uptime < 30_000) {  // 30 秒内退出
    state.failureCount++

    if (state.failureCount >= MAX_RAPID_FAILURES) {
      // 停止重启，进入 park 状态
      state.parked = true
      console.error(`Worker ${name} parked after ${MAX_RAPID_FAILURES} rapid failures`)
      return
    }
  } else {
    // 正常运行后退出，重置失败计数
    state.failureCount = 0
  }

  // 计算退避时间
  state.backoffMs = Math.min(
    state.backoffMs * BACKOFF_MULTIPLIER,
    BACKOFF_CAP_MS
  )

  console.log(`Worker ${name} exited, restarting in ${state.backoffMs}ms...`)

  // 等待退避时间后重启
  await sleep(state.backoffMs)
  await startWorker(workers, name, config)
}
```

---

## 五、远程调试接口（10分钟）

### 5.1 调试端点

```typescript
// 添加调试端点到 server.ts

const DEBUG_ENDPOINTS = {
  // 会话调试
  'GET /api/debug/sessions': handleDebugSessions,
  'GET /api/debug/sessions/:id': handleDebugSession,
  'GET /api/debug/sessions/:id/stack': handleDebugStack,

  // 性能调试
  'GET /api/debug/metrics': handleDebugMetrics,
  'GET /api/debug/profiler': handleDebugProfiler,

  // 内存调试
  'GET /api/debug/heap': handleDebugHeap,

  // 远程日志
  'GET /api/debug/logs': handleDebugLogs,
  'POST /api/debug/log-level': handleSetLogLevel,
}

/**
 * 获取会话堆栈信息
 */
async function handleDebugStack(
  req: IncomingMessage,
  res: ServerResponse,
  sessionManager: SessionManager
): Promise<void> {
  const sessionId = extractSessionId(req.url!)

  if (!sessionId) {
    res.statusCode = 400
    res.end(JSON.stringify({ error: 'Session ID required' }))
    return
  }

  const session = sessionManager.getSession(sessionId)
  if (!session?.process) {
    res.statusCode = 404
    res.end(JSON.stringify({ error: 'Session not found' }))
    return
  }

  // 向 Worker 发送调试命令
  const stack = await sendDebugCommand(session.process.pid!, 'stack')
  res.end(JSON.stringify({ stack }))
}
```

### 5.2 诊断命令

```typescript
// server 诊断端点

/**
 * 获取诊断信息
 */
async function handleDebugSessions(
  req: IncomingMessage,
  res: ServerResponse,
  sessionManager: SessionManager
): Promise<void> {
  const sessions = sessionManager.listSessions()

  const diagnostics = sessions.map(session => ({
    id: session.id,
    status: session.status,
    uptime: Date.now() - session.createdAt,
    lastActive: session.lastActive,
    workspaceDir: session.workspaceDir,
    pid: session.process?.pid,
  }))

  res.end(JSON.stringify({
    total: sessions.length,
    sessions: diagnostics,
    memory: process.memoryUsage(),
    uptime: process.uptime(),
  }))
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────────────────────┐
│            第73课 关键概念                           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ✅ Server 模式                                    │
│     - HTTP Server 实现                             │
│     - 会话管理器 SessionManager                    │
│     - 直接连接 DirectConnectManager                │
│                                                     │
│  ✅ 锁文件机制                                     │
│     - tryAcquire() / release()                    │
│     - 进程存活检测                                 │
│     - 跨平台支持                                   │
│                                                     │
│  ✅ Daemon 守护进程                                │
│     - Supervisor 主进程                           │
│     - Worker 生命周期管理                          │
│     - 后退策略和快速重启                          │
│                                                     │
│  ✅ 远程调试                                       │
│     - 调试端点                                    │
│     - 会话堆栈信息                                │
│     - 诊断接口                                    │
│                                                     │
│  ✅ 安全机制                                       │
│     - 认证令牌                                    │
│     - CORS 配置                                   │
│     - 审计日志                                    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 参考资源

- **源码文件**: `src/server/`, `src/daemon/`
- **相关课时**: 第72课 Web Bridge 与远程控制架构
