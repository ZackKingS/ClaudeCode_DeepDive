# 第29课：MCP 适配器与工具桥接

**课时长度**：约45分钟

---

## 一、适配器架构概述（10分钟）

### 1.1 什么是 MCP 适配器？

**MCP 适配器是 CCB 连接外部服务（如 MCP Server）和内部工具系统的桥梁**，负责标准化工具调用、参数转换和结果处理。

```
┌─────────────────────────────────────────────────────┐
│          MCP 适配器架构                              │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─────────────────────────────────────────────┐  │
│  │              QueryEngine                     │  │
│  └─────────────────────┬───────────────────────┘  │
│                        │                              │
│                        ▼                              │
│  ┌─────────────────────────────────────────────┐  │
│  │           ToolOrchestrator                  │  │
│  └─────────────────────┬───────────────────────┘  │
│                        │                              │
│                        ▼                              │
│  ┌─────────────────────────────────────────────┐  │
│  │           MCP Adapter                         │  │
│  │  ┌─────────────────────────────────────┐   │  │
│  │  │ - 参数标准化                        │   │  │
│  │  │ - 结果转换                          │   │  │
│  │  │ - 错误处理                          │   │  │
│  │  │ - 类型映射                          │   │  │
│  │  └─────────────────────────────────────┘   │  │
│  └─────────────────────┬───────────────────────┘  │
│                        │                              │
│         ┌──────────────┼──────────────┐            │
│         ▼              ▼              ▼            │
│    ┌────────┐    ┌────────┐    ┌────────┐       │
│    │ 内置   │    │ MCP   │    │ 自定义  │       │
│    │ 工具   │    │ Server │    │ 工具    │       │
│    └────────┘    └────────┘    └────────┘       │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 适配器的职责

| 职责 | 描述 |
|------|------|
| **参数标准化** | 将 CCB 内部参数格式转换为 MCP 格式 |
| **结果转换** | 将 MCP 结果转换为 CCB 内部格式 |
| **类型映射** | 映射不同系统间的类型定义 |
| **错误处理** | 统一处理 MCP 错误 |
| **重试机制** | 实现请求重试逻辑 |

---

## 二、适配器核心实现（15分钟）

### 2.1 适配器接口

**【关键】适配器定义了标准化的转换接口**

```typescript
// src/services/mcp/adapter/index.ts

/**
 * MCP 适配器接口
 */
export interface McpAdapter {
  /**
   * 适配器名称
   */
  name: string

  /**
   * 将 CCB 参数转换为 MCP 格式
   */
  adaptInput(params: CcbParams): McpParams

  /**
   * 将 MCP 结果转换为 CCB 格式
   */
  adaptOutput(result: McpResult): CcbResult

  /**
   * 转换错误
   */
  adaptError(error: McpError): CcbError
}

/**
 * CCB 参数类型
 */
export interface CcbParams {
  args: Record<string, unknown>
  context: ToolContext
  options?: ToolOptions
}

/**
 * MCP 参数类型
 */
export interface McpParams {
  arguments: Record<string, unknown>
  _meta?: Record<string, unknown>
}

/**
 * CCB 结果类型
 */
export interface CcbResult {
  success: boolean
  content: CcbContent[]
  metadata?: Record<string, unknown>
}

/**
 * MCP 结果类型
*/
export interface McpResult {
  content?: McpContent[]
  isError?: boolean
  error?: string
}
```

### 2.2 通用适配器实现

```typescript
// src/services/mcp/adapter/Adapter.ts

/**
 * 通用 MCP 适配器
 */
export class UniversalMcpAdapter implements McpAdapter {
  name = 'universal'

  /**
   * 参数适配
   */
  adaptInput(params: CcbParams): McpParams {
    return {
      arguments: this.normalizeArgs(params.args),
      _meta: {
        timestamp: Date.now(),
        context: {
          cwd: params.context.cwd,
          sessionId: params.context.sessionId,
        },
      },
    }
  }

  /**
   * 结果适配
   */
  adaptOutput(result: McpResult): CcbResult {
    if (result.isError || result.error) {
      return {
        success: false,
        content: [{
          type: 'text',
          text: result.error ?? 'Unknown error',
        }],
      }
    }

    return {
      success: true,
      content: this.normalizeContent(result.content ?? []),
      metadata: {
        adapted: true,
        adapter: this.name,
      },
    }
  }

  /**
   * 错误适配
   */
  adaptError(error: McpError): CcbError {
    // 分类 MCP 错误
    const errorType = this.classifyError(error)

    return {
      type: errorType.type,
      message: error.message,
      recoverable: errorType.recoverable,
      userMessage: errorType.userMessage,
    }
  }

  /**
   * 参数标准化
   */
  private normalizeArgs(args: Record<string, unknown>): Record<string, unknown> {
    const normalized: Record<string, unknown> = {}

    for (const [key, value] of Object.entries(args)) {
      // 跳过 undefined 和 null
      if (value === undefined || value === null) continue

      // 标准化路径
      if (this.isPathArg(key)) {
        normalized[key] = this.normalizePath(value as string)
        continue
      }

      // 保留原值
      normalized[key] = value
    }

    return normalized
  }

  /**
   * 内容标准化
   */
  private normalizeContent(content: McpContent[]): CcbContent[] {
    return content.map(item => {
      if (item.type === 'text') {
        return {
          type: 'text' as const,
          text: item.text,
        }
      }

      if (item.type === 'image') {
        return {
          type: 'image' as const,
          data: item.data,
          mimeType: item.mimeType,
        }
      }

      if (item.type === 'resource') {
        return {
          type: 'resource' as const,
          uri: item.resource?.uri,
          mimetype: item.resource?.mimeType,
          content: item.resource?.text,
        }
      }

      return {
        type: 'text' as const,
        text: JSON.stringify(item),
      }
    })
  }
}
```

### 2.3 专用适配器

```typescript
// src/services/mcp/adapter/FileAdapter.ts

/**
 * 文件操作适配器
 * 专门处理文件相关的 MCP 工具
 */
export class FileMcpAdapter implements McpAdapter {
  name = 'file'

  /**
   * 文件路径标准化
   */
  adaptInput(params: CcbParams): McpParams {
    const args = params.args

    // 标准化文件路径
    if (args.path) {
      args.path = this.resolvePath(args.path as string, params.context.cwd)
    }

    if (args.paths) {
      args.paths = (args.paths as string[]).map(p =>
        this.resolvePath(p, params.context.cwd)
      )
    }

    return {
      arguments: args,
      _meta: {
        fileOperation: true,
      },
    }
  }

  /**
   * 路径解析
   */
  private resolvePath(path: string, cwd: string): string {
    // 相对路径转绝对路径
    if (!path.startsWith('/') && !path.match(/^[A-Za-z]:/)) {
      return join(cwd, path)
    }
    return path
  }
}

// src/services/mcp/adapter/HttpAdapter.ts

/**
 * HTTP 请求适配器
 */
export class HttpMcpAdapter implements McpAdapter {
  name = 'http'

  /**
   * HTTP 参数适配
   */
  adaptInput(params: CcbParams): McpParams {
    const args = params.args

    // 添加默认 headers
    if (args.headers && typeof args.headers === 'object') {
      args.headers = {
        'User-Agent': 'Claude-Code/1.0',
        ...args.headers as Record<string, string>,
      }
    }

    return {
      arguments: args,
      _meta: {
        httpRequest: true,
        timestamp: Date.now(),
      },
    }
  }
}
```

---

## 三、工具桥接机制（15分钟）

### 3.1 桥接器架构

**【关键】工具桥接器连接 MCP 工具和 CCB 的工具系统**

```typescript
// src/services/mcp/adapter/bridge.ts

/**
 * MCP 工具桥接器
 * 将 MCP 工具转换为 CCB Tool 接口
 */
export class McpToolBridge {
  constructor(
    private mcpClient: McpClient,
    private adapter: McpAdapter,
    private options: BridgeOptions
  ) {}

  /**
   * 获取所有 MCP 工具
   */
  async getTools(): Promise<CCB.Tool[]> {
    const mcpTools = await this.mcpClient.listTools()

    return mcpTools.map(mcpTool => this.bridgeTool(mcpTool))
  }

  /**
   * 桥接单个工具
   */
  private bridgeTool(mcpTool: McpTool): CCB.Tool {
    return {
      name: mcpTool.name,
      description: mcpTool.description,

      // 转换输入 Schema
      inputSchema: this.adaptSchema(mcpTool.inputSchema),

      // 执行调用
      async execute(input, context) {
        const params: CcbParams = {
          args: input,
          context,
        }

        try {
          // 适配参数
          const mcpParams = this.adapter.adaptInput(params)

          // 调用 MCP 工具
          const result = await this.mcpClient.callTool(
            mcpTool.name,
            mcpParams.arguments
          )

          // 适配结果
          return this.adapter.adaptOutput(result)

        } catch (error) {
          // 处理错误
          return this.handleError(error)
        }
      },

      // 工具能力
      isConcurrencySafe: () => !this.isWriteOperation(mcpTool.name),
      isReadOnly: () => this.isReadOnlyOperation(mcpTool.name),
    }
  }

  /**
   * Schema 适配
   */
  private adaptSchema(schema: McpJsonSchema): z.ZodType {
    return this.schemaToZod(schema)
  }
}
```

### 3.2 动态工具注册

```typescript
// 动态注册 MCP 工具到 CCB

/**
 * MCP 工具注册器
 */
export class McpToolRegistry {
  private tools: Map<string, CCB.Tool> = new Map()
  private bridges: Map<string, McpToolBridge> = new Map()

  /**
   * 注册 MCP Server 的所有工具
   */
  async registerServer(
    serverId: string,
    mcpClient: McpClient
  ): Promise<void> {
    const bridge = new McpToolBridge(mcpClient, new UniversalMcpAdapter())
    const tools = await bridge.getTools()

    for (const tool of tools) {
      // 使用 serverId 前缀避免命名冲突
      const fullName = `${serverId}:${tool.name}`
      tool.name = fullName

      this.tools.set(fullName, tool)
      this.bridges.set(fullName, bridge)
    }
  }

  /**
   * 注销 MCP Server 的所有工具
   */
  unregisterServer(serverId: string): void {
    for (const [name] of this.tools) {
      if (name.startsWith(`${serverId}:`)) {
        this.tools.delete(name)
        this.bridges.delete(name)
      }
    }
  }

  /**
   * 获取所有注册的工具
   */
  getAllTools(): CCB.Tool[] {
    return Array.from(this.tools.values())
  }
}
```

### 3.3 工具调用路由

```typescript
// 工具调用路由

/**
 * MCP 工具调用器
 */
export class McpToolCaller {
  constructor(
    private registry: McpToolRegistry,
    private options: CallerOptions
  ) {}

  /**
   * 调用工具
   */
  async call(
    toolName: string,
    input: unknown,
    context: ToolContext
  ): Promise<ToolResult> {
    const tool = this.registry.getTool(toolName)

    if (!tool) {
      return {
        success: false,
        error: `Tool not found: ${toolName}`,
      }
    }

    // 检查权限
    const permission = await this.checkPermission(toolName, input)
    if (!permission.granted) {
      return {
        success: false,
        error: `Permission denied: ${permission.reason}`,
      }
    }

    // 执行调用
    return this.executeWithRetry(tool, input, context)
  }

  /**
   * 带重试的执行
   */
  private async executeWithRetry(
    tool: CCB.Tool,
    input: unknown,
    context: ToolContext,
    attempt = 0
  ): Promise<ToolResult> {
    try {
      return await tool.execute(input, context)

    } catch (error) {
      // 检查是否可重试
      if (this.isRetryable(error) && attempt < this.options.maxRetries) {
        const delay = this.calculateBackoff(attempt)
        await sleep(delay)
        return this.executeWithRetry(tool, input, context, attempt + 1)
      }

      return {
        success: false,
        error: error.message,
      }
    }
  }
}
```

---

## 四、错误处理与重试（10分钟）

### 4.1 错误分类

**【关键】MCP 错误需要细粒度分类以支持不同的恢复策略**

```typescript
// src/services/mcp/adapter/errorHandler.ts

/**
 * MCP 错误分类
 */
export type McpErrorCategory =
  | 'network'      // 网络错误
  | 'timeout'       // 超时错误
  | 'auth'         // 认证错误
  | 'permission'    // 权限错误
  | 'validation'    // 参数错误
  | 'server'        // Server 错误
  | 'protocol'      // 协议错误
  | 'unknown'       // 未知错误

export interface McpErrorClassifier {
  category: McpErrorCategory
  recoverable: boolean
  retryable: boolean
  userMessage: string
}

/**
 * 错误分类器
 */
export function classifyMcpError(error: unknown): McpErrorClassifier {
  if (error instanceof McpNetworkError) {
    return {
      category: 'network',
      recoverable: true,
      retryable: true,
      userMessage: '网络连接失败，请检查网络后重试',
    }
  }

  if (error instanceof McpTimeoutError) {
    return {
      category: 'timeout',
      recoverable: true,
      retryable: true,
      userMessage: '请求超时，请稍后重试',
    }
  }

  if (error instanceof McpAuthError) {
    return {
      category: 'auth',
      recoverable: false,
      retryable: false,
      userMessage: '认证失败，请检查配置',
    }
  }

  if (error instanceof McpPermissionError) {
    return {
      category: 'permission',
      recoverable: false,
      retryable: false,
      userMessage: '权限不足，无法执行此操作',
    }
  }

  // ... 更多分类
}
```

### 4.2 重试策略

```typescript
// 重试策略实现

export interface RetryConfig {
  maxRetries: number
  initialDelay: number
  maxDelay: number
  backoffMultiplier: number
  retryableErrors: McpErrorCategory[]
}

export const DEFAULT_RETRY_CONFIG: RetryConfig = {
  maxRetries: 3,
  initialDelay: 1000,  // 1秒
  maxDelay: 30000,    // 30秒
  backoffMultiplier: 2,
  retryableErrors: ['network', 'timeout', 'server'],
}

/**
 * 执行带重试的操作
 */
export async function withRetry<T>(
  operation: () => Promise<T>,
  config: RetryConfig = DEFAULT_RETRY_CONFIG
): Promise<T> {
  let lastError: unknown

  for (let attempt = 0; attempt <= config.maxRetries; attempt++) {
    try {
      return await operation()

    } catch (error) {
      lastError = error

      // 检查是否可重试
      const classifier = classifyMcpError(error)
      if (!classifier.retryable || !config.retryableErrors.includes(classifier.category)) {
        throw error
      }

      // 检查是否还有重试机会
      if (attempt < config.maxRetries) {
        const delay = calculateBackoff(attempt, config)
        await sleep(delay)
      }
    }
  }

  throw lastError
}

/**
 * 计算退避延迟
 */
function calculateBackoff(attempt: number, config: RetryConfig): number {
  const delay = config.initialDelay * Math.pow(config.backoffMultiplier, attempt)
  return Math.min(delay, config.maxDelay)
}
```

### 4.3 错误恢复

```typescript
// 错误恢复策略

/**
 * MCP 错误恢复器
 */
export class McpErrorRecovery {
  constructor(
    private mcpClient: McpClient,
    private options: RecoveryOptions
  ) {}

  /**
   * 尝试恢复错误
   */
  async recover(error: McpError): Promise<RecoveryResult> {
    const classifier = classifyMcpError(error)

    switch (classifier.category) {
      case 'network':
        return this.recoverNetworkError(error)

      case 'timeout':
        return this.recoverTimeoutError(error)

      case 'server':
        return this.recoverServerError(error)

      case 'auth':
        return this.recoverAuthError(error)

      default:
        return { recovered: false, action: 'none' }
    }
  }

  /**
   * 恢复网络错误
   */
  private async recoverNetworkError(error: McpError): Promise<RecoveryResult> {
    // 尝试重连
    for (let attempt = 0; attempt < 3; attempt++) {
      try {
        await this.mcpClient.reconnect()
        return { recovered: true, action: 'reconnected' }
      } catch {
        await sleep(1000 * (attempt + 1))
      }
    }

    return { recovered: false, action: 'manual_reconnect_required' }
  }

  /**
   * 恢复超时错误
   */
  private async recoverTimeoutError(error: McpError): Promise<RecoveryResult> {
    // 增加超时时间重试
    const originalTimeout = this.options.timeout
    this.options.timeout = originalTimeout * 2

    try {
      return { recovered: true, action: 'timeout_increased' }
    } finally {
      this.options.timeout = originalTimeout
    }
  }
}
```

---

## 五、性能优化（10分钟）

### 5.1 缓存策略

```typescript
// 工具缓存

/**
 * MCP 工具缓存
 */
export class McpToolCache {
  private cache: Map<string, CacheEntry> = new Map()

  constructor(private options: CacheOptions) {}

  /**
   * 获取缓存的工具信息
   */
  get(serverId: string, toolName: string): CachedTool | null {
    const key = `${serverId}:${toolName}`
    const entry = this.cache.get(key)

    if (!entry) return null

    // 检查是否过期
    if (Date.now() > entry.expiresAt) {
      this.cache.delete(key)
      return null
    }

    return entry.tool
  }

  /**
   * 设置缓存
   */
  set(serverId: string, toolName: string, tool: CachedTool): void {
    const key = `${serverId}:${toolName}`

    this.cache.set(key, {
      tool,
      expiresAt: Date.now() + this.options.ttl,
    })
  }

  /**
   * 批量获取
   */
  getAll(serverId: string): CachedTool[] {
    const tools: CachedTool[] = []

    for (const [key, entry] of this.cache) {
      if (key.startsWith(`${serverId}:`) && Date.now() <= entry.expiresAt) {
        tools.push(entry.tool)
      }
    }

    return tools
  }
}
```

### 5.2 连接池

```typescript
// 连接池管理

/**
 * MCP 连接池
 */
export class McpConnectionPool {
  private pool: McpClient[] = []
  private inUse: Set<McpClient> = new Set()

  constructor(
    private factory: () => Promise<McpClient>,
    private options: PoolOptions
  ) {
    this.initialize()
  }

  /**
   * 初始化连接池
   */
  private async initialize(): Promise<void> {
    for (let i = 0; i < this.options.initialSize; i++) {
      const client = await this.factory()
      this.pool.push(client)
    }
  }

  /**
   * 获取连接
   */
  async acquire(): Promise<McpClient> {
    // 优先使用空闲连接
    if (this.pool.length > 0) {
      const client = this.pool.pop()!
      this.inUse.add(client)
      return client
    }

    // 如果池已满，等待
    if (this.inUse.size >= this.options.maxSize) {
      return this.waitForConnection()
    }

    // 创建新连接
    const client = await this.factory()
    this.inUse.add(client)
    return client
  }

  /**
   * 释放连接
   */
  release(client: McpClient): void {
    this.inUse.delete(client)

    // 如果池未满，放回池中
    if (this.pool.length < this.options.maxSize) {
      this.pool.push(client)
    }
  }
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────────────────────┐
│            第29课 关键概念                           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ✅ MCP 适配器架构                                  │
│     - 参数标准化                                    │
│     - 结果转换                                      │
│     - 类型映射                                     │
│                                                     │
│  ✅ 工具桥接机制                                    │
│     - McpToolBridge 桥接工具                      │
│     - McpToolRegistry 动态注册                    │
│     - 命名空间隔离                                 │
│                                                     │
│  ✅ 错误处理                                       │
│     - 错误分类 (network/timeout/auth/...)         │
│     - RetryConfig 重试策略                        │
│     - McpErrorRecovery 恢复机制                  │
│                                                     │
│  ✅ 性能优化                                       │
│     - 工具缓存                                     │
│     - 连接池                                       │
│     - 批处理                                       │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 参考资源

- **源码文件**: `src/services/mcp/adapter/`
- **相关课时**: 第25课 MCP Client 架构、第30课 第三方 MCP 服务器集成
