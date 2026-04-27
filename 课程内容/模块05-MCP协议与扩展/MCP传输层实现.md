# 第X课：MCP 传输层实现

**课时长度**：约60分钟

---

## 一、传输层概述（10分钟）

### 1.1 为什么需要多种传输层？

**MCP Server 可以部署在不同环境，需要适配不同通信协议。**

```
┌─────────────────────────────────────────────────────┐
│  MCP 传输层类型                                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌──────────────────────────────────────────────┐  │
│  │                 MCP Server                     │  │
│  └──────────────────────────────────────────────┘  │
│                                                     │
│         ▲              ▲              ▲           │
│         │              │              │           │
│    ┌────┴────┐   ┌────┴────┐   ┌────┴────┐      │
│    │  stdio   │   │   SSE   │   │ HTTP/WebSocket │   │
│    │ 本地进程 │   │  HTTP流 │   │   远程服务     │   │
│    └─────────┘   └─────────┘   └─────────────┘      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB 支持的传输类型

```typescript
// 传输层类型

const TRANSPORT_TYPES = {
  // 1. stdio - 本地子进程通信
  stdio: {
    description: '标准输入输出，用于本地进程',
    protocol: 'stdio',
  },

  // 2. SSE - Server-Sent Events
  sse: {
    description: 'HTTP 长连接，服务器推送事件',
    protocol: 'HTTP/SSE',
  },

  // 3. HTTP - 轮询或 Webhook
  http: {
    description: 'HTTP 请求响应模式',
    protocol: 'HTTP',
  },

  // 4. WebSocket - 双向实时通信
  websocket: {
    description: 'WebSocket 双向通信',
    protocol: 'ws/wss',
  },

  // 5. SDK - SDK 内置传输
  sdk: {
    description: '官方 SDK 封装',
    protocol: 'SDK',
  },

  // 6. claudeai-proxy - Claude AI 代理
  claudeaiProxy: {
    description: 'Anthropic 官方代理服务',
    protocol: 'HTTPS',
  },
}
```

---

## 二、Stdio 传输（15分钟）

### 2.1 Stdio 原理

```
┌─────────────────────────────────────────────────────┐
│  Stdio 通信原理                                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Claude Code                                       │
│      │                                              │
│      │  spawn('node', ['server.js'])                │
│      ↓                                              │
│  ┌─────────────────────────────────────────────┐   │
│  │           Parent Process                      │   │
│  │                                              │   │
│  │    stdin ──────────────►  server.js          │   │
│  │                   (JSON-RPC Request)         │   │
│  │                                              │   │
│  │    stdout ◄──────────────  server.js         │   │
│  │                   (JSON-RPC Response)        │   │
│  │                                              │   │
│  │    stderr ──────────────►  /tmp/mcp.log     │   │
│  └─────────────────────────────────────────────┘   │
│      │                                              │
│      └──────── Child Process (server.js)            │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 2.2 Stdio 传输实现

```typescript
// Stdio 传输实现

import { spawn, ChildProcess } from 'child_process'
import { JSONRPCClient, JSONRPCServer } from 'vscode-jsonrpc'

class StdioTransport {
  private process: ChildProcess | null = null
  private client: JSONRPCClient | null = null
  private server: JSONRPCServer | null = null

  // 启动进程
  async start(config: McpStdioServerConfig): Promise<void> {
    // 1. 准备环境变量
    const env = {
      ...process.env,
      ...config.env,
    }

    // 2. 启动子进程
    this.process = spawn(config.command, config.args ?? [], {
      env,
      cwd: config.cwd,
      stdio: ['pipe', 'pipe', 'pipe'],
    })

    // 3. 设置输出处理
    this.setupOutputHandlers()

    // 4. 初始化 JSON-RPC
    this.initializeRPC()
  }

  // 输出处理
  private setupOutputHandlers(): void {
    if (!this.process?.stdout || !this.process?.stderr) return

    // stdout: JSON-RPC 响应
    this.process.stdout.on('data', (data: Buffer) => {
      const lines = data.toString().split('\n').filter(Boolean)
      for (const line of lines) {
        try {
          const message = JSON.parse(line)
          this.handleMessage(message)
        } catch (error) {
          console.error('[Stdio] 解析消息失败:', error)
        }
      }
    })

    // stderr: 日志
    this.process.stderr.on('data', (data: Buffer) => {
      console.log(`[Stdio] ${config.name}:`, data.toString())
    })

    // 进程退出
    this.process.on('exit', (code, signal) => {
      console.log(`[Stdio] 进程退出: code=${code}, signal=${signal}`)
      this.handleDisconnect()
    })
  }

  // 发送请求
  sendRequest(method: string, params?: unknown): Promise<unknown> {
    return new Promise((resolve, reject) => {
      const request = {
        jsonrpc: '2.0',
        id: generateId(),
        method,
        params,
      }

      // 写入 stdin
      this.process?.stdin?.write(JSON.stringify(request) + '\n')

      // 等待响应
      this.pendingRequests.set(request.id, { resolve, reject })

      // 超时处理
      setTimeout(() => {
        if (this.pendingRequests.has(request.id)) {
          this.pendingRequests.delete(request.id)
          reject(new Error('请求超时'))
        }
      }, 30000)
    })
  }

  // 发送通知
  sendNotification(method: string, params?: unknown): void {
    const notification = {
      jsonrpc: '2.0',
      method,
      params,
    }

    this.process?.stdin?.write(JSON.stringify(notification) + '\n')
  }

  // 关闭连接
  async close(): Promise<void> {
    this.sendNotification('shutdown')
    this.process?.kill()
    this.process = null
  }
}
```

### 2.3 Stdio 配置

```typescript
// Stdio 配置模式

const McpStdioServerConfigSchema = z.object({
  type: z.literal('stdio'),
  command: z.string(),
  args: z.array(z.string()).optional(),
  env: z.record(z.string()).optional(),
  cwd: z.string().optional(),

  // 认证配置
  auth: z.object({
    type: z.enum(['oauth', 'xaa']),
    // OAuth 配置...
  }).optional(),
})

// 示例配置
const stdioConfig = {
  type: 'stdio',
  command: 'npx',
  args: ['-y', '@modelcontextprotocol/server-filesystem', './workspace'],
  cwd: process.cwd(),
  env: {
    DEBUG: 'true',
  },
}
```

---

## 三、SSE 传输（15分钟）

### 3.1 SSE 原理

```
┌─────────────────────────────────────────────────────┐
│  SSE (Server-Sent Events) 原理                        │
├─────────────────────────────────────────────────────┤
│                                                     │
│  客户端 ────────────────────────────────────── 服务器│
│                                                     │
│  GET /sse  ──────────────────────────────────►     │
│              (HTTP 连接建立)                         │
│                                                     │
│  ◄────────── event: connected                      │
│              data: {"sessionId": "xxx"}            │
│                                                     │
│  ◄────────── event: message                        │
│              data: {"jsonrpc": "2.0", ...}        │
│                                                     │
│  ◄────────── event: message                        │
│              data: {"jsonrpc": "2.0", ...}        │
│                                                     │
│  (长连接保持，服务器随时推送)                         │
│                                                     │
│  POST /message  ──────────────────────────────────►  │
│              body: {"jsonrpc": "2.0", ...}        │
│                                                     │
│  ◄────────── 200 OK                                │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 3.2 SSE 传输实现

```typescript
// SSE 传输实现

import { EventEmitter } from 'events'

class SSETransport extends EventEmitter {
  private sessionId: string | null = null
  private eventSource: EventSource | null = null
  private messageEndpoint: string | null = null

  // 连接服务器
  async connect(config: McpSSEServerConfig): Promise<void> {
    // 1. 建立 SSE 连接
    this.eventSource = new EventSource(config.url)

    // 2. 等待连接事件
    await this.waitForConnection()

    // 3. 设置消息监听
    this.setupMessageHandlers()

    // 4. 获取消息端点
    this.messageEndpoint = this.deriveMessageEndpoint(config.url)
  }

  // 等待连接完成
  private waitForConnection(): Promise<void> {
    return new Promise((resolve, reject) => {
      const timeout = setTimeout(() => {
        reject(new Error('SSE 连接超时'))
      }, 30000)

      this.eventSource?.addEventListener('connected', (event) => {
        clearTimeout(timeout)
        const data = JSON.parse(event.data)
        this.sessionId = data.sessionId
        resolve()
      })

      this.eventSource?.addEventListener('error', (event) => {
        clearTimeout(timeout)
        reject(new Error('SSE 连接错误'))
      })
    })
  }

  // 设置消息处理器
  private setupMessageHandlers(): void {
    this.eventSource?.addEventListener('message', (event) => {
      try {
        const data = JSON.parse(event.data)
        this.handleMessage(data)
      } catch (error) {
        console.error('[SSE] 解析消息失败:', error)
      }
    })

    this.eventSource?.addEventListener('error', (event) => {
      this.emit('transport_error', event)
    })
  }

  // 发送消息
  async sendRequest(method: string, params?: unknown): Promise<unknown> {
    const request = {
      jsonrpc: '2.0',
      id: generateId(),
      method,
      params,
    }

    const response = await fetch(this.messageEndpoint!, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Session-Id': this.sessionId!,
      },
      body: JSON.stringify(request),
    })

    const data = await response.json()
    return data.result ?? data.error
  }

  // 发送通知
  async sendNotification(method: string, params?: unknown): Promise<void> {
    const notification = {
      jsonrpc: '2.0',
      method,
      params,
    }

    await fetch(this.messageEndpoint!, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Session-Id': this.sessionId!,
      },
      body: JSON.stringify(notification),
    })
  }

  // 关闭连接
  close(): void {
    this.eventSource?.close()
    this.eventSource = null
    this.sessionId = null
  }
}
```

---

## 四、WebSocket 传输（10分钟）

### 4.1 WebSocket 原理

```
┌─────────────────────────────────────────────────────┐
│  WebSocket 双向通信                                    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  握手阶段 (HTTP):                                    │
│  ┌──────────────────────────────────────────────┐  │
│  │  GET /ws HTTP/1.1                            │  │
│  │  Upgrade: websocket                          │  │
│  │  Connection: Upgrade                          │  │
│  │  Sec-WebSocket-Key: xxx                      │  │
│  │  Sec-WebSocket-Version: 13                   │  │
│  └──────────────────────────────────────────────┘  │
│                                                     │
│  切换后 (WebSocket):                                 │
│  ┌──────────────────────────────────────────────┐  │
│  │  双向实时通信                                 │  │
│  │  • 客户端可随时发送                          │  │
│  │  • 服务器可随时推送                          │  │
│  │  • 低延迟                                    │  │
│  │  • 支持二进制帧                              │  │
│  └──────────────────────────────────────────────┘  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 4.2 WebSocket 传输实现

```typescript
// WebSocket 传输实现

class WebSocketTransport extends EventEmitter {
  private ws: WebSocket | null = null
  private pendingRequests: Map<string, PendingRequest> = new Map()

  // 连接
  async connect(config: McpWebSocketServerConfig): Promise<void> {
    // 1. 建立 WebSocket 连接
    this.ws = new WebSocket(config.url, {
      headers: config.headers,
    })

    // 2. 等待连接打开
    await new Promise((resolve, reject) => {
      this.ws?.addEventListener('open', resolve)
      this.ws?.addEventListener('error', reject)
    })

    // 3. 设置消息处理器
    this.ws.addEventListener('message', (event) => {
      const data = JSON.parse(event.data)
      this.handleMessage(data)
    })

    // 4. 处理断开
    this.ws.addEventListener('close', () => {
      this.emit('disconnect')
    })
  }

  // 发送消息
  sendRequest(method: string, params?: unknown): Promise<unknown> {
    return new Promise((resolve, reject) => {
      const request = {
        jsonrpc: '2.0',
        id: generateId(),
        method,
        params,
      }

      // 发送
      this.ws?.send(JSON.stringify(request))

      // 记录待处理请求
      this.pendingRequests.set(request.id, { resolve, reject })

      // 超时
      setTimeout(() => {
        if (this.pendingRequests.has(request.id)) {
          this.pendingRequests.delete(request.id)
          reject(new Error('请求超时'))
        }
      }, 30000)
    })
  }

  // 处理消息
  private handleMessage(message: JSONRPCMessage): void {
    if ('id' in message) {
      // 响应
      const pending = this.pendingRequests.get(message.id)
      if (pending) {
        this.pendingRequests.delete(message.id)
        if (message.error) {
          pending.reject(new Error(message.error.message))
        } else {
          pending.resolve(message.result)
        }
      }
    } else {
      // 通知
      this.emit('notification', message)
    }
  }

  // 关闭
  close(): void {
    this.ws?.close()
    this.ws = null
  }
}
```

---

## 五、SDK 传输（5分钟）

### 5.1 SDK 封装

```typescript
// SDK 传输层 - 官方 SDK 封装

import { Client } from '@modelcontextprotocol/sdk/client/stdio.js'

class SdkTransport {
  private client: Client | null = null

  async connect(config: McpSdkServerConfig): Promise<void> {
    // 使用官方 SDK
    this.client = new Client({
      name: 'claude-code',
      version: '1.0.0',
    }, {
      capabilities: {
        resources: {},
        tools: {},
      },
    })

    // 启动 stdio 服务器
    await this.client.connect(
      new StdioClientTransport({
        command: config.command,
        args: config.args,
        env: config.env,
      }),
    )
  }

  // 调用工具
  async callTool(name: string, args: Record<string, unknown>): Promise<unknown> {
    const result = await this.client?.callTool({
      name,
      arguments: args,
    })

    return result?.content ?? []
  }

  // 列出工具
  async listTools(): Promise<Array<{ name: string; description: string }>> {
    const response = await this.client?.request(
      { method: 'tools/list' },
      ListToolsRequestSchema,
    )

    return response?.tools ?? []
  }

  // 关闭
  async close(): Promise<void> {
    await this.client?.close()
    this.client = null
  }
}
```

---

## 六、Claude AI Proxy 传输（5分钟）

### 6.1 代理模式

```
┌─────────────────────────────────────────────────────┐
│  Claude AI Proxy 传输                                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Claude Code ──────► Claude AI Proxy ──────► MCP Server│
│                             │                        │
│                             │                        │
│                      • 认证中继                      │
│                      • 请求转发                      │
│                      • 响应返回                      │
│                             │                        │
│                      ◄────────────────              │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 6.2 代理配置

```typescript
// Claude AI Proxy 配置

const McpClaudeAIProxyServerConfigSchema = z.object({
  type: z.literal('claudeai-proxy'),
  url: z.string().url(),

  // 认证
  auth: z.object({
    apiKey: z.string(),
    // 或者 OAuth
    oauth: z.object({
      clientId: z.string(),
      redirectUri: z.string(),
    }).optional(),
  }),
})

// 使用代理
class ClaudeAIProxyTransport extends EventEmitter {
  private baseUrl: string
  private apiKey?: string

  async connect(config: McpClaudeAIProxyServerConfig): Promise<void> {
    this.baseUrl = config.url

    if (config.auth.apiKey) {
      this.apiKey = config.auth.apiKey
    } else if (config.auth.oauth) {
      // OAuth 认证流程
      await this.performOAuth(config.auth.oauth)
    }

    // 获取可用工具
    const tools = await this.listTools()
    this.emit('ready', tools)
  }

  // 代理请求
  async callTool(name: string, args: Record<string, unknown>): Promise<unknown> {
    const response = await fetch(`${this.baseUrl}/tools/call`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${this.apiKey}`,
      },
      body: JSON.stringify({ name, arguments: args }),
    })

    return response.json()
  }
}
```

---

## 七、传输层选择指南

```
┌─────────────────────────────────────────────────────┐
│  传输层选择指南                                        │
├─────────────────────────────────────────────────────┤
│                                                     │
│  场景              推荐传输层      原因              │
│  ───────────────────────────────────────────────   │
│  本地 CLI 工具      stdio           简单、安全       │
│  远程 HTTP 服务     SSE             支持推送         │
│  实时 Web 应用      WebSocket       双向低延迟       │
│  官方 SDK          SDK             官方支持         │
│  企业内网          claudeai-proxy  统一认证         │
│                                                     │
│  选择考虑因素:                                       │
│  1. 部署环境 (本地 vs 远程)                         │
│  2. 通信模式 (请求-响应 vs 推送)                   │
│  3. 延迟要求                                       │
│  4. 认证需求                                       │
│  5. 防火墙/代理限制                               │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 八、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Stdio 本地进程通信           │
│ ✅ SSE 服务端推送             │
│ ✅ WebSocket 双向实时通信     │
│ ✅ SDK 官方封装             │
│ ✅ Claude AI Proxy 代理     │
└─────────────────────────────────────┘

传输层选择要点：
┌─────────────────────────────────────┐
│  1. 本地工具 → stdio           │
│  2. 远程服务 → SSE/WebSocket  │
│  3. 需要推送 → SSE             │
│  4. 低延迟需求 → WebSocket    │
│  5. 企业环境 → claudeai-proxy │
└─────────────────────────────────────┘
```

---

*第X课完成*
