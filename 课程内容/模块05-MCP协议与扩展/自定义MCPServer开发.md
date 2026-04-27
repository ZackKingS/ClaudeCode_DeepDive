# 第21课：自定义 MCP Server 开发

**课时长度**：约55分钟

## 一、Server 端开发模板（15分钟）

```typescript
// server.ts - MCP Server 开发模板
import { McpServer } from '@modelcontextprotocol/sdk'
import { z } from 'zod'

// 创建服务器
const server = new McpServer({
  name: 'my-custom-server',
  version: '1.0.0',
})

// 定义工具
server.tool(
  'search',
  'Search for documents',
  {
    query: z.string().describe('Search query'),
    limit: z.number().optional().default(10),
  },
  async ({ query, limit }) => {
    const results = await searchDocuments(query, limit)
    return {
      content: [{
        type: 'text',
        text: JSON.stringify(results)
      }]
    }
  }
)

// 定义资源
server.resource(
  'documents',
  'Document storage',
  async (uri: URL) => {
    const doc = await getDocument(uri.pathname)
    return {
      contents: [{
        uri: uri.toString(),
        mimeType: 'application/json',
        text: JSON.stringify(doc)
      }]
    }
  }
)

// 启动服务器
server.start()
```

---

## 二、认证与授权（15分钟）

```typescript
// 带认证的 MCP Server
const secureServer = new McpServer({
  name: 'secure-server',
  version: '1.0.0',

  // 认证中间件
  auth: async (request) => {
    const token = request.headers.authorization?.replace('Bearer ', '')

    if (!token) {
      throw new Error('Unauthorized')
    }

    const user = await validateToken(token)
    return { userId: user.id, permissions: user.permissions }
  }
})

// 权限控制的工具
secureServer.tool(
  'admin_action',
  'Admin only action',
  z.object({}),
  async (_, context) => {
    if (!context.auth.permissions.includes('admin')) {
      throw new Error('Forbidden: requires admin permission')
    }
    // 执行管理操作
  }
)
```

---

## 三、部署与运维（10分钟）

```typescript
// Docker 部署
// Dockerfile
FROM node:20-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY dist/ ./dist/

CMD ["node", "dist/server.js"]

// docker-compose.yml
version: '3.8'
services:
  mcp-server:
    build: .
    environment:
      - API_KEY=${API_KEY}
    volumes:
      - ./data:/app/data
```

---

## 四、本课小结

```
┌─────────────────────────────────────┐
│           第21课 关键概念            │
├─────────────────────────────────────┤
│ ✅ MCP Server 开发模板              │
│ ✅ 工具定义与处理                   │
│ ✅ 认证授权机制                     │
│ ✅ 部署与运维                      │
└─────────────────────────────────────┘
```
