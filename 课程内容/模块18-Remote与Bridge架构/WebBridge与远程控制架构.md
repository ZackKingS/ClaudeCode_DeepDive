# 第72课：Web Bridge 与远程控制架构

**课时长度**：约55分钟

---

## 一、Web Bridge 概述（10分钟）

### 1.1 什么是 Web Bridge？

**Web Bridge 是 Claude Code 的远程控制核心模块**，允许用户通过 Web 界面远程控制和监控 Claude Code 的运行。

```
┌─────────────────────────────────────────────────────┐
│          Web Bridge 架构图                            │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─────────────┐      WebSocket      ┌─────────────┐ │
│  │ Claude Code │◄──────────────────►│  Web UI     │ │
│  │  (CLI)     │                    │  Dashboard  │ │
│  └──────┬──────┘                    └──────┬──────┘ │
│         │                                  │         │
│         │  ┌─────────────────────────────┐ │         │
│         │  │      Web Bridge           │ │         │
│         │  │  ┌─────────────────────┐  │ │         │
│         │  │  │ BridgeMain         │  │ │         │
│         │  │  │ BridgeApi         │  │ │         │
│         │  │  │ SessionRunner     │  │ │         │
│         │  │  │ WebSocket Client  │  │ │         │
│         │  │  └─────────────────────┘  │ │         │
│         │  └─────────────────────────────┘ │         │
│         │                                  │         │
│         ▼                                  ▼         │
│  ┌─────────────────────────────────────────────────┐ │
│  │              Claude AI Cloud                    │ │
│  └─────────────────────────────────────────────────┘ │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Web Bridge 的核心能力

| 功能 | 描述 |
|------|------|
| **远程控制** | 通过 Web 界面发送命令到 Claude Code |
| **状态同步** | 实时同步 CLI 运行状态到 Web |
| **会话管理** | 创建、管理多个远程会话 |
| **权限桥接** | 跨渠道权限传递和控制 |
| **监控诊断** | Web 端查看诊断信息和日志 |

### 1.3 Bridge vs Remote

```
┌─────────────────────────────────────────────────────┐
│          Bridge vs Remote 架构对比                    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Bridge (Web Bridge):                              │
│  ┌──────────────────────────────────────────┐     │
│  │  Web UI ←→ Claude Code Cloud ←→ CLI      │     │
│  │         (远程控制模式)                      │     │
│  └──────────────────────────────────────────┘     │
│                                                     │
│  Remote (Remote Session):                           │
│  ┌──────────────────────────────────────────┐     │
│  │  CLI A ←──────── SSH ──────────→ CLI B   │     │
│  │         (真正的远程会话)                    │     │
│  └──────────────────────────────────────────┘     │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 二、核心架构（15分钟）

### 2.1 Bridge 模块结构

**【关键】bridge 模块包含 35+ 个文件，是 Claude Code 最大的模块之一**

```typescript
// src/bridge/ 目录结构

export const BRIDGE_FILES = {
  // 核心文件
  'bridgeMain.ts',           // Bridge 主入口
  'bridgeApi.ts',           // API 客户端
  'bridgeConfig.ts',        // 配置管理
  'bridgeEnabled.ts',       // 功能开关

  // 会话管理
  'sessionRunner.ts',       // 会话运行器
  'sessionIdCompat.ts',     // 会话 ID 兼容性
  'createSession.ts',       // 会话创建

  // WebSocket 通信
  'SessionsWebSocket.ts',   // WebSocket 管理
  'bridgeMessaging.ts',     // 消息处理
  'inboundMessages.ts',     // 入站消息

  // 安全和认证
  'jwtUtils.ts',            // JWT 工具
  'trustedDevice.ts',       // 信任设备
  'workSecret.ts',          // 工作密钥

  // 权限
  'bridgePermissionCallbacks.ts',  // 权限回调
  'remoteBridgeCore.ts',    // 核心桥接逻辑

  // UI 和诊断
  'bridgeUI.ts',           // UI 组件
  'bridgeStatusUtil.ts',    // 状态工具
  'rcDebugLog.ts',         // 调试日志

  // 附件和文件
  'inboundAttachments.ts',  // 附件处理

  // 更多...
}
```

### 2.2 Bridge 主入口

```typescript
// src/bridge/bridgeMain.ts

import { randomUUID } from 'crypto'
import { createBridgeApiClient } from './bridgeApi.js'
import { createBridgeLogger } from './bridgeUI.js'
import { createTokenRefreshScheduler } from './jwtUtils.js'

export type BackoffConfig = {
  initialDelayMs: number
  maxDelayMs: number
  multiplier: number
}

/**
 * Bridge 主入口
 * 初始化并启动 Web Bridge 连接
 */
export async function bridgeMain(args: BridgeArgs): Promise<void> {
  // 1. 解析配置
  const config = parseBridgeConfig(args)

  // 2. 创建 API 客户端
  const apiClient = createBridgeApiClient(config)

  // 3. 创建日志记录器
  const logger = createBridgeLogger(config.verbose)

  // 4. JWT 令牌管理
  const tokenScheduler = createTokenRefreshScheduler(apiClient)

  // 5. 启动 WebSocket 连接
  const wsConnection = await establishWebSocketConnection(config, logger)

  // 6. 初始化会话运行器
  const sessionRunner = createSessionRunner({
    apiClient,
    wsConnection,
    logger,
    config,
  })

  // 7. 启动主循环
  await runMainLoop(sessionRunner, wsConnection, logger)
}
```

### 2.3 WebSocket 连接管理

```typescript
// src/bridge/SessionsWebSocket.ts

/**
 * WebSocket 连接管理
 */
export class SessionsWebSocket {
  private socket: WebSocket | null = null
  private reconnectAttempts = 0
  private heartbeatInterval: NodeJS.Timeout | null = null

  constructor(
    private config: WebSocketConfig,
    private handlers: MessageHandlers
  ) {}

  /**
   * 建立 WebSocket 连接
   */
  async connect(): Promise<void> {
    const url = this.buildWebSocketUrl()

    this.socket = new WebSocket(url, {
      headers: {
        Authorization: `Bearer ${this.config.token}`,
        'X-Session-Id': this.config.sessionId,
      },
    })

    this.setupEventHandlers()
    this.startHeartbeat()
  }

  /**
   * 发送消息
   */
  send(message: BridgeMessage): void {
    if (this.socket?.readyState === WebSocket.OPEN) {
      this.socket.send(JSON.stringify(message))
    } else {
      // 队列消息，等待重连
      this.queueMessage(message)
    }
  }

  /**
   * 断开连接
   */
  disconnect(): void {
    this.stopHeartbeat()
    this.socket?.close()
    this.socket = null
  }

  /**
   * 重连逻辑
   */
  private async reconnect(): Promise<void> {
    const delay = calculateBackoff(
      this.reconnectAttempts,
      this.config.backoff
    )

    await sleep(delay)
    this.reconnectAttempts++

    try {
      await this.connect()
      this.reconnectAttempts = 0
    } catch (error) {
      await this.reconnect()
    }
  }
}
```

---

## 三、认证与会话管理（15分钟）

### 3.1 JWT 认证机制

**【关键】JWT 用于 Bridge 的身份认证和会话验证**

```typescript
// src/bridge/jwtUtils.ts

import jwt from 'jsonwebtoken'

/**
 * JWT 载荷结构
 */
export interface BridgeJWTPayload {
  // 标准声明
  sub: string           // 用户 ID
  iat: number          // 签发时间
  exp: number          // 过期时间

  // Bridge 特定
  sessionId: string    // 会话 ID
  permissions: string[] // 权限列表
  deviceId: string     // 设备 ID
}

/**
 * 创建 Token 刷新调度器
 */
export function createTokenRefreshScheduler(
  apiClient: BridgeApiClient
): TokenRefreshScheduler {
  let refreshTimer: NodeJS.Timeout | null = null

  return {
    /**
     * 启动刷新调度
     */
    start(token: string): void {
      const payload = jwt.decode(token) as BridgeJWTPayload
      const expiresIn = payload.exp * 1000 - Date.now()

      // 提前 5 分钟刷新
      const refreshIn = Math.max(expiresIn - 5 * 60 * 1000, 0)

      refreshTimer = setTimeout(async () => {
        try {
          const newToken = await apiClient.refreshToken()
          this.start(newToken) // 递归刷新
        } catch (error) {
          // 刷新失败，通知用户重新登录
          handleRefreshFailure(error)
        }
      }, refreshIn)
    },

    /**
     * 停止刷新
     */
    stop(): void {
      if (refreshTimer) {
        clearTimeout(refreshTimer)
        refreshTimer = null
      }
    },
  }
}

/**
 * 验证 JWT 令牌
 */
export function verifyToken(
  token: string,
  secret: string
): BridgeJWTPayload | null {
  try {
    return jwt.verify(token, secret) as BridgeJWTPayload
  } catch {
    return null
  }
}
```

### 3.2 信任设备机制

```typescript
// src/bridge/trustedDevice.ts

/**
 * 信任设备管理
 */

export interface TrustedDevice {
  deviceId: string
  deviceName: string
  addedAt: number
  lastUsed: number
  publicKey: string
}

/**
 * 获取信任设备令牌
 */
export async function getTrustedDeviceToken(): Promise<string | null> {
  const keychain = await getKeychain()

  // 尝试从钥匙串获取
  const token = await keychain.get('claude_bridge_device_token')

  if (token) {
    // 验证 token 是否过期
    if (isTokenExpired(token)) {
      // 尝试刷新
      return await refreshDeviceToken(token)
    }
    return token
  }

  return null
}

/**
 * 注册新设备
 */
export async function registerDevice(
  name: string,
  publicKey: string
): Promise<TrustedDevice> {
  const deviceId = generateDeviceId()

  const device: TrustedDevice = {
    deviceId,
    deviceName: name,
    addedAt: Date.now(),
    lastUsed: Date.now(),
    publicKey,
  }

  // 保存到钥匙串
  await saveDeviceInfo(device)

  // 注册到服务器
  await apiClient.registerDevice(device)

  return device
}
```

### 3.3 会话创建和管理

```typescript
// src/bridge/createSession.ts

/**
 * 创建新的 Bridge 会话
 */

export interface SessionCreateOptions {
  workspaceUrl: string
  permissions: Permission[]
  env?: Record<string, string>
}

export interface SessionHandle {
  sessionId: string
  secret: string
  status: SessionStatus
}

/**
 * 创建新会话
 */
export async function createSession(
  options: SessionCreateOptions
): Promise<SessionHandle> {
  // 1. 生成会话 ID 和密钥
  const sessionId = generateSessionId()
  const secret = generateSessionSecret()

  // 2. 创建会话请求
  const response = await bridgeApiClient.createSession({
    id: sessionId,
    secret,
    workspaceUrl: options.workspaceUrl,
    permissions: options.permissions,
    env: options.env,
  })

  // 3. 返回会话句柄
  return {
    sessionId: response.id,
    secret: response.secret,
    status: 'created',
  }
}

/**
 * 连接到现有会话
 */
export async function connectToSession(
  sessionId: string,
  secret: string
): Promise<SessionHandle> {
  const response = await bridgeApiClient.connectSession({
    id: sessionId,
    secret,
  })

  return {
    sessionId: response.id,
    secret: response.secret,
    status: response.status,
  }
}
```

---

## 四、消息通信机制（10分钟）

### 4.1 消息类型

```typescript
// src/bridge/types.ts

/**
 * Bridge 消息类型
 */

export type BridgeMessageType =
  // 控制消息
  | 'session.start'
  | 'session.stop'
  | 'session.status'

  // 输入消息
  | 'input.command'
  | 'input.attachment'
  | 'input.approval'

  // 输出消息
  | 'output.message'
  | 'output.tool_use'
  | 'output.error'

  // 状态消息
  | 'status.heartbeat'
  | 'status.progress'

  // 权限消息
  | 'permission.request'
  | 'permission.response'

export interface BridgeMessage {
  type: BridgeMessageType
  sessionId: string
  timestamp: number
  payload: unknown
  correlationId?: string
}

// 输出消息示例
export interface OutputMessage extends BridgeMessage {
  type: 'output.message'
  payload: {
    content: string
    type: 'text' | 'tool_call' | 'tool_result'
    metadata?: Record<string, unknown>
  }
}

// 权限请求消息
export interface PermissionRequest extends BridgeMessage {
  type: 'permission.request'
  payload: {
    tool: string
    args: unknown
    reason: string
    riskLevel: 'low' | 'medium' | 'high'
  }
}
```

### 4.2 入站消息处理

```typescript
// src/bridge/inboundMessages.ts

/**
 * 处理来自 Web 界面的消息
 */

export class InboundMessageHandler {
  constructor(
    private sessionRunner: SessionRunner,
    private handlers: HandlerMap
  ) {}

  /**
   * 处理消息
   */
  async handle(message: BridgeMessage): Promise<void> {
    switch (message.type) {
      case 'input.command':
        await this.handleCommand(message as CommandMessage)
        break

      case 'input.attachment':
        await this.handleAttachment(message as AttachmentMessage)
        break

      case 'input.approval':
        await this.handleApproval(message as ApprovalMessage)
        break

      case 'session.stop':
        await this.handleStop(message)
        break

      default:
        await this.handlers.unknown?.(message)
    }
  }

  /**
   * 处理命令消息
   */
  private async handleCommand(message: CommandMessage): Promise<void> {
    const { command, args } = message.payload

    await this.sessionRunner.executeCommand({
      command,
      args,
      correlationId: message.correlationId,
    })
  }

  /**
   * 处理附件
   */
  private async handleAttachment(message: AttachmentMessage): Promise<void> {
    const { files } = message.payload

    for (const file of files) {
      await this.sessionRunner.receiveAttachment(file)
    }
  }

  /**
   * 处理权限批准
   */
  private async handleApproval(message: ApprovalMessage): Promise<void> {
    const { requestId, approved } = message.payload

    await this.sessionRunner.handlePermissionResponse(requestId, approved)
  }
}
```

### 4.3 消息队列和背压

```typescript
// src/bridge/bridgeMessaging.ts

/**
 * Bridge 消息队列
 */

export class MessageQueue {
  private queue: BridgeMessage[] = []
  private processing = false
  private highWaterMark = 1000
  private lowWaterMark = 100

  /**
   * 入队消息
   */
  enqueue(message: BridgeMessage): void {
    this.queue.push(message)

    // 检查高水位
    if (this.queue.length > this.highWaterMark) {
      this.notifyBackPressure(true)
    }
  }

  /**
   * 出队消息
   */
  dequeue(): BridgeMessage | undefined {
    return this.queue.shift()
  }

  /**
   * 批量处理
   */
  async processBatch(
    processor: (messages: BridgeMessage[]) => Promise<void>
  ): Promise<void> {
    if (this.processing) return
    this.processing = true

    try {
      while (this.queue.length > 0) {
        const batch = this.queue.splice(0, 100)
        await processor(batch)
      }

      // 检查低水位
      if (this.queue.length < this.lowWaterMark) {
        this.notifyBackPressure(false)
      }
    } finally {
      this.processing = false
    }
  }
}
```

---

## 五、安全考虑（10分钟）

### 5.1 安全架构

```
┌─────────────────────────────────────────────────────┐
│          Bridge 安全架构                              │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 传输安全                                        │
│     └─→ TLS 加密 + WSS (WebSocket Secure)          │
│                                                     │
│  2. 认证                                           │
│     ├─→ JWT 令牌                                   │
│     ├─→ 设备信任                                   │
│     └─→ 会话密钥                                   │
│                                                     │
│  3. 权限控制                                        │
│     ├─→ 细粒度权限                                 │
│     ├─→ 权限桥接                                   │
│     └─→ 操作审计                                   │
│                                                     │
│  4. 数据保护                                        │
│     ├─→ 敏感信息过滤                               │
│     ├─→ 日志脱敏                                   │
│     └─→ 附件安全                                   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 5.2 权限桥接

```typescript
// src/bridge/bridgePermissionCallbacks.ts

/**
 * 权限桥接
 * 将 Web 界面的权限决策传递到 CLI
 */

export interface PermissionBridgeCallbacks {
  /**
   * 请求用户批准
   */
  requestApproval: (
    request: PermissionRequest
  ) => Promise<PermissionResponse>

  /**
   * 权限决策回调
   */
  onPermissionDecision: (
    decision: PermissionDecision
  ) => void
}

/**
 * 创建权限桥接
 */
export function createPermissionBridge(
  webSocket: SessionsWebSocket,
  options: PermissionBridgeOptions
): PermissionBridgeCallbacks {
  return {
    async requestApproval(request) {
      // 发送权限请求到 Web 界面
      const response = await sendWithResponse<PermissionResponse>(
        webSocket,
        {
          type: 'permission.request',
          payload: request,
        },
        options.timeout
      )

      return response
    },

    onPermissionDecision(decision) {
      // 记录权限决策
      logPermissionDecision(decision)

      // 如果需要，更新本地权限缓存
      if (decision.remember) {
        updateLocalPermissionCache(decision)
      }
    },
  }
}
```

### 5.3 审计日志

```typescript
// src/bridge/bridgeDebug.ts

/**
 * Bridge 审计日志
 */

export interface AuditLogEntry {
  timestamp: number
  action: AuditAction
  userId: string
  sessionId: string
  details: Record<string, unknown>
  ipAddress?: string
}

export type AuditAction =
  | 'session.created'
  | 'session.connected'
  | 'session.disconnected'
  | 'command.executed'
  | 'permission.granted'
  | 'permission.denied'
  | 'attachment.uploaded'
  | 'error.occurred'

/**
 * 记录审计日志
 */
export function logAudit(entry: AuditLogEntry): void {
  // 本地记录
  console.log(`[AUDIT] ${entry.action}`, entry)

  // 发送到审计服务
  sendToAuditService(entry).catch(error => {
    // 审计失败不影响主流程
    console.error('Failed to send audit log:', error)
  })
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────────────────────┐
│            第72课 关键概念                           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ✅ Web Bridge 架构                                 │
│     - CLI ↔ WebSocket ↔ Web UI                    │
│     - 远程控制核心模块                              │
│     - 35+ 文件的大型模块                           │
│                                                     │
│  ✅ 核心组件                                       │
│     - bridgeMain.ts: 主入口                        │
│     - SessionsWebSocket.ts: WebSocket 管理         │
│     - bridgeApi.ts: API 客户端                     │
│                                                     │
│  ✅ 认证与会话                                     │
│     - JWT 令牌认证                                 │
│     - 信任设备机制                                 │
│     - 会话创建和连接                               │
│                                                     │
│  ✅ 消息通信                                       │
│     - BridgeMessage 类型                           │
│     - 入站消息处理器                               │
│     - 消息队列和背压                               │
│                                                     │
│  ✅ 安全机制                                       │
│     - TLS + WSS 传输加密                          │
│     - 权限桥接                                     │
│     - 审计日志                                     │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 参考资源

- **源码文件**: `src/bridge/`, `src/remote/`
- **相关课时**: 第73课 Direct Connect 与 Server 模式
