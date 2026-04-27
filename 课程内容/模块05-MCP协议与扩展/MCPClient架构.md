# 第19课：MCP Client 架构

**课时长度**：约55分钟

## 一、McpManager 核心职责（10分钟）

```typescript
// src/services/mcp/manager.ts

export class McpManager {
  private connections: Map<string, MCPServerConnection> = new Map()
  private servers: Map<string, McpServerConfig> = new Map()
  private tools: Tools = new Map()
  private eventEmitter = new EventEmitter()

  async connect(name: string, config: McpServerConfig): Promise<void> {
    // 1. 创建传输层
    const transport = await this.createTransport(config)

    // 2. 建立会话
    const session = new McpSession(transport)
    await session.connect()

    // 3. 发现工具
    const serverTools = await session.listTools()

    // 4. 注册到工具列表
    for (const tool of serverTools) {
      this.tools.set(`${name}:${tool.name}`, tool)
    }

    // 5. 保存连接
    this.connections.set(name, { session, tools: serverTools })
    this.servers.set(name, config)
  }

  async disconnect(name: string): Promise<void> {
    const connection = this.connections.get(name)
    if (connection) {
      await connection.session.disconnect()
      this.connections.delete(name)
      this.tools.delete(name)
    }
  }

  getTools(serverName?: string): Tools {
    if (serverName) {
      return this.filterByServer(serverName)
    }
    return this.tools
  }

  async callTool(serverName: string, toolName: string, args: unknown): Promise<unknown> {
    const connection = this.connections.get(serverName)
    if (!connection) {
      throw new Error(`Server ${serverName} not connected`)
    }
    return await connection.session.callTool(toolName, args)
  }
}
```

---

## 二、连接管理（15分钟）

```typescript
// 传输层工厂
async function createTransport(config: McpServerConfig): Promise<Transport> {
  switch (config.transport.type) {
    case 'stdio':
      return new StdioTransport(config.transport)

    case 'sse':
      return new SseTransport(config.transport)

    case 'http':
      return new HttpTransport(config.transport)

    case 'websocket':
      return new WebSocketTransport(config.transport)

    default:
      throw new Error(`Unknown transport type: ${config.transport.type}`)
  }
}

// 连接池管理
class ConnectionPool {
  private pool: Map<string, McpSession> = new Map()
  private maxConnections = 10

  async getConnection(key: string): Promise<McpSession> {
    if (this.pool.has(key)) {
      return this.pool.get(key)!
    }

    if (this.pool.size >= this.maxConnections) {
      // LRU 淘汰
      const oldest = this.pool.keys().next().value
      await this.release(oldest)
    }

    const session = await this.createSession(key)
    this.pool.set(key, session)
    return session
  }

  async release(key: string): Promise<void> {
    const session = this.pool.get(key)
    if (session) {
      await session.disconnect()
      this.pool.delete(key)
    }
  }
}
```

---

## 三、工具发现与注册（15分钟）

```typescript
// 工具发现
async function discoverTools(session: McpSession): Promise<DiscoveredTool[]> {
  const response = await session.sendRequest('tools/list', {})
  const tools = response.result.tools

  return tools.map(tool => ({
    name: tool.name,
    description: tool.description,
    inputSchema: tool.inputSchema,

    // 包装为 CCB Tool 接口
    call: async (args, context) => {
      const result = await session.sendRequest('tools/call', {
        name: tool.name,
        arguments: args,
      })
      return { success: true, data: result.result }
    },

    isConcurrencySafe: () => true,
    isReadOnly: () => true,
  }))
}

// 工具注册
function registerTools(tools: DiscoveredTool[]): void {
  for (const tool of tools) {
    const wrappedTool: Tool = {
      name: `mcp:${tool.name}`,
      description: tool.description,
      inputSchema: z.object(tool.inputSchema as z.ZodRawShape),
      call: tool.call,
      isConcurrencySafe: tool.isConcurrencySafe,
      isReadOnly: tool.isReadOnly,
    }

    TOOL_REGISTRY.register(wrappedTool)
  }
}
```

---

## 四、错误处理与重连（15分钟）

```typescript
// 自动重连
class ReconnectingSession {
  private maxRetries = 3
  private retryDelay = 1000

  async withRetry<T>(fn: () => Promise<T>): Promise<T> {
    let lastError: Error

    for (let attempt = 0; attempt < this.maxRetries; attempt++) {
      try {
        return await fn()
      } catch (error) {
        lastError = error as Error

        if (!this.isRetryable(error)) {
          throw error
        }

        console.log(`Retry ${attempt + 1}/${this.maxRetries}`)
        await this.sleep(this.retryDelay * Math.pow(2, attempt))
      }
    }

    throw lastError!
  }

  private isRetryable(error: Error): boolean {
    // 网络错误、断连错误可重试
    return error.message.includes('ECONNRESET') ||
           error.message.includes('timeout')
  }
}
```

---

## 五、本课小结

```
┌─────────────────────────────────────┐
│           第19课 关键概念            │
├─────────────────────────────────────┤
│ ✅ McpManager 核心职责              │
│ ✅ 连接池管理                       │
│ ✅ 工具发现与注册                   │
│ ✅ 自动重连机制                     │
└─────────────────────────────────────┘
```
