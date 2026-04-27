# 第18课：MCP 协议深度解读

**课时长度**：约55分钟

## 一、MCP 协议概述（15分钟）

### 1.1 为什么需要 MCP？

**【关键】MCP 是 AI 编程助手的"USB接口"**

```
┌─────────────────────────────────────────────────────┐
│  没有 MCP：每个 AI 工具需要单独集成                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  AI App 1 ───► File Server ───► 自定义协议        │
│  AI App 2 ───► Git Server ───► 自定义协议         │
│  AI App 3 ───► DB Server ───► 自定义协议         │
│                                                     │
│  问题：n 个 AI 应用 × m 个服务 = n×m 个集成        │
│                                                     │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│  有 MCP：标准化协议，统一集成                        │
├─────────────────────────────────────────────────────┤
│                                                     │
│        ┌──────► File Server                        │
│        │                                            │
│  MCP ─┼──────► Git Server                          │
│        │                                            │
│        └──────► DB Server                          │
│                                                     │
│  优势：1 个协议 × m 个服务 = m 个集成               │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 MCP 协议设计

```typescript
// MCP 核心概念

// 1. Transport（传输层）
// 支持多种传输方式
type TransportType = 'stdio' | 'sse' | 'http' | 'websocket'

// 2. Protocol（协议层）
// 基于 JSON-RPC 2.0
interface JsonRpcRequest {
  jsonrpc: '2.0'
  id: string | number
  method: string
  params?: unknown
}

interface JsonRpcResponse {
  jsonrpc: '2.0'
  id: string | number
  result?: unknown
  error?: {
    code: number
    message: string
    data?: unknown
  }
}

// 3. Schema（模式层）
// 工具定义使用 JSON Schema
interface ToolDefinition {
  name: string
  description: string
  inputSchema: JsonSchema
  outputSchema?: JsonSchema
}
```

---

## 二、传输层协议对比（15分钟）

| 协议 | 特点 | 适用场景 | 延迟 |
|-----|------|---------|------|
| **stdio** | 简单可靠 | 本地进程 | 低 |
| **SSE** | 单向推送 | 服务器推送 | 中 |
| **HTTP** | 通用 | RESTful API | 中 |
| **WebSocket** | 双向实时 | 实时交互 | 低 |

```typescript
// stdio 传输示例
interface StdioTransport {
  type: 'stdio'
  command: string
  args: string[]
  env?: Record<string, string>
}

// SSE 传输示例
interface SseTransport {
  type: 'sse'
  url: string
  headers?: Record<string, string>
}

// WebSocket 传输示例
interface WebSocketTransport {
  type: 'websocket'
  url: string
  protocols?: string[]
}
```

---

## 三、协议消息格式（15分钟）

### 3.1 初始化流程

```typescript
// MCP 初始化消息

// 客户端 → 服务器：初始化请求
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {
      "roots": { "listChanged": true },
      "sampling": {}
    },
    "clientInfo": {
      "name": "claude-code",
      "version": "1.0.0"
    }
  }
}

// 服务器 → 客户端：初始化响应
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2024-11-05",
    "capabilities": {
      "tools": { "listChanged": true }
    },
    "serverInfo": {
      "name": "filesystem-server",
      "version": "1.0.0"
    }
  }
}
```

### 3.2 工具调用

```typescript
// 工具列表请求
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}

// 工具列表响应
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "read_file",
        "description": "Read file contents",
        "inputSchema": {
          "type": "object",
          "properties": {
            "path": { "type": "string" }
          }
        }
      }
    ]
  }
}

// 工具调用
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "read_file",
    "arguments": { "path": "/tmp/test.txt" }
  }
}
```

---

## 四、会话管理（10分钟）

```typescript
// 连接生命周期
class McpSession {
  private transport: Transport
  private requestId = 0
  private pendingRequests = new Map<string, PendingRequest>()

  async connect(config: McpServerConfig): Promise<void> {
    // 1. 建立传输层连接
    await this.transport.connect(config)

    // 2. 发送初始化
    const initResult = await this.sendRequest('initialize', {
      protocolVersion: MCP_VERSION,
      capabilities: this.clientCapabilities,
      clientInfo: this.clientInfo,
    })

    // 3. 通知工具列表已准备就绪
    await this.sendNotification('initialized', {})
  }

  async disconnect(): Promise<void> {
    await this.transport.disconnect()
  }
}
```

---

## 五、本课小结

```
┌─────────────────────────────────────┐
│           第18课 关键概念            │
├─────────────────────────────────────┤
│ ✅ MCP 协议设计理念                 │
│ ✅ 传输层协议对比                   │
│ ✅ JSON-RPC 消息格式                │
│ ✅ 会话生命周期管理                 │
└─────────────────────────────────────┘
```
