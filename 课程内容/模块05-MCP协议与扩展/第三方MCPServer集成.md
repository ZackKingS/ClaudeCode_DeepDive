# 第20课：第三方 MCP 服务器集成

**课时长度**：约50分钟

## 一、MCP Server 配置（15分钟）

```typescript
// MCP 服务器配置格式
interface McpServerConfig {
  name: string
  transport: {
    type: 'stdio' | 'sse' | 'http' | 'websocket'
    command?: string
    args?: string[]
    url?: string
    env?: Record<string, string>
  }
  enabled?: boolean
}

// 配置文件示例
const mcpConfig = {
  mcpServers: {
    filesystem: {
      command: 'npx',
      args: ['-y', '@modelcontextprotocol/server-filesystem', '/path/to/dir'],
    },
    github: {
      command: 'npx',
      args: ['-y', '@modelcontextprotocol/server-github'],
      env: {
        GITHUB_TOKEN: process.env.GITHUB_TOKEN,
      }
    },
    'google-maps': {
      command: 'npx',
      args: ['-y', '@modelcontextprotocol/server-google-maps'],
      env: {
        GOOGLE_MAPS_API_KEY: process.env.GOOGLE_MAPS_API_KEY,
      }
    }
  }
}
```

---

## 二、工具映射与转换（15分钟）

```typescript
// Schema 转换：JSON Schema → Zod
function jsonSchemaToZod(schema: JsonSchema): z.ZodType {
  switch (schema.type) {
    case 'string':
      return z.string()

    case 'number':
    case 'integer':
      return schema.type === 'integer' ? z.number().int() : z.number()

    case 'boolean':
      return z.boolean()

    case 'array':
      return z.array(jsonSchemaToZod(schema.items!))

    case 'object':
      const shape: z.ZodRawShape = {}
      for (const [key, value] of Object.entries(schema.properties ?? {})) {
        const fieldSchema = jsonSchemaToZod(value)
        if (!schema.required?.includes(key)) {
          shape[key] = fieldSchema.optional()
        } else {
          shape[key] = fieldSchema
        }
      }
      return z.object(shape)

    default:
      return z.unknown()
  }
}
```

---

## 三、安全沙箱（10分钟）

```typescript
// MCP 工具在沙箱中执行
class McpToolSandbox {
  private sandboxEnv: Record<string, string>

  async execute(toolCall: ToolCall): Promise<ToolResult> {
    // 1. 限制环境变量
    const allowedEnv = ['PATH', 'HOME', 'TMPDIR']
    this.sandboxEnv = Object.fromEntries(
      allowedEnv.map(k => [k, process.env[k] ?? ''])
    )

    // 2. 限制文件系统访问
    const allowedPaths = [
      process.cwd(),
      '/tmp',
    ]

    // 3. 限制网络访问
    const allowedDomains = ['api.github.com']

    // 4. 执行并监控
    return await this.executeInSandbox(toolCall)
  }
}
```

---

## 四、性能监控（10分钟）

```typescript
// MCP 调用监控
interface McpMetrics {
  serverName: string
  toolName: string
  callCount: number
  avgLatency: number
  errorRate: number
  lastCall: number
}

class McpMetricsCollector {
  private metrics: Map<string, McpMetrics[]> = new Map()

  record(server: string, tool: string, latency: number, error: boolean) {
    // 记录指标
  }

  getReport(): string {
    // 生成监控报告
  }
}
```

---

## 五、本课小结

```
┌─────────────────────────────────────┐
│           第20课 关键概念            │
├─────────────────────────────────────┤
│ ✅ MCP Server 配置格式              │
│ ✅ Schema 转换（JSON Schema → Zod）│
│ ✅ 安全沙箱实现                     │
│ ✅ 性能监控指标                    │
└─────────────────────────────────────┘
```
