# 第X课：MCP Server 连接状态管理

**课时长度**：约50分钟

---

## 一、连接状态概述（10分钟）

### 1.1 为什么需要状态管理？

**MCP Server 可能处于多种状态，需要统一管理。**

```
┌─────────────────────────────────────────────────────┐
│  MCP Server 连接状态                                    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─────────┐                                        │
│  │ Pending │ ← 连接中                              │
│  └────┬────┘                                        │
│       ↓                                             │
│  ┌────┴────┐                                        │
│  │Connected│ ← 正常工作                            │
│  └────┬────┘                                        │
│       ↓                                             │
│  ┌────┴────┐     ┌─────────┐     ┌──────────┐    │
│  │  Failed  │────►│ NeedsAuth│────►│  Pending │    │
│  └─────────┘     └─────────┘     └──────────┘     │
│       ↓                ↓                            │
│  ┌────┴────┐     ┌────┴────┐                      │
│  │ Disabled │     │  等待认证 │                      │
│  └─────────┘     └─────────┘                      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB 中的连接状态类型

```typescript
// 连接状态类型定义

type MCPServerConnection =
  | {
      type: 'connected'
      client: McpClient
      tools: McpServerTools
      connectedAt: number
    }
  | {
      type: 'failed'
      error: Error
      failedAt: number
      retryCount: number
    }
  | {
      type: 'needs_auth'
      authMethod: 'oauth' | 'xaa'
      authUrl?: string
      pendingSince: number
    }
  | {
      type: 'pending'
      connectionPromise: Promise<McpClient>
    }
  | {
      type: 'disabled'
      reason: string
      disabledAt: number
    }
```

---

## 二、状态转换机制（15分钟）

### 2.1 状态机定义

```typescript
// 状态机

type ConnectionState = 'pending' | 'connected' | 'failed' | 'needs_auth' | 'disabled'

type ConnectionEvent =
  | 'connect'
  | 'connected'
  | 'auth_required'
  | 'auth_completed'
  | 'error'
  | 'disable'
  | 'retry'
  | 'reset'

// 状态转换表
const CONNECTION_TRANSITIONS: Record<ConnectionState, Partial<Record<ConnectionEvent, ConnectionState>>> = {
  pending: {
    connected: 'connected',
    auth_required: 'needs_auth',
    error: 'failed',
    disable: 'disabled',
  },
  connected: {
    auth_required: 'needs_auth',
    error: 'failed',
    disable: 'disabled',
  },
  needs_auth: {
    auth_completed: 'pending',  // 返回 pending 重新连接
    error: 'failed',
    disable: 'disabled',
  },
  failed: {
    retry: 'pending',
    disable: 'disabled',
  },
  disabled: {
    reset: 'pending',
  },
}
```

### 2.2 状态管理器实现

```typescript
// 连接状态管理器

class ConnectionStateManager {
  private connections: Map<string, MCPServerConnection> = new Map()

  // 设置连接状态
  setConnection(serverKey: string, connection: MCPServerConnection): void {
    const previous = this.connections.get(serverKey)
    this.connections.set(serverKey, connection)

    // 触发钩子
    this.emitStateChange(serverKey, previous?.type, connection.type)
  }

  // 获取连接状态
  getConnection(serverKey: string): MCPServerConnection | undefined {
    return this.connections.get(serverKey)
  }

  // 获取所有连接状态
  getAllConnections(): Map<string, MCPServerConnection> {
    return new Map(this.connections)
  }

  // 状态转换
  transition(
    serverKey: string,
    event: ConnectionEvent,
  ): ConnectionState | null {
    const current = this.connections.get(serverKey)
    if (!current) return null

    const nextState = CONNECTION_TRANSITIONS[current.type]?.[event]
    if (!nextState) return null

    // 执行转换
    this.setConnection(serverKey, {
      ...current,
      type: nextState,
    } as MCPServerConnection)

    return nextState
  }

  // 监听状态变化
  onStateChange(
    callback: (serverKey: string, from: ConnectionState, to: ConnectionState) => void
  ): () => void {
    this.listeners.push(callback)
    return () => {
      this.listeners = this.listeners.filter(cb => cb !== callback)
    }
  }
}
```

### 2.3 连接生命周期

```typescript
// 连接生命周期

interface ConnectionLifecycle {
  // 1. 初始化
  initialize: {
    step: 'load_config',
    action: '从 mcp.json 加载服务器配置',
  }

  // 2. 启动连接
  connect: {
    step: 'create_client',
    action: '创建 MCP 客户端实例',
  }

  // 3. 握手
  handshake: {
    step: 'initialize',
    action: '发送 initialize 请求，交换能力',
  }

  // 4. 工具发现
  discover: {
    step: 'tools/list',
    action: '获取可用工具列表',
  }

  // 5. 就绪
  ready: {
    step: 'connected',
    action: '开始处理请求',
  }
}

// 生命周期钩子
class LifecycleHooks {
  onBeforeConnect(serverKey: string): void {
    console.log(`[Lifecycle] 准备连接 ${serverKey}`)
  }

  onConnected(serverKey: string, tools: McpServerTools): void {
    console.log(`[Lifecycle] 已连接 ${serverKey}，发现 ${tools.length} 个工具`)
    analytics.track('mcp_connected', { serverKey, toolCount: tools.length })
  }

  onDisconnected(serverKey: string, reason: string): void {
    console.log(`[Lifecycle] ${serverKey} 断开连接: ${reason}`)
  }

  onAuthRequired(serverKey: string, authUrl: string): void {
    console.log(`[Lifecycle] ${serverKey} 需要认证`)
  }

  onError(serverKey: string, error: Error): void {
    console.error(`[Lifecycle] ${serverKey} 错误:`, error)
    analytics.track('mcp_error', { serverKey, error: error.message })
  }
}
```

---

## 三、连接池管理（15分钟）

### 3.1 为什么需要连接池？

```
┌─────────────────────────────────────────────────────┐
│  连接池的优势                                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 资源复用                                         │
│     • 避免重复创建连接                               │
│     • 减少网络开销                                  │
│                                                     │
│  2. 并发控制                                         │
│     • 限制最大连接数                               │
│     • 防止资源耗尽                                 │
│                                                     │
│  3. 故障隔离                                         │
│     • 单个服务器故障不影响其他                     │
│                                                     │
│  4. 自动重连                                         │
│     • 检测连接断开                                 │
│     • 自动重试                                     │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 3.2 连接池实现

```typescript
// 连接池

interface ConnectionPoolConfig {
  maxConnections: number           // 最大连接数
  maxConnectionsPerServer: number  // 每个服务器最大连接数
  connectionTimeout: number        // 连接超时 (ms)
  idleTimeout: number             // 空闲超时 (ms)
  maxRetries: number              // 最大重试次数
}

class ConnectionPool {
  private pools: Map<string, McpClient[]> = new Map()
  private waiting: Map<string, Promise<McpClient>[]> = new Map()
  private config: ConnectionPoolConfig

  // 获取连接
  async acquire(serverKey: string): Promise<McpClient> {
    const available = this.pools.get(serverKey) ?? []

    // 1. 有可用连接
    if (available.length > 0) {
      return available.pop()!
    }

    // 2. 未达到最大连接数
    const currentCount = this.getConnectionCount(serverKey)
    if (currentCount < this.config.maxConnectionsPerServer) {
      return await this.createConnection(serverKey)
    }

    // 3. 等待可用连接
    return await this.waitForConnection(serverKey)
  }

  // 释放连接
  release(serverKey: string, client: McpClient): void {
    const available = this.pools.get(serverKey) ?? []

    // 检查连接是否有效
    if (this.isConnectionValid(client)) {
      available.push(client)
      this.pools.set(serverKey, available)

      // 唤醒等待者
      this.notifyWaiter(serverKey)
    }
  }

  // 关闭连接池
  async close(): Promise<void> {
    for (const [_, clients] of this.pools) {
      for (const client of clients) {
        await client.close()
      }
    }
    this.pools.clear()
    this.waiting.clear()
  }
}
```

### 3.3 连接健康检查

```typescript
// 健康检查

class HealthChecker {
  private intervalId: NodeJS.Timeout | null = null

  // 启动健康检查
  start(intervalMs: number = 30000): void {
    this.intervalId = setInterval(() => {
      this.checkAllConnections()
    }, intervalMs)
  }

  // 检查所有连接
  async checkAllConnections(): Promise<void> {
    const connections = stateManager.getAllConnections()

    for (const [serverKey, connection] of connections) {
      if (connection.type === 'connected') {
        await this.checkConnection(serverKey, connection.client)
      }
    }
  }

  // 检查单个连接
  async checkConnection(
    serverKey: string,
    client: McpClient,
  ): Promise<boolean> {
    try {
      // 发送 ping 请求
      const response = await client.request({
        method: 'ping',
        params: {},
      })

      if (response.type === 'pong') {
        return true
      }
    } catch (error) {
      // 连接已断开
      console.warn(`[Health] ${serverKey} 健康检查失败:`, error)
      await this.handleUnhealthyConnection(serverKey)
    }

    return false
  }

  // 处理不健康连接
  async handleUnhealthyConnection(serverKey: string): Promise<void> {
    // 1. 标记为失败
    stateManager.setConnection(serverKey, {
      type: 'failed',
      error: new Error('健康检查失败'),
      failedAt: Date.now(),
      retryCount: 0,
    })

    // 2. 尝试重连
    await reconnectionManager.scheduleReconnect(serverKey)
  }
}
```

---

## 四、重连策略（10分钟）

### 4.1 指数退避

```typescript
// 重连策略

interface ReconnectConfig {
  initialDelay: number    // 初始延迟 (ms)
  maxDelay: number        // 最大延迟 (ms)
  maxAttempts: number    // 最大重试次数
  factor: number          // 退避因子
}

const RECONNECT_STRATEGY: ReconnectConfig = {
  initialDelay: 1000,
  maxDelay: 60000,
  maxAttempts: 5,
  factor: 2,
}

// 计算下次重连延迟
function calculateBackoff(attempt: number, config: ReconnectConfig): number {
  const delay = Math.min(
    config.initialDelay * Math.pow(config.factor, attempt),
    config.maxDelay,
  )
  // 添加随机抖动
  return delay * (0.5 + Math.random() * 0.5)
}

// 重连管理器
class ReconnectionManager {
  private timers: Map<string, NodeJS.Timeout> = new Map()

  async scheduleReconnect(
    serverKey: string,
    attempt: number = 0,
  ): Promise<void> {
    // 1. 检查是否超过最大重试次数
    if (attempt >= RECONNECT_STRATEGY.maxAttempts) {
      console.error(`[Reconnect] ${serverKey} 达到最大重试次数`)
      stateManager.setConnection(serverKey, {
        type: 'disabled',
        reason: '重试次数耗尽',
        disabledAt: Date.now(),
      })
      return
    }

    // 2. 计算延迟
    const delay = calculateBackoff(attempt, RECONNECT_STRATEGY)
    console.log(`[Reconnect] ${serverKey} ${delay}ms 后重试 (attempt ${attempt + 1})`)

    // 3. 调度重连
    const timerId = setTimeout(async () => {
      this.timers.delete(serverKey)
      await this.reconnect(serverKey, attempt + 1)
    }, delay)

    this.timers.set(serverKey, timerId)
  }

  // 执行重连
  private async reconnect(
    serverKey: string,
    attempt: number,
  ): Promise<void> {
    stateManager.setConnection(serverKey, {
      type: 'pending',
      connectionPromise: mcpManager.connect(serverKey),
    })

    try {
      await mcpManager.connect(serverKey)
      console.log(`[Reconnect] ${serverKey} 重连成功`)
    } catch (error) {
      console.error(`[Reconnect] ${serverKey} 重连失败:`, error)
      await this.scheduleReconnect(serverKey, attempt)
    }
  }

  // 取消重连
  cancelReconnect(serverKey: string): void {
    const timer = this.timers.get(serverKey)
    if (timer) {
      clearTimeout(timer)
      this.timers.delete(serverKey)
    }
  }
}
```

### 4.2 断线检测

```typescript
// 断线检测

class DisconnectDetector {
  // 检测方法 1: 心跳
  startHeartbeat(serverKey: string, client: McpClient): void {
    const intervalId = setInterval(async () => {
      try {
        await client.ping()
      } catch (error) {
        this.handleDisconnect(serverKey, error)
      }
    }, 30000)  // 30秒心跳

    client.on('close', () => {
      clearInterval(intervalId)
      this.handleDisconnect(serverKey, new Error('连接关闭'))
    })
  }

  // 检测方法 2: 事件监听
  setupEventListeners(serverKey: string, client: McpClient): void {
    client.on('error', (error) => {
      this.handleDisconnect(serverKey, error)
    })

    client.on('close', () => {
      this.handleDisconnect(serverKey, new Error('连接关闭'))
    })

    client.on('timeout', () => {
      this.handleDisconnect(serverKey, new Error('连接超时'))
    })
  }

  private async handleDisconnect(
    serverKey: string,
    error: Error,
  ): Promise<void> {
    console.warn(`[Disconnect] ${serverKey} 断开连接`)

    // 标记为失败
    stateManager.setConnection(serverKey, {
      type: 'failed',
      error,
      failedAt: Date.now(),
      retryCount: 0,
    })

    // 触发重连
    await reconnectionManager.scheduleReconnect(serverKey)
  }
}
```

---

## 五、状态持久化（可选内容）

### 5.1 状态快照

```typescript
// 状态持久化

interface ConnectionSnapshot {
  timestamp: number
  connections: Array<{
    serverKey: string
    type: MCPServerConnection['type']
    connectedAt?: number
    failedAt?: number
    error?: string
  }>
}

// 保存状态快照
async function saveConnectionSnapshot(
  path: string,
  connections: Map<string, MCPServerConnection>,
): Promise<void> {
  const snapshot: ConnectionSnapshot = {
    timestamp: Date.now(),
    connections: Array.from(connections.entries()).map(
      ([serverKey, conn]) => ({
        serverKey,
        type: conn.type,
        connectedAt: conn.type === 'connected' ? conn.connectedAt : undefined,
        failedAt: conn.type === 'failed' ? conn.failedAt : undefined,
        error: conn.type === 'failed' ? conn.error.message : undefined,
      }),
    ),
  }

  await writeFile(path, JSON.stringify(snapshot, null, 2))
}

// 恢复状态
async function restoreConnectionSnapshot(
  path: string,
): Promise<Array<[string, MCPServerConnection]>> {
  const data = await readFile(path)
  const snapshot: ConnectionSnapshot = JSON.parse(data)

  return snapshot.connections.map(conn => {
    const connection: MCPServerConnection = {
      type: conn.type,
    } as MCPServerConnection

    if (conn.type === 'connected' && conn.connectedAt) {
      connection.connectedAt = conn.connectedAt
    }

    if (conn.type === 'failed' && conn.failedAt && conn.error) {
      connection.error = new Error(conn.error)
      connection.failedAt = conn.failedAt
    }

    return [conn.serverKey, connection]
  })
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ 连接状态类型                  │
│ ✅ 状态转换机制              │
│ ✅ 连接池管理               │
│ ✅ 健康检查              │
│ ✅ 重连策略            │
└─────────────────────────────────────┘

连接状态管理要点：
┌─────────────────────────────────────┐
│  1. 五种状态：pending/connected/   │
│     failed/needs_auth/disabled      │
│  2. 状态机控制转换            │
│  3. 连接池复用资源          │
│  4. 健康检查保证可用      │
│  5. 指数退避重连策略    │
└─────────────────────────────────────┘
```

---

*第X课完成*
