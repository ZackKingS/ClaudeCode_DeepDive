# 模块十三：第三方服务集成

## 第53课：LSP 语言服务器集成

**课时长度**：约50分钟

---

### 一、LSP 协议基础（15分钟）

#### 1.1 什么是 LSP？

**Language Server Protocol（LSP）是微软定义的语言服务器协议**，它为编辑器/IDE 和语言服务器之间提供了一套标准化的通信协议。

```
┌─────────────────┐        LSP 协议         ┌─────────────────┐
│  编辑器 / CLI   │ ◄──────────────────────► │  语言服务器     │
│                 │   JSON-RPC  over stdio   │                 │
│  Claude Code    │                          │  TypeScript     │
│  VS Code        │                          │  Rust Analyzer  │
│  Neovim         │                          │  Pyright        │
└─────────────────┘                          └─────────────────┘
```

#### 1.2 LSP 的消息模型

LSP 基于 JSON-RPC 2.0 协议，使用三种消息类型：

```typescript
// JSON-RPC 消息格式
type LSPMessage =
  | { jsonrpc: '2.0'; id: number; method: string; params?: object }  // Request
  | { jsonrpc: '2.0'; id: number; result?: object; error?: object }  // Response
  | { jsonrpc: '2.0'; method: string; params?: object }              // Notification
```

**常用 LSP 请求**：

```
客户端 → 服务器:
  initialize              ← 初始化连接
  textDocument/definition ← 跳转到定义
  textDocument/references ← 查找引用
  textDocument/hover      ← 悬停信息
  textDocument/diagnostic ← 获取诊断

服务器 → 客户端 (notification):
  textDocument/publishDiagnostics ← 推送诊断信息
```

#### 1.3 为什么 AI 编程助手需要 LSP？

**【关键】在 CCB 中，LSP 为 AI 提供代码理解能力**：

| LSP 功能 | AI 场景 |
|---------|---------|
| 跳转到定义 | 理解函数/类的定义 |
| 查找引用 | 分析代码影响范围 |
| 悬停信息 | 获取类型签名 |
| 诊断信息 | 发现编译错误 |
| 代码补全 | 智能提示（受限使用） |

---

### 二、CCB 的 LSP 实现（15分钟）

#### 2.1 LSPTool 设计

`src/tools/LSPTool/` 实现了 LSP 集成：

```typescript
// 简化的 LSPTool 接口
class LSPTool implements Tool {
  name = 'lsp'
  description = '查询语言服务器的代码分析信息'

  inputSchema = {
    type: 'object',
    properties: {
      action: {
        type: 'string',
        enum: [
          'definition',   // 跳转到定义
          'references',   // 查找引用
          'hover',        // 悬停信息
          'diagnostics',  // 获取诊断
          'symbols'       // 文件符号
        ]
      },
      filePath: { type: 'string' },
      line: { type: 'number' },
      character: { type: 'number' },
      query: { type: 'string' }  // 用于 symbols 搜索
    },
    required: ['action', 'filePath']
  }

  async execute(input, context) {
    const lspClient = await getLSPClient(input.filePath)
    return lspClient.query(input)
  }
}
```

#### 2.2 LSP 客户端管理

```typescript
class LSPClientManager {
  private clients: Map<string, LSPClient> = new Map()
  private serverProcesses: Map<string, ChildProcess> = new Map()

  async getClient(language: string): Promise<LSPClient> {
    // 复用已存在的客户端
    if (this.clients.has(language)) {
      return this.clients.get(language)!
    }

    // 创建新的 LSP 客户端
    const serverPath = this.getServerCommand(language)
    const process = spawn(serverPath, {
      stdio: ['pipe', 'pipe', 'pipe']
    })

    const client = new LSPClient(process)
    await client.initialize()

    this.clients.set(language, client)
    this.serverProcesses.set(language, process)

    return client
  }

  private getServerCommand(language: string): string {
    // 不同语言的 LSP 服务器命令
    const servers = {
      'typescript': 'typescript-language-server --stdio',
      'javascript': 'typescript-language-server --stdio',
      'python': 'pyright-langserver --stdio',
      'rust': 'rust-analyzer',
      'go': 'gopls',
    }
    return servers[language] || 'typescript-language-server --stdio'
  }

  // 清理资源
  dispose() {
    for (const [lang, process] of this.serverProcesses) {
      process.kill()
    }
    this.clients.clear()
    this.serverProcesses.clear()
  }
}
```

#### 2.3 LSP 通信协议实现

```typescript
class LSPClient {
  private id = 0
  private pending = new Map<number, { resolve, reject }>()
  private buffer = ''

  constructor(private process: ChildProcess) {
    // 解析服务器响应
    this.process.stdout!.on('data', (data) => {
      this.buffer += data.toString()
      this.processMessages()
    })
  }

  async initialize(): Promise<void> {
    await this.request('initialize', {
      capabilities: {},
      rootUri: `file://${process.cwd()}`
    })

    // 通知服务器已就绪
    this.notify('initialized', {})
  }

  async request(method: string, params: object): Promise<object> {
    const id = ++this.id

    // 发送请求
    this.send({
      jsonrpc: '2.0',
      id,
      method,
      params
    })

    // 等待响应
    return new Promise((resolve, reject) => {
      this.pending.set(id, { resolve, reject })

      // 超时处理
      setTimeout(() => {
        this.pending.delete(id)
        reject(new Error(`LSP request timed out: ${method}`))
      }, 10000)
    })
  }

  private send(msg: object) {
    const content = JSON.stringify(msg)
    // LSP 使用 Content-Length 头
    const header = `Content-Length: ${Buffer.byteLength(content, 'utf-8')}\r\n\r\n`
    this.process.stdin!.write(header + content)
  }

  private processMessages() {
    // 解析 Content-Length 头 + JSON 内容
    while (this.buffer.includes('\r\n\r\n')) {
      const headerEnd = this.buffer.indexOf('\r\n\r\n') + 4
      const header = this.buffer.substring(0, headerEnd)
      const match = header.match(/Content-Length: (\d+)/)

      if (!match) break

      const length = parseInt(match[1])
      const totalLength = headerEnd + length

      if (this.buffer.length < totalLength) break

      const content = this.buffer.substring(headerEnd, totalLength)
      this.buffer = this.buffer.substring(totalLength)

      const msg = JSON.parse(content)

      // 匹配挂起的请求
      if (msg.id && this.pending.has(msg.id)) {
        const { resolve } = this.pending.get(msg.id)!
        this.pending.delete(msg.id)
        resolve(msg.result)
      }
    }
  }

  async queryDefinition(filePath: string, line: number, char: number) {
    return this.request('textDocument/definition', {
      textDocument: { uri: `file://${filePath}` },
      position: { line, character: char }
    })
  }

  async queryDiagnostics(filePath: string) {
    return this.request('textDocument/diagnostic', {
      textDocument: { uri: `file://${filePath}` }
    })
  }
}
```

---

### 三、LSP 在 AI Prompt 中的应用（12分钟）

#### 3.1 诊断信息的自动注入

**当 AI 需要修改代码时，LSP 诊断信息是重要的上下文**：

```typescript
// 在构建系统上下文时获取诊断信息
async function fetchDiagnosticContext(filePath: string): Promise<string> {
  const lspClient = await lspManager.getClient(detectLanguage(filePath))
  const diagnostics = await lspClient.queryDiagnostics(filePath)

  if (!diagnostics || diagnostics.length === 0) {
    return ''
  }

  // 只取错误和警告
  const relevantIssues = diagnostics.filter(
    d => d.severity === 1 || d.severity === 2  // Error | Warning
  ).slice(0, 10)  // 限制数量

  return `
当前文件诊断信息（${relevantIssues.length} 个问题）:
${relevantIssues.map(d =>
  `  - [${severityLabel(d.severity)}] 行 ${d.range.start.line}: ${d.message}`
).join('\n')}`
}
```

#### 3.2 代码理解增强

**AI Agent 在使用 LSP 时的工作流程**：

```typescript
// AI Agent 的 LSP 辅助代码分析
async function analyzeCodeFunction(filePath: string, line: number) {
  const lspClient = await lspManager.getClientForFile(filePath)

  // 1. 获取定义位置
  const definition = await lspClient.queryDefinition(filePath, line, 0)
  if (!definition) return null

  // 2. 获取引用
  const references = await lspClient.queryReferences(filePath, line, 0)

  // 3. 获取类型信息
  const hover = await lspClient.queryHover(filePath, line, 0)

  return {
    definedAt: definition.uri,
    references: references.length,
    typeInfo: hover?.contents
  }
}
```

---

### 四、LSP 集成的最佳实践（8分钟）

#### 4.1 性能考量

```typescript
class OptimizedLSPClient {
  private cache = new Map<string, CacheEntry>()

  async getDefinition(filePath: string, line: number, char: number) {
    const key = `${filePath}:${line}:${char}`

    // 缓存命中（5 秒有效期）
    if (this.cache.has(key)) {
      const entry = this.cache.get(key)!
      if (Date.now() - entry.timestamp < 5000) {
        return entry.data
      }
    }

    const result = await this.client.queryDefinition(filePath, line, char)

    this.cache.set(key, {
      data: result,
      timestamp: Date.now()
    })

    return result
  }

  // 限制并发请求
  private requestQueue = new PQueue({ concurrency: 3 })
}
```

#### 4.2 错误处理

```typescript
// LSP 服务器可能崩溃或无响应
async function withLSPFallback<T>(
  action: () => Promise<T>,
  fallback: () => Promise<T>
): Promise<T> {
  try {
    return await action()
  } catch (e) {
    if (isLSPConnectionError(e)) {
      console.warn('LSP 服务器未响应，使用降级策略')
      return fallback()
    }
    throw e
  }
}

// 使用 GrepTool 作为 LSP 的降级
await withLSPFallback(
  () => lspTool.findReferences(file, pos),
  () => grepTool.search({ pattern: functionName, path: dir })
)
```

---

## 课后练习

1. 安装 TypeScript 语言服务器并手动测试 initialize 请求
2. 在 CCB 中启用 LSPTool，体验自动诊断信息注入
3. 实现一个简单的 LSP 客户端，连接到 TypeScript 语言服务器

## 延伸阅读

- [LSP 规范](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/)
- JSON-RPC 2.0 协议
- TypeScript 语言服务器源码
